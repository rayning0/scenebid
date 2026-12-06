## Problem

Q: Design a contextual ad platform for streaming video. It should understand what’s happening in a scene and show a relevant ad.

A: Before I start, let's clarify your requirements.

1. Scope:

- Do I design **live linear TV** or **VOD**? (Assume live TV.)
- Do we serve **ad overlays** in the program, **video ads in breaks**, or both? (Assume both.)

2. Ownership:

- For video ad breaks, do we return **eligible ad candidates** or **assemble final ad pod**? (Assume first.)
- Does publisher **own video player, SSAI, and ad server**? (Assume YES.)

3. Timing:

- Can publisher send us **source content position** for each ad opportunity? (Assume YES.)
- **How quickly** does it need our answer? (Assume p99 < 200 ms)

## Functional Requirements: [All requirements total: 5 min]

1. **Analyze live channels**: continuously analyze HLS feeds and make timestamped scene context
2. **Serve ad overlays**: match player's source position to scene and return eligible overlay decision (or no-fill)
3. **Support video ad breaks**: use pre-break context to return video ad candidates to publisher's ad server (or no-fill). Publisher picks and stitches final ad pod.

## Non-Functional Requirements:

1. **Speed**: **Meet publisher's deadline for ad response**. Assume **p99 < 200 ms** for Go API.
2. **Accuracy**: **Give context for right scene**. Use mapped source position and check context still eligible for the opportunity.
3. **Availability**: **Keep serving during channel spikes/failures**. If dependency fails or demand arrives too late, return agreed fallback or no-fill in time for publisher to keep playback going.
4. **Scale:**
   1. 10K channels
   2. 10M concurrent viewers (1K concurrent viewers/channel)
   3. 3 ad opportunities each 10 min
   4. Decision rate = 10M viewers * 3 ads / 600 s = 50K requests/s
   5. Peak target = 10x = 500K requests/s (live sports peak)
   6. 10K channels * 1 segment / 6 s ≈ 1,700 segments/s across 1 variant stream/channel

## API/System Interface: [5 min]

We get publisher's live HLS feed to analyze.

The 2 ad calls share the same idea: tell us what’s playing and where.

1. **Ad Overlay:** Publisher's player asks us for overlay:
   - Input: Content + Viewer's source position
   - Output: **Overlay and its valid time range (or no-fill). We make final overlay decision**.
2. **Ad Break:** Publisher’s ad server asks us for video candidates, then its SSAI builds final pod for ad break:
   - Input: Content + ad break position + break duration
   - Output: **Eligible video ad candidates (or no-bid). Publisher makes final ad pod decision**.

**POST /overlay-decisions (Live TV request):**

```json
{
  "session_id": "s7",
  "opportunity_id": "o42",
  "content": {
    "channel_id": "cook1",
    "feed_epoch": "e9"
  },
  "position": {
    "content_utc": "2026-11-30T20:15:04Z"
  }
}
```

Live TV response:

```json
{
  "status": "filled",
  "decision_id": "d-overlay-live",
  "creative": {
    "id": "pan-overlay",
    "format": "image",
    "url": "https://ads.example.com/pan.png"
  },
  "valid_interval": {
    "start_utc": "2026-11-30T20:15:02Z",
    "end_utc": "2026-11-30T20:15:09Z"
  }
}
```

**POST /video-ad-candidates (Live TV request):  <--- for SCTE-35 ad break**

```json
{
  "session_id": "s7",
  "break_id": "b77",
  "content": {
    "channel_id": "cook1",
    "feed_epoch": "e9"
  },
  "break_position": {
    "break_utc": "2026-11-30T20:15:14Z"
  },
  "duration_s": 60,
  "allowed_ad_durations_s": [
    15,
    30
  ],
  "max_ads": 4,
  "deadline_utc": "2026-11-30T20:25:11.250Z"
}
```

Live TV response:

