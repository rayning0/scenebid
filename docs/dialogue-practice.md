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

**Say aloud (about 45 seconds).**

> “We put the analyzed scene and the viewer’s playhead on the same source timeline. Program date-time puts this segment at 00:10:30. The cooking frame is 216,000 PTS ticks later. At 90,000 ticks per second, that’s 2.4 seconds, so its source time is 00:10:32.400. The publisher SDK maps its playhead to that same timeline. If SSAI rewrites it, we use the publisher’s mapping back to source content. Even ten minutes behind live, the player sends that source position, and Go finds the interval containing it for that channel and feed epoch.
>
> “For an overlay, the ad has to be ready while the scene is still on screen. For a video break, I look up pre-break context and return candidates by the publisher’s wall-clock cutoff so it can build and stitch the pod. If eligible context is missing or stale, I use the agreed fallback.”

**If Jan asks how to test readiness.** If candidates are due at `00:20:40.000Z` and I reserve 200 ms for decisioning, eligible pre-break context needs to be readable by `00:20:39.800Z`. If it misses that mark, use the agreed fallback or return no-bid. For overlays, skip the ad if the playhead has passed its time range. The timing budget is illustrative.

**If Jan asks about PTS resets.** After a discontinuity, use a fresh time anchor to map PTS to source time. Change the feed epoch if the old and new timelines can reuse the same source position for different content. If the mapping is unclear, treat the context as unavailable.

