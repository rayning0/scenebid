## Problem

Q: Design a contextual ad platform for streaming video. It should understand what’s happening in a scene and show a relevant ad.

“Let's check what we must serve and what happens when we can’t.”

Use assumed answers below. After each answer, add indicated words to whiteboard and say the follow-up.

| Ask Jan                                                                         | Write                                                        | Say aloud                                                                                                                                       |
| ------------------------------------------------------------------------------- | ------------------------------------------------------------ | ----------------------------------------------------------------------------------------------------------------------------------------------- |
| “Should I start with live linear TV or VOD?”                                    | Start the functional line with `Live TV HLS → scene context` | “I’ll start with live TV. We analyze the publisher’s HLS feed and store what’s happening in each scene.”                                        |
| “Should we support overlays, video ad breaks, or both?”                         | Append `overlay decision`                                  | “I assume both. For overlays, the player asks Go for a decision and renders the ad Go picks.”                                                   |
| “For video ad breaks, do we return candidates or build the final ad pod?”       | Append `video candidates in breaks`                                  | “I’ll return video candidates. I assume publisher owns the player, ad server, and SSAI. Its ad server builds the ad pod and SSAI stitches it into playback.”                                      |
| “How fast does the publisher need a response?”                                  | Under non-functional, write `Speed: p99 < 200 ms`            | “I assume < 200 ms for 99% of Go API responses.”                                                                                                |

**State 2 assumptions while writing last 2 lines.**

- Write `Accuracy: right ad for right scene`. Say “I assume the publisher sends the source position, so even a viewer 10 minutes behind gets an ad matched to the scene they’re watching.”
- Write `Highly Available: fallback on failure`. Say “If context or bids arrive too late, we return no-fill by the deadline. The player can skip the overlay, and publisher SSAI can use its prepared fallback for the break.”

### Whiteboard

```text
Functional:
  Live TV HLS → scene context
  overlay decision
  video candidates in breaks
Non-functional:
  Speed: p99 < 200 ms
  Accuracy: right ad for right scene
  Highly Available: fallback on failure

Scale: Skip for now
```

"Let's skip scale estimation now. I'll do it in high-level design."

## Functional Requirements [5 min for all requirements]

1. **Analyze live feeds.** Produce timestamped scene context from HLS.
2. **Serve overlays.** Match viewer’s position and return an overlay or no-fill.
3. **Support ad breaks.** Send video ad candidates using pre-break context. The publisher builds and stitches the pod.

## Non-Functional Requirements

1. **Speed.** Meet the publisher’s deadline. Assume Go API has **p99 < 200 ms**.
2. **Accuracy.** Match scene to viewer’s source position.
3. **Highly Available.** During spikes or failures, return fallback or no-fill by the deadline.

## API/System Interface: [5 min]

The publisher gives us an HLS feed to analyze.

### Whiteboard