```json
{
  "status": "candidates",
  "break_id": "b77",
  "response_id": "d-video-live",
  "candidates": [
    {
      "creative_id": "cookware-30",
      "duration_s": 30,
      "vast_url": "https://ads.example.com/vast/d-video-live/1",
      "advertiser_domain": "cookware.example",
      "price_cpm": 30
    },
    {
      "creative_id": "grocery-30",
      "duration_s": 30,
      "vast_url": "https://ads.example.com/vast/d-video-live/2",
      "advertiser_domain": "grocery.example",
      "price_cpm": 24
    }
  ]
}
```

## Sequence Diagrams. Follow 1 cooking scene through whole system: [7 min]

Let's walk through example. A viewer watches a live cooking TV channel. A chef starts making pasta in a pan. Our system analyzes that scene once, then uses resulting context for both an overlay ad and for an upcoming ad break.

**1. Show cooking overlay ad during a scene**

- At regular channel content times, our **analysis worker examines sampled video frames/audio** from publisher's HLS feed. It IDs signals like "cooking, pasta, and cookware."
- We **store those context signals with channel ID and content-time**. That lets decision service get the right scene later. We ID ad opportunity in cooking scene.
- Publisher **player SDK gets that ad opportunity and requests ad decision**.
- **Go decision service gets matching context**
- **Go sends bid request to programmatic demand (SSP/DSP) for eligible overlay ad**.
- **Go decides on overlay (or no-fill) and returns it to player.** If cookware ad is picked and the viewer is still watching a related scene, player shows ad as that scene plays.
- (Playback reporting measures which ads viewers actually saw.)

```mermaid
sequenceDiagram
    participant Feed as Publisher HLS feed
    participant Analysis as Analysis worker/<br/>Context store
    participant Player as Publisher Player SDK
    participant Decision as Go decision service
    participant Demand as SSP/DSP demand

    Feed->>Analysis: Cooking scene: video/audio
    Note over Analysis: Store cooking context by channel + content time
    Player->>Decision: Get overlay opportunity + request ad
    Decision->>Analysis: Look up context for this scene
    Analysis-->>Decision: Cooking, pasta, cookware
    Decision->>Demand: Request eligible overlay demand
    Demand-->>Decision: Eligible cookware ad, or no-bid
    Decision-->>Player: Overlay decision, or no-fill
    Note over Player: Show overlay while cooking scene plays
```

**2. Fill SCTE-35 ad break**

- **At SCTE-35 ad break, HLS feed triggers publisher's SSAI service to call its ad server for ads to fill ad pod.**
- **Publisher ad server calls our Go service for video ad candidates.**
- **Go calls our context store** to look up pre-break scene context.
- **Go sends bid request to SSP/DSP for eligible video ads by publisher deadline.**
- **If no context found, Go follows agreed fallback policy and returns eligible candidates (or no-bid)**.
- **Publisher’s ad server combines candidates** with its other demand and **picks final ad pod**. **SSAI stitches it** into viewer’s playback manifest.
- (Playback reporting measures which ads viewers actually saw.)

```mermaid
sequenceDiagram
    participant Feed as Publisher HLS feed
    participant SSAI as Publisher ad server/SSAI
    participant Decision as Go decision service
    participant Context as Context store
    participant Demand as SSP/DSP demand

    Feed->>SSAI: SCTE-35 ad break
    SSAI->>Decision: Request video ad candidates for break
    Decision->>Context: Look up pre-break scene
    Context-->>Decision: Cooking context
    Decision->>Demand: Request eligible video demand
    Demand-->>Decision: Video ad response, or no-bid
    Decision-->>SSAI: Eligible candidates or no-bid
    Note over SSAI: Ad server builds final pod, SSAI stitches it
```

## High-Level Design [15 min]. Only cover either live TV or VOD design, not both!

- For live TV design, we continuously analyze publisher’s live HLS feed once per channel and reuse timestamped scene context across viewers.
- Our Go decision service calls SSP/DSP and matches an ad opportunity to relevant source content time.
- Publisher’s player requests and renders contextual overlays
- Publisher’s ad server requests candidates and builds the final pod, which SSAI stitches into HLS playback.

Draw first simple version:

```mermaid
%%{init: {"flowchart": {"wrappingWidth": 180}}}%%
flowchart TD
    classDef wide width:180px;
    H["Publisher live HLS"] --> ANALYSIS["Analyze channel"]
    ANALYSIS --> CONTEXT[("Timestamped context")]

    PUB["Publisher player<br />or ad server/SSAI"] --> DECIDE["Ad decision service"]
    CONTEXT --> DECIDE
    DECIDE <--> DEMAND["Programmatic demand"]
    DECIDE --> PUB
    PUB --> EVENTS["Ad events"]
    class H,ANALYSIS,CONTEXT,PUB,DECIDE,DEMAND,EVENTS wide
```

Then expand **publisher** box verbally or on the whiteboard:

- **Player/SDK:** overlay opportunities and rendering.
- **Publisher ad server/SSAI:** the ad server requests candidates and builds the final pod. SSAI stitches it into the manifest.

Expand the **analysis** box only if needed:

> “At larger scale, the worker publishes observations to Kafka, Flink aligns them, and Redis serves recent context. I could start with a simpler worker and store.”

This is still your README design. You’re just revealing it in layers.

| If Jan asks about… | What to draw or explain                                                                                                                                                                                                                                                                                                   |
| ------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Live analysis      | Show channel workers. At larger scale, they publish observations to Kafka, Flink aligns them by content time, and Redis serves recent context. A worker and context store can support the initial design. [README live architecture](../README.md#live-linear-tv-analyze-each-channel-feed-continuously)                  |
| VOD                | Swap live analysis path for S3 ingest, job orchestration, offline analysis, and indexed context keyed by asset version and offset. Keep Go service and publisher integrations on the board. Start with this version if Jan’s scenario is VOD. [README VOD architecture](../README.md#vod-analyze-once-serve-many-viewers) |
| The ad transaction | Trace ad opportunity from Go decision service to SSP and DSPs, then follow the bid and VAST back to publisher. [README OpenRTB bid flow](../README.md#openrtb-bid-flow-for-ctv)                                                                                                                                           |
| Playback           | Separate player’s overlay request and render path from SSAI’s video request and stitching path. [README cooking scene sequence diagrams](../README.md#follow-one-cooking-scene-through-the-whole-system)                                                                                                                  |

### Live linear TV: Analyze each channel feed continuously

```mermaid
%%{init: {"flowchart": {"wrappingWidth": 200}}}%%
flowchart TD
    classDef wide width:200px;
    subgraph LIVE_INGEST["One ECS ingest service (CPU)"]
        INGEST["Poll playlist and fetch<br/>.ts segments"]
        DECODE["Decode segments and<br/>map media timestamps"]
    end
    L["Publisher live<br/>channel feed: HLS"] --> INGEST
    INGEST --> DECODE
    DECODE -->|audio windows| ASR["Speech-to-text:<br/>ECS service (GPU)"]
    DECODE -->|sampled frames| VISION["Vision inference:<br/>ECS service (GPU)"]
    ASR --> K["Kafka: timestamped<br/>observations"]
    VISION --> K
    K --> F["Flink: align/aggregate"]
    F --> R["Redis: recent channel<br/>context"]

    SSAI["Publisher ad server/SSAI"] -->|candidate request| A["Go ad decisioning"]
    A -->|eligible candidates| SSAI
    SSAI -->|stitched manifest| P["Publisher player"]
    P -->|overlay request| A
    A -->|overlay decision| P
    P --> E["Kafka: ad/<br/>playback events"]

    R --> A
    A -->|bid request| B["SSP/DSP demand"]
    B -->|bid response| A

    %% Layout hints: keep SSAI left, player/events centered, and SSP/DSP demand right.
    SSAI ~~~ P
    A ~~~ P

    class L,INGEST,DECODE,ASR,VISION,K,F,R,SSAI,P,A,E,B wide
    classDef publisher fill:#b91c1c,stroke:#b91c1c,color:#fff;
    class L,SSAI,P publisher
    linkStyle 0,8,9,10,11,12,13 stroke:#b91c1c
    classDef demand fill:#1d4ed8,stroke:#1d4ed8,color:#fff;
    class B demand
    linkStyle 15,16 stroke:#1d4ed8
```

**From a live segment to scene context**

- Analyze each feed once and reuse the results across its viewers.
- In AWS deployment, 1 CPU-based ECS service handles polling and decoding.
- 2 separate ECS services on GPU-backed EC2 keep speech and vision models loaded. They scale independently. [AWS ECS GPU task definitions](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/ecs-gpu.html)

| Step                        | Example input → output                                                                                                                                                                   |
| --------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Poll and fetch**          | The cooking channel’s rolling HLS playlist → new `segment_104.ts` and its timeline metadata. Track which segments have already been fetched and detect discontinuities or feed restarts. |
| **Decode and map time**     | Segment bytes and timing information → audio and sampled frames tagged with source content time. FFmpeg handles media extraction.                                                        |
| **Speech-to-text**          | The segment’s audio → “Add the pasta to the pan,” with start and end times.                                                                                                              |
| **Vision inference**        | Sampled frames → `pasta`, `frying pan`, and `stovetop`, with the times those items were visible.                                                                                         |
| **Kafka, Flink, and Redis** | Separate speech and vision observations → a timed scene record in Redis, such as `20:15:00–20:15:06 UTC`, tagged `pasta` and `cookware`.                                                 |

- CPU task sends audio + image frames to speech + vision models in parallel.
- It publishes each completed result to Kafka, keyed by feed.
- If vision times out, speech can still reach Kafka with vision marked missing.
- Flink aligns results by source time, even when they arrive out of order. It publishes recent context to Redis.
- If Flink restarts, it can replay completed observations without rerunning the models.
- Worker writes recent channel context to Redis.
- Go service calls context store to make overlay + ad candidate decisions.

### VOD: Analyze once, serve many viewers

```mermaid
%%{init: {"flowchart": {"wrappingWidth": 200}}}%%
flowchart TD
    classDef wide width:200px;
    P["Publisher video"] --> S["Amazon S3 source video"]
    S --> Q["EventBridge/SQS:<br/>durable jobs"]
    Q --> W["Step Functions:<br/>analysis workflow"]
    W --> CPU["AWS Batch CPU jobs:<br/>probe, shots, frames(ECS)"]
    W --> G["AWS Batch GPU jobs:<br/>speech/vision (ECS)"]
    CPU --> G
    G --> V["Validation/publishing"]
    V --> D["PostgreSQL:<br/>scene metadata"]
    D --> R["Redis: active<br/>scene context"]
    R --> A["Go ad decisioning"]
    A -->|bid request| B["SSP/DSP demand"]
    B -->|bid response| A

    ORIGIN["Publisher VOD origin: HLS"] --> SSAI["Publisher ad server/SSAI"]
    SSAI -->|candidate request| A
    A -->|eligible candidates| SSAI
    SSAI -->|stitched manifest| PLAYER["Publisher player:<br/>contextual overlay"]
    PLAYER -->|overlay request| A
    A -->|overlay decision| PLAYER
    PLAYER --> E["Kafka: playback/<br/>ad events"]

    %% Layout: keep player/Kafka events in middle and publisher VOD origin/SSAI on right.
    ORIGIN ~~~ SSAI
    PLAYER ~~~ E

    class P,S,Q,W,CPU,G,V,D,R,A,B,ORIGIN,SSAI,PLAYER,E wide
    classDef publisher fill:#b91c1c,stroke:#b91c1c,color:#fff;
    class P,ORIGIN,SSAI,PLAYER publisher
    linkStyle 0,12,13,14,15,16,17,18 stroke:#b91c1c
    classDef demand fill:#1d4ed8,stroke:#1d4ed8,color:#fff;
    class B demand
    linkStyle 10,11 stroke:#1d4ed8
```

**From upload to scene index**

- **Ingest.** Store the publisher’s MP4 in **S3**. **EventBridge** sends upload event to **SQS**.
- **Extract.** **Step Functions** coordinates the workflow. **AWS Batch CPU** jobs use **FFmpeg** to extract audio and sample frames.
- **Analyze.** **Batch GPU jobs** transcribe speech and analyze frames. Save each finished chunk to **S3** so a retry can pick up from the **checkpoint**.
- **Publish.** Validate the results, index the scenes in **PostgreSQL**, and cache frequently read context in **Redis**.

## Deep Dives [10 min]