[Program date-time and PTS](system-design-interview-prep.md#what-are-program-date-time-and-pts-and-how-do-they-relate-to-wall-clock-time) · [Match a live scene to the viewer](system-design-interview-prep.md#how-do-i-match-a-live-scene-to-what-this-viewer-sees)

### A live cue arrives. How do ads get selected, stitched, and measured?

**Say aloud (about one minute).**

> “The publisher’s SSAI detects an SCTE-35 cue for a 60-second break. Its ad server asks Kontext for candidates, sending the break ID, channel, break position on the source timeline, allowed ad durations, and a wall-clock response deadline.
>
> “Kontext uses the **break’s source position** to look up the latest eligible pre-break scene. Say it’s the pasta scene. The Go service adds the cookware context to an OpenRTB request to an SSP, filters the responses against the publisher’s constraints, and returns eligible candidates with their durations and VAST references by the deadline.
>
> “The **publisher’s ad server builds the final pod** across its demand sources. It can choose a 30-second cookware ad and two 15-second ads, subject to competitive separation. The **publisher’s SSAI** checks that the media is ready and stitches it into the viewer’s HLS playlist.
>
> “We measure playback separately. A bid win tells me the auction selected a bid. For each creative, I want start, quartile, and completion events from the publisher’s measurement integration. If the viewer leaves during the first ad, I shouldn’t count a start for the second.”

If Jan interrupts, answer the failure case in one sentence and return to the flow.

| Jan asks | You say |
|---|---|
| **“The cue arrived late. Now what?”** | “Use eligible context that’s already available and only call demand if there’s time left. Otherwise return no candidates by the cutoff so SSAI can use its prepared fallback.” |
| **“The highest bid can’t be stitched.”** | “The publisher uses the next eligible, ready creative that fits. A higher CPM is only useful if the ad can actually play.” |
| **“You filled only 45 of 60 seconds.”** | “The publisher fills the remaining 15 seconds with approved fallback media and resumes the live program at the planned boundary.” |
| **“The player downloaded the whole ad. Did it complete?”** | “A download can happen ahead of playback. I’d use a player playback event to establish that it reached completion and label server-side segment tracking as an estimate.” |

**Memorize.** “Kontext returns contextual candidates. The publisher ad server builds the pod. SSAI stitches it. Playback events tell us what ran.”

### It’s the Super Bowl and an entire audience reaches the break together. What breaks first?

**Whiteboard**

```text
120K candidate calls ÷ 6 sec = 20K requests/sec
20K × 3 SSPs = up to 60K outbound requests/sec
```

**Say aloud (about one minute).**

> “I’d size for the busiest break. If 120,000 sessions each need one candidate request within six seconds, that’s 20,000 requests a second during the burst. I’d also test a sharper one-second spike. These numbers are illustrative.
>
> “My first suspect is the calls to demand partners. If every request goes to three SSPs, that’s up to 60,000 outbound requests a second. Viewers can share the same pre-break scene context, so I’d load it into cache before the rush and group simultaneous requests for the same missing entry. The ad rules can still differ by session. I’d test where requests pile up and limit how many are in flight per publisher and SSP.
>
> “I’d stop waiting for bids while there’s still time to check them and reply. I’d return any eligible candidates or no-bid. The publisher’s ad server builds the pod. If our service is slow or unreachable, SSAI uses its prepared fallback so playback keeps moving.
>
> I’d prewarm it and coalesce simultaneous cache misses."

**Memorize.** “Size the burst, share the scene lookup, and protect playback. Reuse the pre-break context, cap demand fan-out, and return the candidates you have by the cutoff so publisher SSAI has time to use its fallback.”

**What does “prewarm and coalesce” mean?**

- **Prewarm means load it before the rush.** Flink writes available football scene windows to Redis as analysis finishes. If the break cue comes early enough, Go can find the eligible pre-break context and cache that lookup ahead of the burst. For example, cache “football, touchdown” for `p1:sports:e1:b14` under one agreed context policy. If analysis is late, the cue alone can’t supply those tags.
- **"Coalesce simultaneous cache misses" (Request Collapsing / Singleflight)**

  Even with prewarming, edge cases happen—such as a delayed SCTE-35 marker, a late-arriving AI inference result, or a regional cache node failing over—causing the key to be missing when millions of requests hit at the exact same millisecond (a **cache stampede** or **thundering herd**).
  - **How it works:** Instead of letting 50,000 concurrent ad-server threads all experience a cache miss and simultaneously hammer the upstream Flink state store or database for the exact same `pod_14` key, **request coalescing** (often called the **Singleflight pattern**) groups all identical in-flight requests on each server node.
  - **Payoff:** Only **1 request** actually goes upstream to fetch or compute the missing context; the other **49,999 requests wait in memory** for a few milliseconds and share that single result once it returns—protecting your backend from melting down.

```text
Flink → Redis scene windows → Go preloads shared break context
Burst → Go local cache hit → reuse context
      → local miss → one Redis lookup per key per Go instance
Shared context → apply each session’s ad rules and request bids
```

**If Jan pushes deeper**

| Jan asks | You say |
|---|---|
| **“Can you cache the same answer for everyone?”** | “I can share scene context by feed and break. I reuse candidate responses only where the demand contract and eligibility rules allow it. A retry for the same session and opportunity can reuse its original response if it is still valid.” |
| **“What if one SSP slows down?”** | “Limit how many calls are waiting on that SSP. Once it reaches the limit, use other eligible partners if there’s time. Give each publisher its own limits so one event can’t crowd out everyone else.” |
| **“Why not queue the excess traffic?”** | “Queue only work that can still finish before the cutoff. If it can’t, return no-bid while the publisher still has time for its fallback.” |
| **“How do you know the design worked?”** | “Load-test a synchronized break with one slow SSP. Track deadline misses, fill, and playback continuity separately. Fill can drop while the stream still plays cleanly.” |

[Super Bowl traffic and failure scenarios](system-design-interview-prep.md#how-do-i-handle-super-bowl-traffic-and-failures)

### How would you prove contextual ads improve results?

> “I’d pilot one publisher and one ad format. First I’d run in shadow mode to check that the scene matches are accurate, safe, and ready by the deadline. Then I’d compare contextual selection with the publisher’s existing approach, keeping demand access and placement rules comparable. For video breaks, I’d measure revenue per eligible opportunity, with fill, deadline misses, playback disruption, and brand safety as guardrails.”

### What if the channel worker dies or one model falls behind?

> “If the ingest worker dies, another worker takes over the feed from its last known progress, with a small overlap. Stable observation IDs let us deduplicate repeats. If vision falls behind but speech is ready, I can publish partial context and mark vision as missing. If the placement requires visual safety evidence, or the context is stale, I use the agreed fallback.”

### Why pick these services?

Say the matching line as you draw each box. The rates are illustrative, and the switch depends on what the simpler design can handle in a load test.

- **ECS for live CPU and GPU workers.** “I’d start with one machine. At roughly 1,700 segments a second, I need more workers if one machine can’t keep context fresh. ECS keeps the workers running and lets me add vision capacity without adding speech or CPU ingest capacity.”
- **Kafka for live observations.** “I’d start by writing results straight to Postgres. At about 3,300 observations a second, a one-minute outage leaves about 200,000 records to catch up on. I’d add Kafka if the Postgres path can’t absorb and replay that backlog without slowing scene lookups, or if several consumers need to replay independently.”
- **Flink for joining live results.** “A worker can combine speech and vision for one segment. I’d add Flink when that worker falls behind or we need it to recover unfinished joins after a crash. For example, publish ‘cookware’ now, then add ‘pasta’ when speech arrives for the same six seconds.”
- **Redis for scene lookups.** “I’d start with indexed Postgres reads and a short cache inside Go. If repeated reads during a break exceed our lookup budget, share recent context in Redis. At 500K decisions a second, even a 95% local cache hit rate can leave 25K lookups a second if each decision needs one lookup.”
- **Step Functions for VOD.** “One script is fine for a few simple jobs. I’d switch when coordinating retries and tracking what finished gets in the way. If vision fails on chunk 18, the workflow can retry it and reuse completed chunks before publishing.”
- **AWS Batch for VOD.** “I’d start with one CPU and GPU worker. If uploads arrive faster than they can finish and the queue keeps growing, Batch can schedule CPU and GPU jobs on suitable machines. Step Functions decides what runs next. Batch decides where the job runs.”

[Live scaling tradeoffs](system-design-interview-prep.md#when-do-i-need-ecs-kafka-flink-and-redis) · [VOD workflow and scheduling](system-design-interview-prep.md#where-do-step-functions-and-aws-batch-fit)