| API                | Request → response. (Don't write this column)         |
| ------------------ | ----------------------------------------------------- |
| `POST /overlays`   | `channel + viewer source time → overlay + time range` |
| `POST /candidates` | `channel + break source time + duration → candidates` |

**Bare Live TV payloads. Write this:**

```text
Player calls POST /overlays
Request:  { channel, viewer position }
Response: { overlay, time range }

Ad Server calls POST /candidates
Request:  { channel, break ID, break position, duration }
Response: { candidates[] }
```

**Say aloud as you write each row.**

- **Overlay decisions.** “The player sends the channel and viewer’s source time. Go picks 1 overlay and returns it with its time range, or returns no-fill.”
- **Video ad candidates.** “The publisher’s ad server sends the channel and the break’s source time + duration. Go returns ad candidates or no-bid. The publisher’s ad server builds the pod, and SSAI stitches it.”

**If Jan asks for example.** “For `cook1` at source time 20:15:04, Go returns a cookware overlay valid until 20:15:09. For a 60-second break at source time 20:15:14, Go might return two 30-second spots with prices and VAST references. The publisher gives us a wall-clock deadline for the response.” For VOD, use the asset ID and offset from the start of the asset.

Add details like break IDs, retries, or slot constraints if Jan wants to go deeper. [Full API examples](system-design-interview-prep.md#sample-api-requests-and-responses)

### Full API examples for reference

#### `POST /overlays`

**Live TV request**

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

**Live TV response**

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

#### `POST /candidates`

**Live TV request**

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

**Live TV response**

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

**1. Fill an SCTE-35 break. Say this while drawing:**

- "First, our AI worker regularly analyzes live TV feed. It finds a cooking scene and already stored `cookware` by channel + source time in our context store.
- When publisher's SSAI sees a SCTE-35 ad break, its ad server asks Go API for video ad candidates (sends channel, break source time, + duration).
- Go looks up pre-break context, makes bid request to SSP/DSP, then returns candidates (or no-bid) by publisher's deadline.
- Publisher's ad server builds ad pod. SSAI stitches it into viewer playlist."

If you only draw this ad break example, say: "For the ad overlay, it's almost this same diagram, except the publisher's player calls our Go API, sending its source position."

**Whiteboard**

```mermaid
sequenceDiagram
    participant A as Ad server
    participant G as Go
    participant C as Context
    participant D as SSP/DSP
    participant S as SSAI
    A->>G: Break time and duration
    G->>C: Look up pre-break scene
    C-->>G: Cooking context
    G->>D: Request video bids
    D-->>G: Bids
    G-->>A: Candidates or no-bid
    A->>S: Final pod
```

**Full diagram**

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

**2. Show a cooking overlay:**

- "First, our AI worker regularly analyzes live TV feed. It finds a cooking scene and already stored `pasta` + `cookware` by channel + source time in our context store.
- Later, player asks Go API for an overlay (sends channel + source time). Go looks up scene from context store, makes bid request to SSP/DSP, then returns 1 overlay ad (or no-fill) to player.
- Player shows overlay ad if the viewer is still in that scene."

**Whiteboard**

```mermaid
sequenceDiagram
    participant P as Player
    participant G as Go
    participant C as Context
    participant D as SSP/DSP
    P->>G: Channel and source time
    G->>C: Look up scene
    C-->>G: Pasta, cookware
    G->>D: Request overlay bids
    D-->>G: Bids
    G-->>P: Selected overlay or no-fill
```

**Full diagram**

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

## High-Level Design [15 min]. Cover either live TV or VOD design, not both!

**Whiteboard**

```text
Scale:
10K channels → ~1,700 segments/s
10M viewers → 50K decisions/s avg (500K peak)
```

**Scale:**

1. Channels: **10K**
2. Segment process rate: 1 segment every 6 seconds = 10K/6 ≈ **1,700 segments/s**
3. Total concurrent viewers: **10M** (1K viewers/channel)
4. Ad opportunities: **3/viewer each 10 min**
5. Ad decision rate: 10M viewers * 3 ad ops/viewer / 600 s = **50K decisions/s**
6. Peak scale (Super Bowl) = 10x = **500K decisions/s**

- Analyze each live HLS feed once. Share scene context across viewers.
- Go matches source time to context and asks demand for bids.
- The player requests and shows overlays.
- The ad server requests candidates and builds the pod. SSAI stitches it.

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

Reveal your README design in layers.

| If Jan asks about… | What to draw or explain                                                                                                                                                                                                                                                                                                   |
| ------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Live analysis      | Show channel workers. At larger scale, they publish observations to Kafka, Flink aligns them by content time, and Redis serves recent context. A worker and context store can support the initial design. [README live architecture](../README.md#live-linear-tv-analyze-each-channel-feed-continuously)                  |
| VOD                | Swap live analysis path for S3 ingest, job orchestration, offline analysis, and indexed context keyed by asset version and offset. Keep Go service and publisher integrations on the board. Start with this version if Jan’s scenario is VOD. [README VOD architecture](../README.md#vod-analyze-once-serve-many-viewers) |
| The ad transaction | Trace ad opportunity from Go decision service to SSP and DSPs, then follow the bid and VAST back to publisher. [README OpenRTB bid flow](../README.md#openrtb-bid-flow-for-ctv)                                                                                                                                           |
| Playback           | Separate player’s overlay request and render path from SSAI’s video request and stitching path. [README cooking scene sequence diagrams](../README.md#follow-one-cooking-scene-through-the-whole-system)                                                                                                                  |

### Live linear TV: Analyze each channel feed continuously

**Whiteboard**

```mermaid
flowchart TD
    H["Live HLS"] --> I["CPU ingest"]
    I --> M["Speech/<br />Vision (GPU)"]
    M --> K@{ shape: h-cyl, label: "Kafka" }
    K --> F["Flink"]
    F --> R[("Redis context")]
    R --> G["Go"]
    P["Publisher player/<br />ad server"] <-->|overlay or candidates| G
    G <-->|bids| D["SSP/DSP"]
```

**Full diagram**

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
    ASR --> K@{ shape: h-cyl, label: "Kafka: timestamped<br/>observations" }
    VISION --> K
    K --> F["Flink: align/aggregate"]
    F --> R[("Redis: recent channel<br/>context")]

    SSAI["Publisher ad server/SSAI"] -->|candidate request| A["Go ad decisioning"]
    A -->|eligible candidates| SSAI
    SSAI -->|stitched manifest| P["Publisher player"]
    P -->|overlay request| A
    A -->|overlay decision| P
    P --> E@{ shape: h-cyl, label: "Kafka: ad/<br/>playback events" }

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

- **Ingest once per feed.** One CPU ECS service polls HLS and uses FFmpeg to extract timestamped audio and frames.
- **Analyze in parallel.** Separate GPU ECS services keep the speech and vision models loaded and scale independently.
- **Publish as results arrive.** The ingest worker sends each result to Kafka by feed. Flink joins results by source time and writes recent context to Redis for Go. If Flink restarts, it can replay the results from Kafka.

| Step | Example input → output |
|---|---|
| **Fetch** | HLS playlist → new `segment_104.ts` |
| **Decode** | Segment → audio and frames with source times |
| **Speech** | Audio → “Add the pasta,” with timestamps |
| **Vision** | Frames → `pasta`, `frying pan`, with timestamps |
| **Combine** | Speech + vision → `20:15:00–20:15:06 UTC`: `pasta`, `cookware` in Redis |

### VOD: Analyze once, serve many viewers

**Whiteboard**

```mermaid
flowchart TD
    S["Video in S3"] --> W["SQS + Step<br />Functions"]
    W --> B["Batch CPU/<br />GPU jobs"]
    B --> DB[("Postgres scenes")]
    DB --> R[("Redis cache")]
    R --> G["Go"]
    P["Publisher player/<br />ad server"] <-->|overlay or candidates| G
    G <-->|bids| D["SSP/DSP"]
```

**Full diagram**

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
    V --> D[("PostgreSQL:<br/>scene metadata")]
    D --> R[("Redis: active<br/>scene context")]
    R --> A["Go ad decisioning"]
    A -->|bid request| B["SSP/DSP demand"]
    B -->|bid response| A

    ORIGIN["Publisher VOD origin: HLS"] --> SSAI["Publisher ad server/SSAI"]
    SSAI -->|candidate request| A
    A -->|eligible candidates| SSAI
    SSAI -->|stitched manifest| PLAYER["Publisher player:<br/>contextual overlay"]
    PLAYER -->|overlay request| A
    A -->|overlay decision| PLAYER
    PLAYER --> E@{ shape: h-cyl, label: "Kafka: playback/<br/>ad events" }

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

### How do you know which scene this viewer is watching, and is its context ready in time?

**Whiteboard**

```text
Segment PDT       00:10:30.000Z
Frame PTS offset  216,000 ÷ 90,000 = 2.4 sec
Frame source time 00:10:32.400Z
Viewer wall clock 00:20:32.400Z (10 min behind)
```

**Say aloud.** “Program date-time anchors the segment to source UTC. I subtract the segment’s starting PTS from the frame’s PTS to get 216,000 ticks. At 90,000 ticks per second, that’s 2.4 seconds into the segment. The DVR viewer sends the channel and source position, 00:10:32.400, so Go finds the cooking scene even though it’s 00:20:32 on the wall clock. If PTS resets after a discontinuity, I use a fresh time anchor. I change the feed epoch if the old and new timelines can reuse the same source position.”

**Is it ready in time?**

- **Overlay.** The context, decision, and creative all need to be ready while the scene is still on screen. If the viewer has passed the overlay’s time range, skip it.
- **Video break.** The publisher’s ad server needs candidates by its wall-clock cutoff, early enough to build the pod and give SSAI time to stitch it. Go uses the break’s mapped source position to find eligible pre-break context.
- **Missing or stale context.** Use the agreed generic fallback or return no-fill for an overlay or no-bid for video candidates. If the feed keeps arriving too late, measure how much time goes to playlist polling, inference, and ad preparation.

[Program date-time and PTS](system-design-interview-prep.md#what-are-program-date-time-and-pts-and-how-do-they-relate-to-wall-clock-time) · [Match a live scene to the viewer](system-design-interview-prep.md#how-do-i-match-a-live-scene-to-what-this-viewer-sees)

### Why pick these services?

Say the matching line as you draw each box. The rates are illustrative, and the switch depends on what the simpler design can handle in a load test.

- **ECS for live CPU and GPU workers.** “I’d start with one machine. At roughly 1,700 segments a second, I need more workers if one machine can’t keep context fresh. ECS keeps the workers running and lets me add vision capacity without adding speech or CPU ingest capacity.”
- **Kafka for live observations.** “I’d start by writing results straight to Postgres. At about 3,300 observations a second, a one-minute outage leaves about 200,000 records to catch up on. I’d add Kafka if the Postgres path can’t absorb and replay that backlog without slowing scene lookups, or if several consumers need to replay independently.”
- **Flink for joining live results.** “A worker can combine speech and vision for one segment. I’d add Flink when that worker falls behind or we need it to recover unfinished joins after a crash. For example, publish ‘cookware’ now, then add ‘pasta’ when speech arrives for the same six seconds.”
- **Redis for scene lookups.** “I’d start with indexed Postgres reads and a short cache inside Go. If repeated reads during a break exceed our lookup budget, share recent context in Redis. At 500K decisions a second, even a 95% local cache hit rate can leave 25K lookups a second if each decision needs one lookup.”
- **Step Functions for VOD.** “One script is fine for a few simple jobs. I’d switch when coordinating retries and tracking what finished gets in the way. If vision fails on chunk 18, the workflow can retry it and reuse completed chunks before publishing.”
- **AWS Batch for VOD.** “I’d start with one CPU and GPU worker. If uploads arrive faster than they can finish and the queue keeps growing, Batch can schedule CPU and GPU jobs on suitable machines. Step Functions decides what runs next. Batch decides where the job runs.”

[Live scaling tradeoffs](system-design-interview-prep.md#when-do-i-need-ecs-kafka-flink-and-redis) · [VOD workflow and scheduling](system-design-interview-prep.md#where-do-step-functions-and-aws-batch-fit)
