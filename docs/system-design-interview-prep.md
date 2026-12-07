# SceneBid system design interview prep

Rehearsal guide for Jan’s interview. The [SceneBid README](../README.md) documents the demo and proposed architecture. Treat the scaled integrations, payloads, timings, service sizes, and decision policies here as interview assumptions. The local demo runs offline analysis, simulates demand, and renders overlays. The production flows below describe a proposal with publisher-owned playback and SSAI. Worked examples use independent channels, timelines, and assumptions.

## Table of Contents

- **Interview setup**
  - **Opening, requirements, and data model**
    - [What should I draw first?](#what-should-i-draw-first)
    - [What should I say first?](#what-should-i-say-first)
    - [What should I clarify and what are the minimum requirements?](#what-should-i-clarify-and-what-are-the-minimum-requirements)
    - [Which core entities belong on the whiteboard?](#which-core-entities-belong-on-the-whiteboard)
    - [What APIs and system interfaces map to the core entities for live TV and VOD?](#what-apis-and-system-interfaces-map-to-the-core-entities-for-live-tv-and-vod)
      - [Sample API requests and responses](#sample-api-requests-and-responses)
- **README diagrams and protocol examples**
  - **Architecture diagrams**
    - [What does the scaled live linear TV architecture look like?](#what-does-the-live-linear-tv-architecture-look-like)
    - [What does the scaled VOD architecture look like?](#what-does-the-vod-architecture-look-like)
  - **Cooking scene sequence diagrams**
    - [How does the player show a cooking overlay?](#how-does-the-player-show-a-cooking-overlay)
    - [How does the cooking scene inform an SCTE-35 break?](#how-does-the-cooking-scene-inform-an-scte-35-break)
  - **OpenRTB and VAST examples**
    - [How does the OpenRTB bid flow work for CTV?](#how-does-the-openrtb-bid-flow-work-for-ctv)
    - [What does a CTV OpenRTB bid request look like?](#what-does-a-ctv-openrtb-bid-request-look-like)
    - [What does a CTV OpenRTB bid response look like?](#what-does-a-ctv-openrtb-bid-response-look-like)
    - [What does the VAST response look like?](#what-does-the-vast-response-look-like)
    - [What are different Programmatic Ad Buying Models?](#what-are-different-programmatic-ad-buying-models)
- **Publisher integrations and content analysis**
  - **API contracts and data flow**
    - [What do the two publisher APIs receive and return?](#what-do-the-two-publisher-apis-receive-and-return)
    - [How does Go build the OpenRTB bid request from a publisher request?](#how-does-go-build-the-openrtb-bid-request-from-a-publisher-request)
    - [How does the cooking scene flow through both integrations?](#how-does-the-cooking-scene-flow-through-both-integrations)
    - [What goes into and comes out of each live TV step?](#what-goes-into-and-comes-out-of-each-live-tv-step)
    - [What goes into and comes out of each VOD step?](#what-goes-into-and-comes-out-of-each-vod-step)
  - **Live timeline and program identity**
    - [What are program date-time and PTS, and how do they relate to wall-clock time?](#what-are-program-date-time-and-pts-and-how-do-they-relate-to-wall-clock-time)
    - [What is an epoch and why do we need it in our Kafka and Redis keys?](#what-is-an-epoch-and-why-do-we-need-it-in-our-kafka-and-redis-keys)
    - [How do I match a live scene to what this viewer sees?](#how-do-i-match-a-live-scene-to-what-this-viewer-sees)
    - [How does EPG help identify the program?](#how-does-epg-help-identify-the-program)
  - **Sampling cadence and analysis windows**
    - [How often should I analyze the live HLS feed?](#how-often-should-i-analyze-the-live-hls-feed)
    - [How do I choose the analysis window?](#how-do-i-choose-the-analysis-window)
    - [How do I validate the analysis cadence and window?](#how-do-i-validate-the-analysis-cadence-and-window)
  - **Kafka and Flink**
    - [Why use Kafka for live observations?](#why-use-kafka-for-live-observations)
    - [What does a Kafka observation record look like?](#what-does-a-kafka-observation-record-look-like)
    - [How should I organize Kafka topics?](#how-should-i-organize-kafka-topics)
    - [How do I partition Kafka by channel?](#how-do-i-partition-kafka-by-channel)
    - [Why use Flink and what does its output look like?](#why-use-flink-and-what-does-its-output-look-like)
    - [What data does Flink keep in state?](#what-data-does-flink-keep-in-state)
    - [What aggregation window and flush interval should Flink use for live context?](#what-aggregation-window-and-flush-interval-should-flink-use-for-live-context)
    - [How should Flink handle late observations and watermarks?](#how-should-flink-handle-late-observations-and-watermarks)
    - [Do I need Kafka and Flink on day one?](#do-i-need-kafka-and-flink-on-day-one)
  - **VOD jobs and GPU capacity**
    - [How do I scale VOD analysis across independent assets?](#how-do-i-scale-vod-analysis-across-independent-assets)
    - [Where do Step Functions and AWS Batch fit?](#where-do-step-functions-and-aws-batch-fit)
    - [How do I parallelize across and within videos?](#how-do-i-parallelize-across-and-within-videos)
    - [How many GPU workers would I need?](#how-many-gpu-workers-would-i-need)
  - **Live inference and scaling**
    - [How do I estimate scale for live TV?](#how-do-i-estimate-scale-for-live-tv)
    - [How do the live TV estimates lead to the architecture?](#how-do-the-live-tv-estimates-lead-to-the-architecture)
    - [When do I need ECS, Kafka, Flink, and Redis?](#when-do-i-need-ecs-kafka-flink-and-redis)
    - [How do I scale live channel analysis?](#how-do-i-scale-live-channel-analysis)
      - [What runs the live inference worker pool?](#what-runs-the-live-inference-worker-pool)
    - [Should Flink run the models?](#should-flink-run-the-models)
- **SSAI and programmatic video ads**
  - **Cue detection, media preparation, and stitching**
    - [How does SSAI work inside a publisher?](#how-does-ssai-work-inside-a-publisher)
    - [How do VOD insertion and live break replacement differ?](#how-do-vod-insertion-and-live-break-replacement-differ)
    - [What if the selected creative cannot be stitched?](#what-if-the-selected-creative-cannot-be-stitched)
  - **Decision latency, auctions, and scene lookup**
    - [What does the Go decision service decide?](#what-does-the-go-decision-service-decide)
    - [How do I meet the SSAI deadline during a traffic spike?](#how-do-i-meet-the-ssai-deadline-during-a-traffic-spike)
    - [How do I select a programmatic ad under a deadline?](#how-do-i-select-a-programmatic-ad-under-a-deadline)
    - [How do you identify the scene associated with the ad break?](#how-do-you-identify-the-scene-associated-with-the-ad-break)
  - **Pod construction and fallback**
    - [Who assembles the pod?](#who-assembles-the-pod)
    - [What if one ad is only 15 seconds?](#what-if-one-ad-is-only-15-seconds)
    - [What if the pod is partially filled?](#what-if-the-pod-is-partially-filled)
    - [What if a DSP or SSP times out?](#what-if-a-dsp-or-ssp-times-out)
    - [How do you prevent two competitors in the same pod?](#how-do-you-prevent-two-competitors-in-the-same-pod)
- **Measurement and production readiness**
  - **Playback events and monitoring**
    - [How do you know whether the viewer watched the later ads?](#how-do-you-know-whether-the-viewer-watched-the-later-ads)
    - [What are weaknesses of server-side pixel tracking and how do we prevent fraud and other problems?](#what-are-weaknesses-of-server-side-pixel-tracking-and-how-do-we-prevent-fraud-and-other-problems)
      - [How do we detect SSAI spoofing?](#how-do-we-detect-ssai-spoofing)
    - [How do I make measurement reliable under retries and late events?](#how-do-i-make-measurement-reliable-under-retries-and-late-events)
    - [What should I monitor in production?](#what-should-i-monitor-in-production)
  - **Resilience, privacy, and rollout**
    - [How do I handle Super Bowl traffic and failures?](#how-do-i-handle-super-bowl-traffic-and-failures)
    - [How do I isolate publishers and protect viewer data?](#how-do-i-isolate-publishers-and-protect-viewer-data)
    - [How do I prove contextual targeting improves results safely?](#how-do-i-prove-contextual-targeting-improves-results-safely)
- **Scaling and failure deep dives**
  - **Reliability and serving**
    - [How do I handle failures and retries across the live and VOD pipelines?](#how-do-i-handle-failures-and-retries-across-the-live-and-vod-pipelines)
    - [What keys and partition counts would I use for Kafka, Flink, Redis, and PostgreSQL?](#what-keys-and-partition-counts-would-i-use-for-kafka-flink-redis-and-postgresql)
      - [What does recent channel context look like in Redis?](#what-does-recent-channel-context-look-like-in-redis)
      - [How does one ad break use the Redis cache?](#how-does-one-ad-break-use-the-redis-cache)
      - [How much live video history should Redis keep?](#how-much-live-video-history-should-redis-keep)
      - [What shard keys should I use and why?](#what-shard-keys-should-i-use-and-why)
    - [How do I recover with seven days of Kafka retention?](#how-do-i-recover-with-seven-days-of-kafka-retention)
    - [Do live TV and VOD need a load balancer or API gateway?](#do-live-tv-and-vod-need-a-load-balancer-or-api-gateway)
  - **Reporting and inference cost**
    - [Are these kappa designs and when should I add reconciliation or OLAP?](#are-these-kappa-designs-and-when-should-i-add-reconciliation-or-olap)
    - [How do I cut live and VOD inference cost with a temporal montage?](#how-do-i-cut-live-and-vod-inference-cost-with-a-temporal-montage)
- **Interview wrap-up**
  - [How do I close the interview in sixty seconds?](#how-do-i-close-the-interview-in-sixty-seconds)

## What should I draw first?

Practice live linear TV first, then VOD. For a live TV or FAST prompt, start with this compact end-to-end sketch. Use the cooking scene to trace how the same context can support an overlay during the scene and a video ad at the next break.

If he asks for **both diagrams**, say:

> “The publisher integrations and decisioning path are shared. I’ll first draw the common end-to-end path using live TV, then explain how I’d change the analysis side for VOD.”

That avoids drawing the player, SSAI, decision service, demand, and measurement pipeline twice.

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

Then expand the **publisher** box verbally or on the whiteboard:

- **Player/SDK:** overlay opportunities and rendering.
- **Publisher ad server/SSAI:** the ad server requests candidates and builds the final pod. SSAI stitches it into the manifest.

And expand the **analysis** box only if needed:

> “At larger scale, the worker publishes observations to Kafka, Flink aligns them, and Redis serves recent context. I could start with a simpler worker and store.”

This is still your README design. You’re just revealing it in layers.

| If Jan asks about… | What to draw or explain |
|---|---|
| Live analysis | Show the channel workers. At larger scale, they publish observations to Kafka, Flink aligns them by content time, and Redis serves recent context. A worker and context store can support the initial design. [README live architecture](../README.md#live-linear-tv-analyze-each-channel-feed-continuously) |
| VOD | Swap the live analysis path for S3 ingest, job orchestration, offline analysis, and indexed context keyed by asset version and offset. Keep the decision service and publisher integrations on the board. Start with this version if Jan’s scenario is VOD. [README VOD architecture](../README.md#vod-analyze-once-serve-many-viewers) |
| The ad transaction | Trace the opportunity from the decision service to the SSP and DSPs, then follow the bid and VAST back to the publisher. [README OpenRTB bid flow](../README.md#openrtb-bid-flow-for-ctv) |
| Playback | Separate the player’s overlay request and render path from SSAI’s video request and stitching path. [README cooking scene sequence diagrams](../README.md#follow-one-cooking-scene-through-the-whole-system) |

## What should I say first?

> “For this design, we continuously analyze the publisher’s live HLS feed once per channel and reuse timestamped scene context across viewers. Our Go service matches an ad opportunity to the relevant source content time. The publisher’s player requests and renders contextual overlays, and the publisher’s ad server requests candidates and builds the final pod, which SSAI stitches into HLS playback.”

| Hello Interview step | What to cover |
|---|---|
| Requirements · 5 min | Analyze publisher content and serve both ad formats. Match the viewer’s content position and return by the caller’s deadline, with safe fallback. Ask about live/DVR scope, caller deadline, and ownership. Defer math until it drives a decision. |
| Core entities · 2 min | Asset or channel/feed epoch, scene interval and version, opportunity or break, decision and creative, playback event. |
| API · 5 min | Two caller contracts and the media position in each. |
| Data flow · 5 min | Trace one cooking scene to both publisher integrations. |
| High-level design · 10–15 min | Sketch the common decision path and only the analysis path the scenario needs. |
| Deep dives · 10 min | Prioritize live timing, pod ownership and deadlines, or GPU throughput depending on Jan’s questions. Leave the rest of the hour for interaction. |

## What should I clarify and what are the minimum requirements?

```
Q: Design a contextual ad platform for streaming video. It should understand what’s happening in a scene and show a relevant ad.
```

Ask Jan six questions:

1. **Scope.**

- Should I start with live linear TV or VOD?
- Are we serving overlays during the program, video ads in breaks, or both?

2. **Ownership.**

- For video ad breaks, should our service return eligible ad candidates, or should it assemble the final ad pod?
- Does publisher own the video player, SSAI service, and ad server?

3. **Timing.**

- Can publisher send us the source content position for each opportunity?
- How quickly does it need our answer?

If Jan leaves those choices open, state the assumptions and move on:

> “I’ll start with live linear TV design but add VOD later if we have time. We analyze the publisher’s HLS feed. The player SDK requests and renders overlays. For video ad breaks, we return eligible candidates to publisher’s ad server. It builds the final ad pod, and the publisher’s SSAI stitches it into playback. I assume open-auction demand for our candidates.”

The publisher can also use direct campaigns and other deals when it fills the pod. For a live video break, the publisher maps the SCTE-35 cue to the source timeline and sends the channel, break ID, mapped start time, duration, and deadline. For an overlay, the SDK sends the channel and the source position the viewer is actually watching. If Jan chooses VOD, use a versioned asset and source offset, with preset cue points for breaks. [README publisher integrations](../README.md#scaling-scenebid-vod-and-live-linear-tv)

### Functional requirements

1. **Analyze live channels.** Continuously analyze each publisher’s HLS feed and produce timestamped scene context.
2. **Serve overlays.** Match the player’s source position to the scene and return an eligible overlay decision or no-fill.
3. **Support video ad breaks.** Use eligible pre-break context and the break’s constraints to return video ad candidates to the publisher’s ad server, or no-fill. The publisher selects and stitches the final pod.

### Non-functional requirements

1. **Meet the publisher’s deadline.** Return a usable response, including no-fill when appropriate. Start with an illustrative target of **p99 under 200 ms** for the decision API and confirm the actual deadline with Jan.
2. **Use the right scene.** A viewer watching ten minutes behind should get context for the scene on screen. Use the mapped source position and check that the context is still eligible for the opportunity.
3. **Keep serving during spikes and failures.** High availability. A popular break can trigger many ad calls at once. If a dependency fails or demand arrives too late, return the agreed fallback or no-fill in time for the publisher to keep playback going.

### Capacity estimation

> “I’ll sketch the design first, then size the parts where the numbers matter. Channel count drives analysis capacity. Concurrent viewers and synchronized breaks drive decision traffic.”

[Live TV scale example](#how-do-i-estimate-scale-for-live-tv)

---

## Which core entities belong on the whiteboard?

> “I’d draw content, scene, ad opportunity, and ad result. If we cover measurement, I’ll add a playback event.”

| Entity | What I’d write |
|---|---|
| Content | Channel `cook1` for live or episode `pasta42` for VOD |
| Scene | A time range tagged `pasta, cookware` |
| Ad opportunity | An overlay at a playback position or a video break with a duration |
| Ad result | An overlay decision or a list of video ad candidates, with a response ID |
| Playback event, if measuring | “Ad started” or “ad completed,” linked to the relevant ad occurrence |

### When do I need version, revision, or feed epoch?

Leave these off the first sketch. Bring them up if Jan asks how the design handles edits, late analysis, or timeline resets.

- **Asset version (**`v3`**)** identifies an edit of the video. If a new cut moves the pasta scene from minute 12 to minute 10, keep each cut’s annotations separate. A unique asset ID per cut can serve the same purpose.
- **Scene revision (**`2`**)** identifies an update to the same scene record. Vision first reports cookware, then speech adds pasta. Revision 2 lets Redis keep the newer result if an old write is retried. This is internal bookkeeping.
- **Feed epoch (**`e9`**)** identifies one generation of a live feed’s timeline. If a restart resets timestamps and causes positions to repeat, a new epoch keeps the old and new scenes separate. If the feed ID and source time already identify a position uniquely, that pair is enough for the opening sketch.

## What APIs and system interfaces map to the core entities for live TV and VOD?

> “The two ad calls share the same idea: tell us what’s playing and where. The player asks Go to choose one overlay. The publisher’s ad server asks Go for video candidates and builds the final pod.”

**Remember content + position.** Live uses **channel + [mapped source time](#how-do-i-match-a-live-scene-to-what-this-viewer-sees)**, such as `cook1 at 20:15:04 UTC`, even if the viewer is ten minutes behind. VOD uses **asset + offset**, such as `pasta42 at 12:10`.

| Interface | Minimum to explain | Result |
|---|---|---|
| Publisher supplies media | Live HLS feed or VOD file | Analysis produces timestamped scenes. |
| Internal scene lookup | Content + position | Scene tags and safety information. For breaks, look up eligible preceding context. |
| Player SDK asks for an overlay | Content + viewer’s source position | Overlay and its valid time range, or no-fill. |
| Publisher ad server asks for video candidates | Content + break position + break duration | Eligible video candidates or no-bid. The publisher’s ad server builds the pod and SSAI stitches it. |
| Publisher reports playback, if in scope | Ad occurrence + event type | Record an ad start, completion, or other event. |

Discuss deadlines, slot rules, authentication, and retry IDs when Jan asks for the full contract. The examples below are there for that follow-up.

### Sample API requests and responses

#### Live TV time fields

| Field                  | Where it appears           | What time it means                                                                                                                        |
| ---------------------- | -------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------- |
| `content_utc`          | Overlay request            | **Source time** of the scene the player is asking about.                                                                                  |
| `start_utc`, `end_utc` | Overlay response           | Start and end of the overlay’s valid window on the **source timeline**. The player checks its mapped playhead before showing the overlay. |
| `break_utc`            | Video ad candidate request | **Source time** at which the video break starts.                                                                                          |
| `deadline_utc`         | Video ad candidate request | **Actual UTC time** by which the publisher needs Go’s response. Requests for the same break can have different deadlines.                 |
| `occurred_at_utc`      | Playback event request     | **Actual UTC time** when the reported playback event occurred.                                                                            |

The HLS `#EXT-X-PROGRAM-DATE-TIME` **[tag can anchor the source timeline to UTC](#how-do-i-match-a-live-scene-to-what-this-viewer-sees)**. Use the difference between the frame’s PTS (presentation timestamp) and the segment’s anchor PTS to find the frame’s offset. If a segment starts at `20:15:00Z`, a frame four seconds in maps to `20:15:04Z`. A viewer ten minutes behind reaches that frame around `20:25:04Z` and still sends `content_utc=20:15:04Z`. An overlay ending at source time `20:15:09Z` is valid until that viewer reaches the same source position around `20:25:09Z`.

#### VOD time fields

| Field                | Where it appears           | What time it means                                                                                                                                      |
| -------------------- | -------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `content_ms`         | Overlay request            | Position the player asks about, in **milliseconds from start of original video**. Go uses it to find the scene and decide whether to return an overlay. |
| `start_ms`, `end_ms` | Overlay response           | Bounds of the overlay’s valid window, using the same asset timeline.                                                                                    |
| `cue_ms`             | Video ad candidate request | Preset break position chosen by the publisher, in **milliseconds from start of original video**.                                                        |
| `deadline_utc`       | Video ad candidate request | **Actual UTC time** by which the publisher needs Go’s response, just as in live TV.                                                                     |
| `occurred_at_utc`    | Playback event request     | **Actual UTC time** when the reported playback event occurred.                                                                                          |

In the samples below, the player asks about `content_ms=12400` (12.4 seconds), Go returns an overlay valid from `12000` to `18000` (12 to 18 seconds), and the publisher asks for video candidates at `cue_ms=120000` (2 minutes). All these offsets refer to the original cut of the asset, even if inserted ads shift elapsed playback time.

#### `POST /overlays`

**Go makes the overlay decision.** It may receive several OpenRTB bids, apply the publisher’s rules, and return one selected creative and its valid time range, or no-fill. The SDK checks the playhead before rendering. It receives a decision, so it needs neither a list of bids nor `price_cpm` to choose an ad.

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

**Live TV response · HTTP 200**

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

**VOD request**

```json
{
  "session_id": "s7",
  "opportunity_id": "o42",
  "content": {
    "asset_id": "pasta42",
    "asset_version": "v3"
  },
  "position": {
    "content_ms": 12400
  }
}
```

**VOD response · HTTP 200**

```json
{
  "status": "filled",
  "decision_id": "d-overlay-vod",
  "creative": {
    "id": "pan-overlay",
    "format": "image",
    "url": "https://ads.example.com/pan.png"
  },
  "valid_interval": {
    "start_ms": 12000,
    "end_ms": 18000
  }
}
```

#### `POST /candidates`

**The publisher’s ad server makes the final video selection.** Go can return eligible candidates with `price_cpm` and VAST details. The publisher’s ad server can combine them with its own demand and choose the final pod. There is no minimum of two candidates. The response may contain one, several, or no-bid.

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

**Live TV response · HTTP 200**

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

**VOD request**

```json
{
  "session_id": "s7",
  "break_id": "b77",
  "content": {
    "asset_id": "pasta42",
    "asset_version": "v3"
  },
  "break_position": {
    "cue_ms": 120000
  },
  "duration_s": 60,
  "allowed_ad_durations_s": [
    15,
    30
  ],
  "max_ads": 4,
  "deadline_utc": "2026-11-30T20:16:03.250Z"
}
```

**VOD response · HTTP 200**

```json
{
  "status": "candidates",
  "break_id": "b77",
  "response_id": "d-video-vod",
  "candidates": [
    {
      "creative_id": "cookware-30",
      "duration_s": 30,
      "vast_url": "https://ads.example.com/vast/d-video-vod/1",
      "advertiser_domain": "cookware.example",
      "price_cpm": 30
    },
    {
      "creative_id": "grocery-30",
      "duration_s": 30,
      "vast_url": "https://ads.example.com/vast/d-video-vod/2",
      "advertiser_domain": "grocery.example",
      "price_cpm": 24
    }
  ]
}
```

The live `break_utc` is on the source timeline, and the VOD `cue_ms` is an offset in the original asset. In both designs, `deadline_utc` is the **actual wall-clock time** by which the publisher needs the response. In the live example, a viewer ten minutes behind reaches the `20:15:14Z` source break at about `20:25:14Z` wall-clock time. The illustrative cutoff of `20:25:11.250Z` leaves 2.75 seconds for publisher preparation and stitching. The publisher sets the cutoff based on its workflow. In this example, each VAST URL addresses one candidate. The publisher’s ad server returns the final ordered pod to its SSAI workflow.

When there is no eligible ad before the cutoff, the overlay API can return no-fill and the player skips the overlay. The video candidate API can return no-bid with an empty candidate list. The publisher can still fill the break from its other demand or apply its fallback.

**Example no-fill response**

```json
{
  "status": "no_fill",
  "decision_id": "d-video-empty",
  "reason": "no_eligible_ad"
}
```

#### `POST /playback-events`

The same payload works for live or VOD. Assume the publisher selects both 30-second candidates from the live response above, in the order shown. For the delayed viewer, slot 2 finishes at about `20:26:14Z` wall-clock time. The publisher uses the same event ID on retry.

**Request**

```json
{
  "event_id": "evt9",
  "session_id": "s7",
  "decision_id": "d-video-live",
  "slot": 2,
  "type": "complete",
  "occurred_at_utc": "2026-11-30T20:26:14Z"
}
```

**Response · HTTP 204 No Content**

The event was accepted or its ID was already recorded. The response has no body.

## What does the live linear TV architecture look like?

Draw continuous feed analysis on one side and the publisher’s player and SSAI on the other, with both calling the Go decision service. [README Live linear TV architecture diagram](../README.md#live-linear-tv-analyze-each-channel-feed-continuously)

## What does the VOD architecture look like?

Draw offline analysis feeding a versioned scene store and the same two publisher integrations. [README VOD architecture diagram](../README.md#vod-analyze-once-serve-many-viewers)

## How does the player show a cooking overlay?

Use the first sequence diagram. The player SDK requests a decision for the current source scene and checks the playhead again before rendering. [README Cooking overlay sequence diagram](../README.md#follow-one-cooking-scene-through-the-whole-system)

## How does the cooking scene inform an SCTE-35 break?

Use the second sequence diagram. Publisher SSAI supplies the break position to its ad server, which requests candidates. Go looks up eligible pre-break context before asking demand. [README SCTE-35 break sequence diagram](../README.md#follow-one-cooking-scene-through-the-whole-system)

## How does the OpenRTB bid flow work for CTV?

Trace the break from SSAI to the publisher’s ad server, then the candidate request from that ad server to Go, the SSP, and DSPs. Then trace the candidates back to the publisher’s ad server and the final ordered pod from there to SSAI. [README OpenRTB CTV bid flow](../README.md#openrtb-bid-flow-for-ctv)

## What does a CTV OpenRTB bid request look like?

Point out the available pod duration, creative lengths, maximum ad count, floor, and bid timeout. [README OpenRTB bid request JSON](../README.md#bid-request)

## What does a CTV OpenRTB bid response look like?

Point out which impression the bid answers, its CPM, and the creative information used for eligibility. [README OpenRTB bid response JSON](../README.md#bid-response)

## What does the VAST response look like?

Point out the video media, duration, and event tracking URLs that the publisher integration can use. [README VAST response XML](../README.md#vast-response)

## What are different Programmatic Ad Buying Models?

> “Programmatic Guaranteed reserves an agreed volume at a fixed price. A Preferred Deal gives 1 selected buyer the option to buy at a fixed price. A Private Marketplace (PMP) auction is invite-only, and the Open Exchange lets a broad pool of buyers compete.”

Use cooking-channel bid request to explain how a PMP deal floor differs from the open-auction floor and from a negotiated fixed price. [README Programmatic Ad Buying Models](../README.md#programmatic-ad-buying-models)

## What do the two publisher APIs receive and return?

| Caller | Sample input | Sample output and caller action |
|---|---|---|
| Publisher player SDK | `session=s7, channel=cook1, epoch=e9, content_utc=20:15:04Z, format=overlay`. For VOD use `asset=pasta42, version=v3, content_ms=12400`. | `decision=d1, creative=pan-overlay, valid_until=20:15:09Z` or no-fill. SDK checks the playback position again before rendering. |
| Publisher ad server/SSAI | `break=b77, channel=cook1, epoch=e9, break_utc=20:15:14Z, duration_s=60, deadline=…`. For VOD send the asset version and preset cue time. | Eligible video candidates with durations and VAST references, or no-bid. The publisher’s ad server selects and orders the final pod, and SSAI stitches it. |

The SDK can ask at publisher-approved overlay opportunities, or prefetch opportunity windows from Kontext and request a decision shortly before the viewer reaches one. Recheck the window on seek, pause/resume, or scene change. Use a stable opportunity ID so a retry can return the same decision within its validity period.

## How does Go build the OpenRTB bid request from a publisher request?

> “The publisher tells Go what ad space is available and what can play. Go adds scene context, builds the OpenRTB request, and calls the SSP. The publisher’s ad server uses the candidates Go returns to build the final pod.”

There are two calls. **Publisher ad server → Go** uses `POST /video-ad-candidates`, the API we agree on with the publisher. **Go → SSP** uses OpenRTB. The short POST example focuses on the break and timing. A real integration must either send the other inputs or let Go look them up.

| OpenRTB fields | Where Go gets them |
|---|---|
| `app.bundle`, `device.devicetype` | The publisher sends app and device details where permitted. If it sends a registered placement ID that identifies the app, Go can look up the app bundle. |
| `app.content.title` | Publisher metadata for the program or asset. |
| `app.content.cat`, `cattax`, `keywords`, scene ID in `ext` | Go looks up eligible program context before the break. For example, use “cooking, cast-iron skillet” as keywords. Map category IDs to the taxonomy the SSP expects and set `cattax` so it knows how to interpret them. Share custom scene IDs only if the integration supports them. |
| `video.poddur`, `minduration`, `maxduration`, `maxseq` | The publisher supplies the offered duration, allowed ad lengths, and maximum ad count. A 120-second break may have only 30 seconds available to this demand path. Send the offered 30 seconds. If the publisher allows only specific lengths, preserve that rule when requesting and validating bids. |
| `video.mimes`, `protocols`, `bidfloor`, `pmp.deals` | Use the agreed placement and SSP configuration, with request-level overrides where supported. For example, the cooking placement accepts MP4 and has a $12.50 CPM open-auction floor. Include a deal only when it applies. |
| `id`, `imp[].id`, `tmax` | Go assigns IDs for the outbound bid request and impression. It sets `tmax` from the time remaining after context lookup, allowing time to check bids and reply. For example, with 130 ms left and 30 ms reserved, send at most 100 ms, subject to the SSP’s agreed limit. |

The publisher can call other demand partners in parallel. For this path, **Go calls the SSP** and returns eligible candidates or no-bid. The publisher’s ad server can combine those candidates with other ads, then send the ordered pod to publisher SSAI for stitching. [README CTV pod bid request](../README.md#bid-request) · [README bid flow](../README.md#openrtb-bid-flow-for-ctv)

## How does the cooking scene flow through both integrations?

Start with the chef making pasta. The HLS worker gets the relevant frames and audio, and the context pipeline publishes a timed interval tagged cooking, pasta, and cookware. The player can request an eligible overlay for that interval. The SDK checks that the scene still applies when the creative is ready, particularly after a seek or pause.

When the publisher’s SSAI detects a subsequent SCTE-35 break, it requests video demand with a mapped break time, duration, and deadline. Go looks up recent program context, asks eligible demand, and returns candidates or no-bid. The publisher’s ad server builds the pod and SSAI stitches it and the player or publisher reports creative-level playback. For VOD, use the same calls with asset offsets and a publisher-defined cue. [Both cooking sequence diagrams](../README.md#follow-one-cooking-scene-through-the-whole-system)

## What goes into and comes out of each live TV step?

Assume one publisher source timeline per channel/feed epoch. The HLS ingest below is separate from the publisher’s playback delivery.

| Step | Sample input → sample output | Why |
|---|---|---|
| Publisher HLS | Media playlist URL → `seg104.ts`, media sequence, PDT and discontinuity information | The same source media and timeline support analysis for all viewers of that feed. |
| Analysis worker | `seg104.ts` and adjacent media → timestamped frame samples, transcript spans, and vision observations | FFmpeg extracts media samples. Model workers do inference once per channel and can scale independently of viewers. |
| Kafka observations | Vision and speech events → durable records in `live.observations` keyed by publisher/channel/epoch | Replay model outputs and decouple inference throughput from alignment. |
| Flink alignment | Overlapping vision and speech spans → `scene=c91, [20:15:02.400Z,20:15:09Z), tags=[pasta,cookware], rev=1` | Keyed state and event time join out-of-order signals and publish revisions. |
| Redis context | Versioned scene upsert → recent time-indexed scenes with TTL | A fast lookup by feed and time serves both callers. Size retention for the supported delay or DVR window. |
| Go decisioning | Publisher request and matched context → ad decision or no-fill | Stateless API instances scale separately and enforce deadlines and publisher rules. |
| SSP/DSP demand | Eligible placement and contextual signals in a bid request → bid with creative and duration, no-bid, or timeout | Programmatic demand supplies eligible creatives. Use the README protocol examples. |
| Publisher SSAI and player | Break response and origin media → stitched HLS. Overlay decision and matching playhead → rendered overlay. | Publisher controls the manifest, presentation, and playback fallbacks. |
| Kafka playback/ad events | Collected event `{session:s7, decision:d1, creative:pan-overlay, type:impression}` → durable event for aggregation | Separates observed playback from serving decisions. The player sends events through an authenticated collection endpoint that validates and publishes them to Kafka. |

## What goes into and comes out of each VOD step?

| Step | Sample input → sample output | Why |
|---|---|---|
| Publisher ingest and S3 | Uploaded MP4 or MP4 URL from MRSS → `s3://source/pasta42/v3.mp4` plus asset identity | Durable source media. MRSS discovers new or updated assets. An asset version keeps analysis tied to the right edit. |
| EventBridge and SQS | S3 object-created event → queued `{asset:pasta42, version:v3, source_uri:…}` | EventBridge routes notifications. SQS absorbs ingest bursts and retries delivery. Deduplicate on asset/version and analysis version. |
| Step Functions | Job descriptor → tracked stage executions and artifact pointers | Runs dependencies and stage-specific retries. A queue consumer starts the workflow and acknowledges after a durable handoff. |
| CPU jobs | MP4 → probe metadata, audio, shot ranges, representative frames in S3 | FFmpeg and CPU compute handle decoding and extraction before GPU inference. |
| AWS Batch GPU jobs | Frame/audio artifact pointers and model version → transcripts and classified intervals in S3 | Queued GPU jobs suit offline analysis and variable arrival rates. Batch bounded work and pass pointers between stages. |
| Validation and publishing | Candidate intervals and evidence → validated, versioned published annotations | Check bounds, confidence and required safety fields. Promote a complete version so readers see a consistent scene set. |
| PostgreSQL | Published metadata → searchable scene rows keyed by asset/version and time interval | Durable metadata, publication state, and model lineage. Large artifacts stay in S3. |
| Redis | Published scene rows or cache fill → active scene index for `pasta42:v3` | Fast repeated interval lookups. Repopulate from durable published data. |
| Go and demand | `pasta42:v3, cue=15000ms, duration_s=30` and scene context → eligible video decision or no-fill | Same low latency decision path as live. The player uses this path for overlays with the current asset position. |
| Publisher HLS origin, SSAI, player | Publisher’s HLS plus selected video media → stitched manifest → playback. An eligible overlay decision → overlay rendering. | Publisher delivers the playback stream. The S3 copy above is the input to analysis. |
| Kafka → Flink → S3 reporting | Playback and ad events → deduplicated counts by campaign, creative and event type → reporting files | Kafka enables replay. Flink maintains rolling aggregates and handles late events. S3 keeps durable outputs. |

## What are program date-time and PTS, and how do they relate to wall-clock time?

> “Program date-time tells me where a segment starts on the publisher’s dated content timeline. PTS tells me when a frame or audio sample is presented on the media timeline. I use the segment’s program date-time plus the PTS offset to timestamp a frame. If the viewer is ten minutes behind, I still look up the timestamp of the content they’re seeing.”

| Time reference | What it means |
|---|---|
| **HLS program date-time (PDT)** | The `#EXT-X-PROGRAM-DATE-TIME` tag in a media playlist associates the first media sample of the following segment with an absolute date and time. The publisher defines what that date represents on its source timeline. [HLS specification](https://www.rfc-editor.org/rfc/rfc8216.html#section-4.3.2.6) |
| **Presentation timestamp (PTS)** | PTS tells the decoder when to present a video frame or audio unit on the media timeline. In MPEG-TS, PTS uses a 90 kHz clock. A difference of 216,000 ticks is 2.4 seconds. To turn that offset into a dated content position, use a validated PDT-to-PTS anchor in the same timeline region. [ITU-T H.222.0](https://www.itu.int/rec/dologin_pub.asp?id=T-REC-H.222.0-202308-S%21%21PDF-E&lang=e&type=items) |
| **Current wall-clock time** | The actual UTC time when a request arrives or a viewer plays a frame. Use it for deadlines and operational timing. Content lookup uses the mapped source position. |

**Example with a 10-minute delay.** The wall clock reads `00:20:30Z` when the viewer starts playing a segment tagged `#EXT-X-PROGRAM-DATE-TIME:2026-11-29T00:10:30.000Z`. That segment’s content time is ten minutes behind the current wall clock, for example because the viewer is watching from DVR or the publisher is airing a delayed feed. A cooking frame 2.4 seconds into the segment maps to `00:10:32.400Z` on the source timeline. Use that timestamp with the channel and feed epoch for the scene lookup. The observed ten-minute difference describes this example. It can change after a seek or when the viewer catches up.

The next question shows the conversion using actual PTS tick values and explains how to handle a change in timeline. [Live scene matching walkthrough](#how-do-i-match-a-live-scene-to-what-this-viewer-sees)

## What is an epoch and why do we need it in our Kafka and Redis keys?

> “A feed epoch is a generation ID for a channel’s source timeline. I keep it in the key so a new feed can’t accidentally reuse an old scene’s position. When the PTS counter reaches its maximum and starts again at zero, we keep the same epoch.”

In `p1:cook1:e9`, `p1` is the publisher, `cook1` is the channel, and `e9` is the feed epoch. Kafka uses this key to group observations from that timeline. Redis uses it in keys like `ctx:{p1:cook1:e9}:windows` to keep cached scenes for each generation separate.

| What happened? | What ingest does |
|---|---|
| **The PTS counter starts again at zero after reaching its maximum.** In MPEG-TS, it has 33 bits and ticks 90,000 times per second. It repeats every `2^33 / 90,000` seconds, about 26 hours and 31 minutes. If the counter starts above zero, the first return to zero happens sooner. | Account for the counter starting again at zero when calculating offsets and map to source UTC using the HLS program date-time anchor. If a frame still follows the previous one on the same timeline, keep `e9`. [ITU-T MPEG-TS timestamp specification](https://www.itu.int/rec/dologin_pub.asp?id=T-REC-H.222.0-199507-S%21%21PDF-E&lang=e&type=items#page=50) |
| **Unexpected reset or jump.** An encoder can restart, playout can switch inputs, or a stitched stream can change timestamp sequences. A reset may start at zero or another value. | Use `#EXT-X-DISCONTINUITY` when signaled and re-establish the PTS-to-source-time mapping from a trusted anchor. For example, PTS can restart at zero while the new segment’s program date-time advances to `20:16:00Z`. Keep `e9` if source positions still identify the right content. [HLS discontinuity rules](https://www.rfc-editor.org/rfc/rfc8216.html#section-4.3.2.3) · [HLS source-time mapping](https://www.rfc-editor.org/rfc/rfc8216.html#section-6.2.1) |
| **A replacement feed reuses a source position.** For example, the same channel and source time can now point to sports instead of the cooking scene cached earlier. | Start `e10` and use it for new Kafka observations and Redis lookups. Use the generation that matches the publisher’s playback mapping. If the mapping is unclear, treat context as unavailable until it is resolved. |

Send mapped **source UTC** as event time to Flink. Keep raw PTS and playlist sequence numbers for diagnostics and segment tracking. An epoch separates timelines. It does not repair a missing time anchor. Track expected returns to zero and unexpected timestamp jumps separately, since the counter period says nothing about how often a particular FAST feed restarts.

## How do I match a live scene to what this viewer sees?

Assume the publisher gives Kontext an HLS feed with a reliable `#EXT-X-PROGRAM-DATE-TIME` mapping, and the publisher agrees to send player or break positions on that same content timeline.

### Step 1: Find the segment’s program date-time

The analysis worker reads the HLS playlist:

```m3u8
#EXT-X-PROGRAM-DATE-TIME:2026-11-29T00:10:30.000Z
#EXTINF:6.000,
segment_104.ts

#EXTINF:6.000,
segment_105.ts
```

The explicit PDT anchors `segment_104.ts` at:

```text
00:10:30.000Z
```

For a subsequent segment without its own PDT tag, the worker can derive its approximate start using the preceding segment durations:

```text
segment_105 start ≈ 00:10:30.000Z + 6.000 seconds
                  = 00:10:36.000Z
```

The worker also tracks discontinuities and re-establishes or validates the mapping when the media timeline changes.

### Step 2: Map an analyzed frame to the segment’s timeline

Suppose the analysis worker identifies the start of a cooking scene **2.4 seconds into** `segment_104.ts`.

Using a simplified MPEG-TS example with a validated PTS anchor:

```text
Segment PDT:                00:10:30.000Z
Segment anchor PTS:         450,000,000 ticks
Scene-start frame PTS:      450,216,000 ticks
Time base:                  1 / 90,000 seconds
```

The worker calculates:

```text
Scene offset = (450,216,000 - 450,000,000) / 90,000
             = 2.4 seconds
```

Therefore:

```text
Scene start PDT = 00:10:30.000Z + 2.4 seconds
                = 00:10:32.400Z
```

That gives you a concrete explanation of **how a frame seen by the AI becomes a timestamp on the channel’s program timeline**.

For the scene end, repeat the mapping using the media position where the scene ends. If it ends in a different segment, use that segment’s mapping.

### Step 3: Store the scene interval and context

For example:

```json
{
  "publisher_id": "publisher-1",
  "channel_id": "cooking-channel",
  "scene_start_pdt": "2026-11-29T00:10:32.400Z",
  "scene_end_pdt": "2026-11-29T00:10:42.000Z",
  "context_tags": ["cooking", "pasta", "cookware"],
  "safety_assessment": "safe",
  "media_sequence": 104,
  "discontinuity_sequence": 7,
  "source_segment": "segment_104.ts",
  "processed_at": "2026-11-29T00:10:40.000Z"
}
```

Here:

- `scene_start_pdt` and `scene_end_pdt` identify the scene on the **content timeline**.
- `processed_at` tells you when analysis completed. It’s useful for measuring latency, but it is **not** the scene’s playback timestamp.
- Segment and discontinuity information help with **provenance and debugging**. They aren’t assumed to be shared identifiers across every rendition or personalized manifest.
- The safety assessment is an **illustrative AI result** that would need validation before being used as a hard policy decision.

In your architecture, the worker can publish observations through **Kafka**, with the processed scene context stored in **PostgreSQL and/or Redis**, depending on your retention and serving needs.

### Step 4: Match a viewer’s request

Suppose the publisher’s player integration maps the viewer’s current program position to:

```text
channel_id:   cooking-channel
content_time: 2026-11-29T00:10:36.400Z
```

Your decision service looks for the scene interval containing that time:

```text
scene_start_pdt <= content_time < scene_end_pdt
```

In this example:

```text
00:10:32.400Z <= 00:10:36.400Z < 00:10:42.000Z
```

**Match:** the viewer is in the cooking scene. The decisioning service can use `cooking`, `pasta`, and `cookware` when requesting an eligible overlay ad.

For a **video ad break**, the SSAI service would instead send the relevant break position. Kontext could retrieve the scene or a window of program context **before the break**, according to the publisher’s agreed policy.

For personalized SSAI, require the publisher to map stitched playback back to the source feed and epoch. Verify the mapping across seeks, restarts and discontinuities. A raw session-relative player time cannot identify the scene by itself.

## How does EPG help identify the program?

Suppose the publisher provides:

```text
Channel:       cooking-channel
Scheduled:     20:00–21:00 UTC
Program:       The Home Chef
Episode:       Episode 4 — Pasta Night
```

Your AI pipeline identifies:

```text
Channel:       cooking-channel
Scene:         20:15:02–20:15:08 on the agreed content timeline
Visual labels: chef, pasta, cookware
```

You can associate the scene with the EPG entry covering that time:

```text
Program: The Home Chef, Episode 4
Scene:   chef cooking pasta with cookware
```

That is useful for two reasons:

1. It provides **program-level context** in addition to scene-level context.
2. It can help locate a **known asset** that was analyzed ahead of time.

But I’d say **“corroborate the scheduled program”**, rather than “confirm the right program,” unless the publisher also gives you actual playout information. The channel could be running late, a schedule could change, or the PDT used by the feed could use a different reference than the EPG schedule.

For the interview:

> “I’d join the scene’s channel and timestamp to the publisher’s EPG to add the scheduled title and episode. If the publisher can provide actual playout or asset IDs, I’d use those to verify the mapping.”

---

## How often should I analyze the live HLS feed?

There are **three separate decisions** here:

| Decision | Example | Meaning |
|---|---|---|
| **How often to check the playlist** | Every 30 seconds in the baseline | How quickly the worker discovers new media. |
| **How much video to analyze per window** | Six seconds | How much content is grouped into one analysis unit. |
| **How often to sample frames** | Every three seconds | How many visual inputs are taken from that video. |

These are related, but they are not the same thing.

One poll can discover several new segments. Treat each segment as a separate analysis unit even when they arrive together.

### A concrete first design

Assume:

- The publisher’s HLS feed produces **six-second segments**.
- The feed is available to Kontext early enough to be useful.
- We want overlay opportunities during programs and recent context for upcoming breaks.

I would start with:

```text
Playlist monitoring:  Poll one lower-resolution variant every 30 seconds
Input unit:           Each new ~6-second HLS segment
Video sampling:       Initially 2–3 representative frames per segment
Audio:                Transcribe short overlapping audio chunks
Context output:       Produce timestamped observations as they are ready
```

Then aggregate observations into a short scene or context interval.

### Example

For these HLS segments:

```text
20:15:00–20:15:06   segment 104
20:15:06–20:15:12   segment 105
20:15:12–20:15:18   segment 106
```

The worker might sample:

| Segment | Example sampled frames | Audio |
|---|---|---|
| `104` | `20:15:01`, `20:15:04` | “Add the pasta to the pan.” |
| `105` | `20:15:07`, `20:15:10` | “Now stir in the sauce.” |
| `106` | `20:15:13`, `20:15:16` | “Let it simmer.” |

The video model might report a chef, a pan, and pasta. The transcription model reports the spoken words. The system aligns them on the agreed channel timeline and produces a context record.

**Important:** Two frames from a six-second segment do not prove what appeared in every frame during those six seconds. They provide evidence from sampled times. Scene boundaries and confidence should reflect what the system actually observed.

### How often should the playlist be checked?

For the 10K-channel baseline, poll one 640×360 variant every 30 seconds, with jitter across feeds. A one-minute rolling playlist overlaps successive polls at steady state. Fetch only unseen segments. Check freshness, sequence gaps and origin behavior. A missed poll, cache staleness, or a slow retry can consume the overlap.

A 30-second poll adds roughly 15 seconds of discovery delay on average and nearly 30 seconds in the worst case under regular updates. It fits feeds where pre-analysis or playback delay gives enough lead time. For time-sensitive overlays or sports, measure the full path from source availability through discovery, inference, context publication, decisioning, and creative readiness. If the lead time is too short, poll closer to segment publication or use a publisher-supported push or LL-HLS mechanism. Keep work ordered by useful deadline so an old batch cannot starve fresh segments. [Live HLS playlist reload rules](https://www.rfc-editor.org/rfc/rfc8216.html#section-6.3.4)

## How do I choose the analysis window?

> “Start with one six-second segment as the live inference unit. It is simpler to identify, retry, and publish, and it avoids waiting for another segment. Let Flink join adjacent evidence into a scene when needed.”

Two consecutive segments give speech and visuals more continuity, especially for sentences or actions that cross the boundary. A fixed 12-second unit can add up to six seconds of media wait if the second segment is unpublished. When both are already fetched, the main tradeoffs are model input size and a wider retry unit. Keep six seconds as the baseline and use a bounded audio overlap or a targeted two-segment pass when confidence is low and the deadline permits. Deduplicate overlapping evidence and avoid joining across discontinuities, program changes, or inserted ads.

The answer depends primarily on **deadline, context quality, and cost**.

### Shorter windows

Example: analyze every **six seconds**.

**Advantages:**

- Faster context updates.
- Better chance of catching a short scene before it ends.
- Less irrelevant content mixed into one analysis unit.

**Costs:**

- More frequent model invocations if each window becomes a separate request.
- Less audio and visual context per inference.
- More overhead and potentially noisier classifications.

### Longer windows

Example: analyze **two consecutive six-second** `.ts` **segments** as one roughly **12-second** window when a sentence or action spans the boundary.

**Advantages:**

- More context for understanding dialogue and a scene.
- Fewer model calls if windows are processed separately.
- Potentially better batching efficiency.

**Costs:**

- A result may arrive too late for a short overlay opportunity.
- A window can contain multiple scenes or cross a program/ad boundary.
- The system needs care when assigning one label to the whole window.

Keep both segments on the same continuous program timeline. The demo’s 15-second windows illustrate how a fixed window can cross a commercial boundary. [README demo analysis settings](../README.md#analysis-worker-command-and-parameters)

### The important latency calculation

Suppose you wait for a complete six-second segment before analysis begins.

A scene starts at the beginning of that segment:

```text
0 s:  scene starts
6 s:  complete segment becomes available
+2 s: download, decode, sample frames
+4 s: inference
+1 s: publish and store context
```

The result arrives about:

```text
6 + 2 + 4 + 1 = 13 seconds
```

after the segment began, under these **illustrative** assumptions.

If a scene starts just before the segment ends, the wait for the completed segment is shorter—but you may have very little evidence about that scene in the current segment.

So the decision isn’t simply “six-second window means six-second latency.” It is:

> **Wait for enough media + fetch/decode + inference + publish/aggregate + ad decision + creative readiness.**

For overlays, compare that with when the viewer reaches the intended content interval. For SSAI, compare it with the **stitcher’s deadline**, which may be earlier than the viewer’s actual break.

## How do I validate the analysis cadence and window?

I’d propose this process to Jan:

### Step 1: Ask what the product needs

> “Are we trying to place overlays within short scenes, or mainly choose ads for breaks using the previous minute of context?”

Those have different needs:

- A **short overlay scene** may require fast, fine-grained analysis.
- A **pre-break decision** may tolerate a broader rolling context window.
- **Brand safety** might require more conservative handling than simple topical classification.

### Step 2: Measure available lead time

For each integration, measure:

- When the relevant source media becomes available to Kontext.
- When enough media has arrived to classify the scene.
- When the player needs an overlay decision and loaded creative.
- When the SSAI service needs the ad response.

Do this with representative channels and players rather than assuming a fixed HLS delay.

### Step 3: Measure real throughput

Run a representative sample through the proposed pipeline and record:

- Segment discovery and download time.
- Decode and frame-extraction time.
- Speech transcription time.
- Vision inference time.
- Queueing and aggregation delay.
- Percentage of decisions for which context is ready by the deadline.

Your own SceneBid benchmark gives you a useful observation: its local model took approximately **15.35 seconds of vision inference per 15-second window in one run**. A serial pipeline at that rate has no practical headroom for queueing, variation, or other work. It is a useful prototype measurement, not a production throughput estimate.

### Step 4: Compare quality and cost

Try a small set of configurations, such as:

| Candidate | Frame samples | Window | What you learn |
|---|---:|---:|---|
| A | 1 every 6 s | 6 s | Lower cost, higher risk of missing brief visual events. |
| B | 1 every 3 s | 6 s | More visual coverage, higher cost. |
| C | 1 every 3 s | 12–15 s | More context per inference, but later output. |

These are experiments, not claims that one configuration will work for every channel.

Evaluate against **human-reviewed scenes**:

- Did we find the right object, brand, or topic?
- Did we miss a brief but important event?
- How accurate are the interval boundaries?
- Did we identify unsafe material correctly?
- Was the context ready before the decision deadline?
- What did it cost per channel-hour?

### Step 5: Adapt by content type

A FAST channel replaying a known cooking episode might be analyzed **before airtime**, while genuinely live sports may require low-latency analysis. A rapid montage or sports highlight might need denser sampling than a slow interview.

That gives you a strong interview answer:

> “I’d start with segment-sized windows and a modest frame sample, measure deadline success, accuracy, and cost, then tune by content type. For known FAST assets, I’d pre-analyze them when the publisher can map playout to the asset timeline.”

## Why use Kafka for live observations?

Think of Kafka as the **shared conveyor belt of observations**.

Different workers may produce results at different times:

- A vision worker detects a pan.
- A speech worker transcribes “add the pasta.”
- A safety classifier flags or clears a scene.
- A channel metadata service reports the scheduled program.

Kafka can carry those events so that downstream components can process them independently.

Your design could use it like this:

```mermaid
%%{init: {"flowchart": {"wrappingWidth": 180}}}%%
flowchart LR
    classDef wide width:180px;
    W["AI workers"] --> K@{ shape: h-cyl, label: "Kafka observations" }
    K --> F["Flink context<br />processing"]
    F --> R[("Redis: recent context")]
    F --> D[("PostgreSQL:<br />retained context")]
    class W,K,F,R,D wide
```

### What Kafka gives you

- **Decoupling:** Vision and transcription workers don’t have to call the decision service directly.
- **Buffering:** A temporary slowdown in a downstream consumer doesn’t immediately require stopping all producers, within configured capacity and retention.
- **Multiple consumers:** Context aggregation, monitoring, and offline evaluation can consume the same observations.
- **Replay:** A consumer can reprocess retained records, subject to retention and access policies.
- **Per-partition ordering:** Kafka preserves the order of records **as appended to a partition**.

One distinction: Kafka ordering is **not automatically scene-time ordering**. If a slow vision result for `20:15:00` is published after a fast transcription result for `20:15:06`, Kafka preserves that append order. Flink or another consumer must use the event timestamps to interpret the intended media-time order.

### Why not publish full video to Kafka?

For this design, Kafka messages would normally carry **metadata and observations**, not every HLS segment or video frame.

If downstream processing needs an extracted frame or evidence file, a message could carry an authorized **object reference** and metadata. The exact retention and access rules are design choices.

## What does a Kafka observation record look like?

I’d start with one topic for **timestamped channel observations**:

```text
Topic: live.observations
Key:   publisher_id + channel_id + feed_epoch
Value: timestamped observation
```

For example:

```text
Topic:     live.observations
Partition: 3
Offset:    104810
Key:       p1:cook1:e9
```

The partition and offset are Kafka metadata. Below is the value of that one record, a vision observation for segment 104:

```json
{
  "event_id": "p1:cook1:e9:seg104:vision:v1",
  "event_type": "vision_observation",
  "publisher_id": "p1",
  "channel_id": "cook1",
  "feed_epoch": "e9",
  "media_start_pdt": "2026-11-29T20:15:00.000Z",
  "media_end_pdt": "2026-11-29T20:15:06.000Z",
  "observed_frame_times": [
    "2026-11-29T20:15:01.000Z",
    "2026-11-29T20:15:04.000Z"
  ],
  "labels": [
    {"name": "chef", "confidence": 0.96},
    {"name": "pan", "confidence": 0.91},
    {"name": "pasta", "confidence": 0.89}
  ],
  "media_sequence": 104,
  "discontinuity_sequence": 7,
  "model_version": "vision-model-v1",
  "processed_at": "2026-11-29T20:15:09.000Z"
}
```

A transcription observation for the same channel and interval:

```json
{
  "event_id": "p1:cook1:e9:seg104:speech:v1",
  "event_type": "transcript_observation",
  "publisher_id": "p1",
  "channel_id": "cook1",
  "feed_epoch": "e9",
  "media_start_pdt": "2026-11-29T20:15:01.500Z",
  "media_end_pdt": "2026-11-29T20:15:04.500Z",
  "transcript": "Add the pasta to the pan.",
  "model_version": "speech-model-v1",
  "processed_at": "2026-11-29T20:15:15.000Z"
}
```

These JSON messages are **illustrative**. You might use JSON initially and choose a schema-controlled format such as Protobuf or Avro if interoperability and schema evolution justify it.

The key detail is that each observation contains:

- **Which publisher and channel?**
- **Which media-time interval?**
- **What did the model observe?**
- **When was it processed?**
- **Which model and source produced it?**

`media_start_pdt` is the event’s content-time reference. `processed_at` measures when the system finished the work. In MPEG-TS, PTS is a media-clock value. Convert it to a source UTC time with the playlist’s time anchor. Keep that source time separate from processing time and the Kafka record timestamp.

## How should I organize Kafka topics?

I’d keep the initial topic design simple:

| Topic | What goes into it | Example key |
|---|---|---|
| `live.observations` | Vision and transcription observations. | `publisher_id:channel_id:feed_epoch` |
| `live.context` | Aggregated scene or short-window context produced downstream. | `publisher_id:channel_id:feed_epoch` |
| `ad.playback.events` | Decisions, impressions, ad starts, completions, and errors, as supported by the integration. | Depends on the ordering and processing needs. |

You could split vision and transcription into separate topics if they have different producers, security rules, retention, throughput, or consumers:

```text
channel-vision-observations
channel-transcript-observations
```

Start with the combined topic because one Flink job reads both. Split the topics when, for example, vision needs longer retention or a separate consumer. Keep media bytes in the media store and put only observations or references in Kafka. A separate segment-pointer topic is useful if polling and inference need a durable handoff. In the README design the ingest worker calls inference directly, so that topic is optional.

Match key encoding and partitioning if you want the same partition numbers in separate topics. Those are still separate logs. Equal counts and keys alone don’t place both records on the same Flink worker. Flink groups by feed key and uses source times to join them. This can move records between workers. Size retention for the outage you need to recover from. Two hours can work for replaceable live observations if recovery and catch-up fit inside that period. The guide’s seven-day example is a separate recovery assumption. [Kafka recovery example](#how-do-i-recover-with-seven-days-of-kafka-retention)

Likewise, the `ad.playback.events` topic is **separate from content analysis**. Its best partition key depends on whether a consumer needs ordering by decision, session, campaign, or something else. There isn’t one universally correct key for all event-processing jobs.

## How do I partition Kafka by channel?

Suppose:

```text
Topic: live.observations
Partitions: 64
```

The producer sends each event with a key such as:

```text
p1:cook1:e9
```

With a consistent key-based partitioner and an unchanged partition count, records with the same key go to the same partition.

A possible distribution might be:

| Channel key | Example partition |
|---|---:|
| `p1:cook1:e9` | 3 |
| `p1:news1:e2` | 8 |
| `p2:sport1:e3` | 3 |

The numbers are illustrative; multiple channels can share a partition.

Here is a slice of that **one topic**. It has partitions 0–63. Each partition has its own offsets and can contain records from many feeds. The placements and offsets are illustrative.

```text
live.observations (64 partitions)
  Partition 3
    104810  p1:cook1:e9    vision  seg104  20:15:00–06
    104811  p2:sport1:e3   speech  seg550  20:15:00–06
    104812  p1:cook1:e9    vision  seg105  20:15:06–12
    104813  p1:cook1:e9    speech  seg104  20:15:01.5–04.5
  Partition 8
    98201   p1:news1:e2    vision  seg880  20:15:00–06
    98202   p1:news1:e2    speech  seg880  20:15:02–05
  Other partitions omitted
```

Notice that speech for segment 104 was appended **after** vision for segment 105. Kafka preserves offset order within the partition. It does not sort by the time in the video. Flink uses the source interval to put late speech back with segment 104. [Kafka partition ordering](https://kafka.apache.org/43/design/design/)

### Why key by channel?

It makes channel-based processing natural:

> “All observations for the same channel go through the same logical stream, so a consumer can maintain channel-specific context.”

For **10,000 channels**, imagine one Kafka topic named `live.observations` with **64 partitions** for an initial load test. A topic is the named stream. A partition is one ordered log within that stream. The key tells the producer which log to write to. For example, the cooking channel’s vision and transcript records both use `p1:cook1:e9`, so both go to partition 3 in the example above. The sports channel can share partition 3 and still have its own records and Flink state. With 10,000 channel keys, you would average about **156 keys per partition** if they were evenly distributed.

- **Estimate the record rate.** If each channel publishes one vision record and one transcript record every six seconds, that’s about **3,300 records/s** across the topic, or **52 records/s per partition** on average. At 1 KB per record, that’s about **3.3 MB/s** before replication. These are observations, independent of the viewer-facing ad request rate.
- **Compare 64, 128, and 256.** At about 3,300 combined speech and vision records/s, the averages are **52, 26, and 13 records/s per partition**, respectively. Gemini’s 13/s estimate at 128 partitions assumes a vision-only topic with one record per segment. Start with 64 as a load-test baseline. Try 128 or 256 if you need more parallel Kafka readers for bursts or recovery and the work can actually be spread across them. One reader can handle multiple partitions. The partition count bounds useful parallelism at the Kafka source for that topic and group, while Flink’s downstream operators and GPU services are sized separately. More partitions also add broker and operational overhead.
- **Check the busiest partition.** The average hides uneven traffic. Suppose partition 3 receives 200 records/s during synchronized fetch batches and its consumer processes 150/s. Its backlog grows by 50 records/s while that burst lasts. Check whether it catches up before the context is too old to serve.
- **Fix the bottleneck you measured.** If several busy feeds land together, redistribute them across more partitions and give the consumer group capacity to read those partitions. If one feed alone produces 200 records/s, adding partitions leaves that key together. First reduce excess observations or parallelize the expensive work before grouping by feed. If every partition falls behind because Redis writes are blocked, fix the Redis write path.

### Two important limits

1. **One partition can contain many channels.** A partition is not the same thing as a channel.
2. **A single hot channel key goes to one partition.** Adding more partitions does not automatically split that key’s work across partitions.

If one channel becomes a bottleneck, you could partition more finely—for example, by channel and bounded time bucket—and later merge results. But that makes ordering and aggregation more complicated. I’d start with channel keys and change the scheme only if measurements justify it.

Also, increasing the partition count can change where a key maps under common partitioning schemes. If ordering across that change matters, plan the migration rather than assuming the mapping stays fixed.

## Why use Flink and what does its output look like?

Think of Flink as the **worker that listens to observations and builds a useful, time-aligned context**.

Your vision and audio models can finish at different times. Flink can:

1. Read events from Kafka.
2. Group them by channel.
3. Use their **media timestamps** to associate observations with the relevant time interval.
4. Handle a bounded amount of out-of-order arrival.
5. Maintain short-lived state while observations for a window arrive.
6. Produce an aggregated context record.

Flink’s event-time processing uses **watermarks** to represent progress through event time, and its stateful processing can recover from checkpoints when configured appropriately.

### Concrete Flink example

Flink receives:

```text
Vision:
20:15:00–20:15:06
chef, pan, pasta

Transcript:
20:15:01.5–20:15:04.5
"Add the pasta to the pan."
```

It groups both by:

```text
publisher-1:cooking-channel
```

And produces something like:

```json
{
  "publisher_id": "publisher-1",
  "channel_id": "cooking-channel",
  "context_start_pdt": "2026-11-29T20:15:00.000Z",
  "context_end_pdt": "2026-11-29T20:15:06.000Z",
  "visual_labels": ["chef", "pan", "pasta"],
  "transcript_excerpt": "Add the pasta to the pan.",
  "context_tags": ["cooking", "pasta", "cookware"],
  "context_version": 1,
  "status": "provisional"
}
```

It could then:

- Publish this result to `channel-context` in Kafka.
- Update **Redis** for fast recent-context lookups.
- Write or asynchronously persist retained context to **PostgreSQL**.

The exact sink design depends on consistency and recovery requirements. A production implementation needs idempotent writes or other appropriate coordination so retries don’t create incorrect duplicate results.

### Is this a “scene”?

Not necessarily. A six-second time window is a **context window**. It may contain part of a scene, a whole scene, or a scene transition.

To produce true scene intervals, you’d need scene-boundary signals or logic to merge/split neighboring observations. For the initial design, calling it a **timestamped context window** is more precise.

## What data does Flink keep in state?

This is an important distinction for Jan.

### Kafka stores records in topics

For example:

```text
topic: channel-observations
key:   publisher-1:cooking-channel
value: vision or transcript JSON
```

Kafka retains those records according to configured policies.

### Flink processes records and maintains processing state

While combining observations, Flink may hold state such as:

```json
{
  "channel_key": "publisher-1:cooking-channel",
  "window_start": "2026-11-29T20:15:00.000Z",
  "window_end": "2026-11-29T20:15:06.000Z",
  "vision_labels_received": ["chef", "pan", "pasta"],
  "transcript_received": "Add the pasta to the pan.",
  "emitted_version": 1
}
```

That is **conceptual Flink state**, not necessarily a JSON document you would manually save in Flink.

Flink uses state to remember what it has seen while processing. With a configured state backend and checkpoint storage, it can recover that processing state after failures. The resulting context should be written to a serving or durable store appropriate for queries.

A clean way to explain it:

> “Kafka holds the stream of observations. Flink reads and joins or aggregates them, using state while it waits for related observations. Redis serves recent context to the ad decision service; PostgreSQL can retain context for later lookup.”

## What aggregation window and flush interval should Flink use for live context?

> “I’d group speech and vision over one source segment, about six seconds. I’d publish as soon as there’s useful evidence. I’d wait up to one second to combine updates only if it saves Redis writes and still leaves enough time for the ad.”

| Setting | Starting point | Why |
|---|---|---|
| **Aggregation window** | One source segment, about **6 seconds** in this design. Use its actual start and end times. | Speech and vision describe the same slice of video. Publish context for that slice and merge adjacent results later if the scene continues. |
| **Flush interval** | **Publish immediately** when useful context arrives or changes. If writes are too frequent, wait **up to 1 second** from the first ready update to combine nearby changes. | Publishing early leaves more time for ad selection and preparation. A short wait can turn two Redis writes into one. With no changes, there is nothing to publish. |

**Cooking example.** Both models are analyzing the segment from `20:15:00` through `20:15:06` on the source timeline.

| Wall-clock time | What Flink publishes |
|---|---|
| `20:15:10` | Vision reports cookware. Flink publishes version 1 for that six-second segment and marks speech as pending. |
| `20:15:11` | Speech adds “pasta.” If the update is still useful, Flink publishes version 2 for the same segment. |

If publisher policy requires both signals, version 1 stays ineligible for that decision and the caller gets the agreed fallback if the deadline arrives first. If both results arrive within a configured one-second wait, Flink can publish one combined update. Keep that wait only if the write savings justify the delay.

These are starting assumptions. With 30-second playlist polls, publish ready results from the batch as they become useful. A fast flush cannot recover time spent waiting for the playlist. Watermarks and allowed lateness govern how long Flink can accept corrections. A usable first result can be published before the window closes. [Watermark versus ad deadline](#watermark-versus-ad-deadline)

## How should Flink handle late observations and watermarks?

Suppose these observations describe the same six-second interval:

| Observation | Media interval | Arrives in Kafka |
|---|---|---|
| Vision | `20:15:00–20:15:06` | `20:15:09` |
| Transcript | `20:15:00–20:15:06` | `20:15:14` |

The transcript arrived five seconds after the vision result. Flink can use the **media time** to associate it with the correct interval, even though it arrived later.

But for live ads, you cannot wait forever for every model.

A simple initial policy might be:

> “Emit useful context when the required observations arrive, or emit a clearly marked partial result when an operational deadline is reached. If a late result arrives, update the stored context where it still has value.”

This is a design choice, not a built-in guarantee.

### Watermark versus ad deadline

These are different:

- A **watermark** is Flink’s view of event-time progress and helps determine how to handle event-time windows.
- An **ad deadline** is when the publisher needs the decision.

A watermark alone does not guarantee a result will arrive before a wall-clock deadline. If one input stalls or a model is slow, the system needs an explicit timeout, idleness policy, partial-result behavior, and fallback.

Also, once an overlay’s intended moment has passed, a late transcript may improve stored analytics but cannot retroactively fix that already-missed ad opportunity.

## Do I need Kafka and Flink on day one?

Probably not.

For an initial version:

```text
HLS feed → analysis worker → Redis / PostgreSQL → ad decision service
```

The worker can combine a small number of observations itself.

Add **Kafka** when you need buffering, replay, or independent consumers.

Add **Flink** when the stream-processing problem becomes substantial—for example:

- Many channels.
- Multiple asynchronous model outputs.
- Out-of-order or late observations.
- Rolling context windows.
- Stateful processing and recovery requirements.

That is consistent with your README’s point that a simpler worker plus Redis can be sufficient initially.

### What I’d say to Jan

> “I’d start by following the publisher’s HLS playlist and processing each new segment. If segments are about six seconds, I might initially sample two or three frames per segment and transcribe short audio chunks. I’d treat that as an experiment: measure context accuracy, analysis cost, and whether the result arrives before the player or SSAI deadline.
>
> As the system grows, the vision and speech workers can publish timestamped observations to Kafka, keyed by publisher and channel. Flink can combine observations by channel and media time, accounting for results that arrive out of order. The output goes to Redis for recent low-latency lookups and to durable storage if we need longer retention.
>
> I’d use the publisher’s EPG to enrich the scene with the scheduled program, but I’d rely on the agreed media-timeline mapping to match the actual scene to a viewer.”

That gives Jan a concrete design, explains **why** each component is there, and leaves room for him to challenge your window size, partitioning, or deadline assumptions.

---

If you want, I can:

- Explain how to handle late AI results in Flink
- Describe how to integrate actual playout information with EPG
- Outline steps to tune analysis window and sampling rate

## How do I scale VOD analysis across independent assets?

Suppose a publisher gives Kontext **one million VOD videos**, each averaging **30 minutes**, and wants the initial catalog analyzed within **30 days**.

That’s:

```text
1,000,000 videos × 30 minutes
= 30,000,000 video-minutes

30,000,000 video-minutes ÷ 30 days
= 1,000,000 video-minutes per day
```

The system doesn’t have to process one million videos at once. It needs sufficient sustained processing capacity to meet the deadline.

A natural architecture is:

```mermaid
%%{init: {"flowchart": {"wrappingWidth": 180}}}%%
flowchart TD
    classDef wide width:180px;
    S["S3: source videos"] --> Q["SQS: analysis work"]
    Q --> CPU["CPU workers:<br />prepare media"]
    CPU --> GPU["GPU workers:<br />AI inference"]
    GPU --> OUT["S3 and database:<br />results"]
    class S,Q,CPU,GPU,OUT wide
```

The basic unit of work could initially be **one video**, then become **one video chunk** when that improves scheduling, recovery, or parallelism.

### What each component does

### S3: store source media and results

Store:

- Source MP4.
- Extracted audio or frame references if needed.
- Transcript and visual observations.
- Versioned final scene/context results.
- Analysis metadata: model version, timing, status, and errors.

### SQS: hold work that needs processing

An example job message:

```json
{
  "job_id": "job-812",
  "publisher_id": "publisher-1",
  "video_id": "episode-42",
  "source_uri": "s3://publisher-videos/episode-42.mp4",
  "analysis_version": "v1"
}
```

The queue lets you absorb bursts and distribute work across workers.

**The message should remain small.** It contains a reference to the video, not the video bytes.

### CPU workers: prepare the media

Use CPU-oriented workers for tasks such as:

- Probe video with `ffprobe`.
- Extract audio with FFmpeg.
- Detect shot boundaries.
- Extract representative frames.
- Split work into timestamped chunks.

Some of these stages might be grouped into one job initially rather than creating a separate distributed service for each operation.

### GPU workers: run the models

Use GPU capacity for inference when benchmarks show it’s beneficial:

- Speech transcription.
- Vision-language analysis.
- Other classifiers that benefit from GPUs.

Not every stage must use a GPU. Your own SceneBid benchmark found CPU Whisper competitive for that particular short clip and model. The right choice depends on throughput, batch size, model, hardware, and cost—not simply whether a GPU is available.

### Merge and publish

Once a video’s chunks have been analyzed:

1. Combine transcript and visual observations.
2. Map results to the video’s timeline.
3. Validate the output.
4. Publish the resulting scene context for ad decisioning.

## Where do Step Functions and AWS Batch fit?

Your README already proposes both. They have different jobs:

| Service | Role in your design |
|---|---|
| **SQS** | Holds work waiting to be processed. |
| **Step Functions** | Coordinates workflow steps, dependencies, retries, and completion. |
| **AWS Batch** | Schedules containerized jobs on available compute, including GPU resources. |
| **S3** | Stores source media and analysis artifacts. |

For one video, Step Functions could coordinate:

```text
Probe video
  → prepare frames and audio
  → run transcription and vision
  → merge results
  → validate and publish
```

AWS Batch can schedule jobs against CPU or GPU resources. It also supports array jobs when you want to submit many related jobs.

Step Functions’ Distributed Map can orchestrate large numbers of parallel child executions. AWS documents up to **10,000 parallel child executions per Map Run**, subject to applicable quotas and workload design. That is an orchestration limit—not a promise that you have 10,000 GPUs available.

### Do you need all of them immediately?

No. Depending on complexity:

- A worker can pull a job from **SQS** and process an entire video.
- **Step Functions** becomes useful when you need visible multistage coordination, retries, branching, and completion tracking.
- **AWS Batch** becomes useful when scheduling substantial containerized CPU/GPU jobs.

For Jan, the useful point is the separation:

> “SQS queues the work, Step Functions coordinates the workflow, and AWS Batch provides scheduled CPU/GPU compute.”

## How do I parallelize across and within videos?

You have two levels of parallelism.

### A. Across videos

This is the simplest:

```text
Worker 1 → video A
Worker 2 → video B
Worker 3 → video C
```

For a huge catalog, distribute different videos across many workers.

### B. Within one video

For a long video, split it into bounded chunks:

```text
Episode 42:
  chunk 1 → 00:00–05:00
  chunk 2 → 05:00–10:00
  chunk 3 → 10:00–15:00
```

Different workers can process chunks concurrently. Each result retains its **asset ID and original time offsets**, then a merge stage combines them in timeline order.

You may include a small overlap or boundary-handling logic so speech or scenes that cross chunk boundaries aren’t lost. The merge must deduplicate overlapping output and reconcile boundaries.

### Don’t over-split

If you create millions of tiny jobs, scheduling, model initialization, storage requests, and coordination may cost more than the inference itself.

For example, six-second chunks might be useful as **logical analysis windows**, but that does not mean you must launch a brand-new GPU container for every six seconds of video. A persistent worker can process many windows while keeping the model loaded.

That distinction is particularly important in your design:

> **Analysis window size and compute-job size do not have to be the same.**

## How many GPU workers would I need?

Let’s do the math only because it informs the design, as you prefer.

Using the one-million-video backlog:

```text
Required:
1,000,000 video-minutes per day
```

That is:

```text
1,000,000 / 1,440
≈ 694 video-minutes processed per real minute
```

Suppose a benchmark shows **one GPU worker** can sustain:

```text
10 video-minutes of analysis per real minute
```

Then the theoretical minimum is:

```text
694 / 10 ≈ 69.4

≈ 70 GPU workers
```

But that is an **idealized lower bound**. It assumes continuous utilization, no failures, no bottlenecks, no reanalysis, and that this one throughput number covers the full required workload.

If effective utilization were illustratively **70%**, the rough estimate becomes:

```text
694 / (10 × 0.70)
≈ 99.1

≈ 100 GPU workers
```

Those numbers are **not benchmarks or an infrastructure recommendation**. They show how you would size from a real measurement.

In practice, measure each stage separately:

- CPU preparation throughput.
- Speech throughput.
- Vision throughput.
- Model-server concurrency and batching.
- Storage and network throughput.
- Queue wait.
- Failure and retry rates.
- GPU availability and startup delay.

If transcription and vision need different GPU resources, size them separately. A fast vision stage does not compensate for a transcription stage that is falling behind.

## How do I estimate scale for live TV?

> “I’d size analysis for 10,000 feeds and decision serving for 10 million concurrent viewers. Three opportunities every ten minutes gives 50,000 decisions per second on average. A 10× peak target is 500,000 per second. I’d model a synchronized sports break separately.”

These are illustrative planning assumptions. Assume one request per opportunity across the overlay and video paths, before retries.

| Input or derived load | Whiteboard estimate |
|---|---:|
| FAST channels | 10,000 |
| Average total concurrency | 10 million viewers |
| Opportunities per viewer | 3 per 10 minutes |
| Average decision rate | 10M × 3 ÷ 600 = 50K requests/s |
| Decisions per day at that average | 50K × 86,400 ≈ 4.3B |
| Initial peak target | 50K × 10 = 500K requests/s |
| Manifest reads | 10K × 2 per minute ≈ 330/s |
| Six-second segments across one variant per feed | 10K ÷ 6 ≈ 1,700 segments/s |
| Decision API targets | p95 < 150 ms, p99 < 200 ms, publisher timeout 250 ms |

Poll one lower-resolution variant per channel, for example 640×360, twice per minute. A one-minute playlist holds about ten segments. Each steady-state poll discovers about five new ones, which explains the gap between ~330 manifest reads and ~1,700 new segments per second. At an illustrative 500 kbps per variant, ingest bandwidth is about 5 Gbps before overhead and retries. Lower resolution can reduce transfer and decode work. Measure inference savings too, since some models normalize input resolution internally.

The 250 ms timeout covers the decision call. The publisher needs separate time for media readiness and stitching. Estimate measurement traffic independently from decision QPS. [Live polling cadence](#how-often-should-i-analyze-the-live-hls-feed) · [Sports burst and failover](#how-do-i-handle-super-bowl-traffic-and-failures) · [README capacity and tradeoffs](../README.md#capacity-and-tradeoffs)

## How do the live TV estimates lead to the architecture?

> “I’d draw the simple flow first. Then I’d size the two sides separately. Ten thousand feeds drive the analysis work. Ten million viewers drive the ad calls. Those numbers tell me where to add workers, where to buffer results, and where to cache them.”

Once the basic flow is on the board, use the [scale estimates](#how-do-i-estimate-scale-for-live-tv) to expand it one step at a time:

| What the estimate tells me | What I’d add to the sketch and why |
|---|---|
| **10K feeds, ~330 playlist polls/s, ~1,700 new segments/s.** | **CPU ECS ingest workers.** One always-running service polls playlists and uses FFmpeg to decode and timestamp segments. Divide channels across tasks. If a task can sustain an illustrative 50 segments/s at the deadline, 1,700 ÷ 50 gives about 34 tasks before adding room for bursts and failures. |
| **~1,700 segments/s into each model path**, assuming every segment gets speech and vision analysis. | **Separate speech and vision ECS services.** Keep models loaded so each new segment can start promptly. If testing gives 20 vision segments/s per GPU, that’s about 85 GPUs before extra capacity. Measure speech separately. Use CPUs for speech if they meet the deadline at acceptable cost. The rate sizes the pool. Continuous work and tight deadlines favor long-running services. |
| **~3,300 observations/s** if each segment produces one speech and one vision record. | **Kafka.** If Flink stops for a minute, roughly 200,000 observations can wait in Kafka and be replayed after it restarts. Use a publisher, channel, and feed-epoch key so records for the same feed travel together. This is the reason to add a durable buffer even if the raw write rate could fit on a simpler system. |
| **Speech and vision can finish at different times across 10K feeds.** | **Flink.** Suppose vision says “cookware” first and the transcript adds “pasta” a second later. Flink groups them by feed and source time, publishes ready context, and updates that same window when speech arrives. Use it when we need this running join, late updates, and recovery from saved progress. A simple worker can handle an initial version. |
| **50K decision calls/s on average, 500K/s initial peak, p99 under 200 ms as an API target.** | **Redis plus a separate Go serving tier.** Store recent scene windows so Go can look up a channel and source time quickly. At a big break, 1,000 requests on one Go instance can share one read for the same scene, while still applying each request’s ad rules. Load-test Go, Redis, and partner limits separately. Bidding and response time also have to fit inside the API budget. |

The task and GPU counts are illustrative benchmark results for sizing practice. Draw the full live diagram if Jan wants to see how the pieces connect. Otherwise, add the boxes for the part he wants to explore and keep the publisher branches visible. [Opening sketch](#what-should-i-draw-first) · [README live architecture](../README.md#live-linear-tv-analyze-each-channel-feed-continuously)

## When do I need ECS, Kafka, Flink, and Redis?

> “I’d start with a continuously running worker, Go, and an indexed PostgreSQL table. I’d add each component when it solves a measured problem. Channels drive analysis load. Viewers drive ad calls. Those two numbers can grow independently.”

Here are three **interview scenarios**, using six-second segments, two observations per segment, and three ad calls per viewer per ten minutes. The tiers are examples to test, with no automatic cutoff between them.

| Scenario | Analysis load | Decision traffic, average / 10× peak | What I’d try first |
|---|---:|---:|---|
| 10 FAST channels, 10K concurrent viewers | ~2 segments/s, ~3 observations/s | 50/s / 500/s | One always-running CPU process or ECS task, with a warm model process if needed. Join results in the worker and write context to PostgreSQL. |
| 100 channels, 100K concurrent viewers | ~17 segments/s, ~33 observations/s | 500/s / 5K/s | Replicate ingest and model workers as needed. Keep a simple join. Try a short cache in each Go instance first, or shared Redis if database reads or cache consistency become a problem. Add a durable queue if work must survive a process restart. |
| 10K channels, 10M concurrent viewers | ~1,700 segments/s, ~3,300 observations/s | 50K/s / 500K/s | Benchmark CPU and model pools separately. Test Kafka and Flink if replay and late-result handling are needed. Test Redis plus per-instance caching for the read bursts. |

### What limits should I actually measure?

- **CPU and GPU workers.** ECS runs tasks. The practical limit depends on the machine, model, and deadline. If a CPU task can keep up with 50 segments/s under burst testing, that’s roughly 300 feeds at six seconds per segment before allowing for failures. If a GPU sustains 20 vision segments/s, that’s about 120 feeds per GPU before spare capacity. A pilot of ten feeds might still need a GPU if the chosen model is too slow on CPU. At fleet scale separately check AWS task, instance, and accelerator quotas and how fast you can add capacity. [AWS ECS quotas](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/service-quotas.html)
- **Kafka.** Add it when multiple consumers need to independently reread results, or when a consumer outage must not lose observations. Start with direct writes, or a managed work queue such as SQS for a single processing pipeline that needs durable handoff. At 3,300 observations/s and 1 KB each, the input is about 3.3 MB/s before replication. Test broker disk and network, retention, and how quickly the busiest partition catches up after an outage. The 500K ad calls/s do not go through this observation topic.
- **Flink.** Start by collecting speech and vision for each segment in the ingest worker, with a deadline for the slow result. Add Flink when results arrive independently and you need to update old windows, keep unfinished joins across restarts, or catch up in parallel. Even 100 feeds might justify it if those recovery requirements matter. Test with late speech and an unavailable worker. If the job processes 4K observations/s while 3.3K/s still arrive, it clears only 700 queued records/s. Check whether that is fast enough for the product. [Apache Flink on latency and throughput](https://flink.apache.org/2022/05/18/getting-into-low-latency-gears-apache-flink-part-one/)
- **Redis.** Start with indexed PostgreSQL lookups or a short cache inside Go. Add shared Redis when repeated reads miss your lookup latency budget or multiple Go instances need the same rapidly changing context. Suppose 500K decision calls/s use one context lookup each and an in-process cache serves 95%. The remaining lookup rate is 25K/s, before counting individual Redis commands per lookup. Load-test that rate with the busiest channel, realistic record sizes, writes, and failover. A single Redis shard can hit limits on memory, CPU, or network. Viewer count alone cannot tell you which one.

## How do I scale live channel analysis?

Live TV differs because each channel keeps producing media. You can’t just let the backlog grow until tomorrow.

Suppose you monitor **10,000 channels**, each producing an average six-second segment:

```text
10,000 channels / 6 seconds
≈ 1,700 new segments per second
```

That is an average illustrative arrival rate. Size GPU pools from measured segments per second per GPU at the latency target, then allow headroom for bursts and failures. HLS segments can arrive in bursts, and the number and size of inference requests depend on your sampling and grouping strategy.

A good starting architecture:

```mermaid
%%{init: {"flowchart": {"wrappingWidth": 180}}}%%
flowchart TD
    classDef wide width:180px;
    H["Publisher HLS feeds"] --> I["Channel ingest<br />workers"]
    I --> M["Inference<br />worker pool"]
    M --> K@{ shape: h-cyl, label: "Kafka observations" }
    K --> F["Flink context<br />aggregation"]
    F --> R[("Redis: recent context")]
    class H,I,M,K,F,R wide
```

### Channel-ingest workers

Each worker owns or is assigned some set of channels. It:

1. Follows each HLS playlist.
2. Identifies newly available segments.
3. Downloads the necessary media.
4. Extracts timestamped frames and audio.
5. Sends bounded analysis requests to the inference pool.
6. Records progress so another worker can recover after failure.

You can scale ingest workers by assigning channels across instances.

### What runs the live inference worker pool?

> “I keep three services running. One fetches and decodes the video on CPUs. The other two keep the speech and vision models loaded on GPUs.”

Take a six-second segment where a chef adds pasta to a pan:

| Service | What goes in | What comes out |
|---|---|---|
| **Ingest, one ECS service on CPU** | An HLS playlist and `segment_104.ts` | FFmpeg extracts six seconds of audio and three frames. The ingest code labels them with their source content times. |
| **Speech-to-text, one ECS service on GPU** | The timestamped audio | “Add the pasta to the pan,” with start and end times. |
| **Vision, a separate ECS service on GPU** | The three timestamped frames | “Frying pan, pasta, stovetop,” with the times where they were visible. |

ECS keeps copies of each service running. The ingest service sends both requests at once and publishes each finished result to Kafka. If vision times out, it can still publish the transcript and mark vision as missing. Flink combines the results after Kafka.

If vision falls behind while speech is on time, add vision workers alone. If a smaller speech model meets the deadline on CPU, use it there. For VOD, Step Functions and AWS Batch start jobs for an asset or chunk and track them through completion. [AWS ECS GPU task definitions](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/ecs-gpu.html)

### Context aggregation

Vision and speech observations arrive asynchronously. Kafka and, if justified, Flink can align them by channel and media time before publishing recent context.

### Control backlog

For live analysis, monitor:

```text
How far behind the latest usable channel media is our analyzed context?
```

If analysis takes longer than video arrives for a sustained period, lag grows. Remedies might include:

- More inference capacity.
- Smaller or faster models.
- Fewer sampled frames.
- Separate CPU and GPU bottlenecks.
- More efficient batching.
- Pre-analysis of known FAST assets.
- Dropping or prioritizing work under an explicitly defined policy.

If you intentionally skip work to catch up, mark the resulting gap. Don’t serve stale context as though it describes the current scene.

## Should Flink run the models?

> “No. In this design, the live inference services run the models before Kafka. Flink reads their completed observations and combines them by channel and source content time.”

For example, vision publishes a cookware observation for `cook1/e9` from 20:15:00 to 20:15:06. Speech later publishes a transcript for 20:15:01 to 20:15:04. Flink joins those overlapping intervals and emits updated context for Redis. If Flink restarts, it can replay those observations from Kafka without calling either model again. [README live architecture](../README.md#live-linear-tv-analyze-each-channel-feed-continuously)

## How does SSAI work inside a publisher?

> “SSAI polls the channel’s HLS playlist and asks the ad server for VAST when it sees a break. SSAI stitches prepared ads into the viewer’s playlist. The player uses timed metadata and its playback clock to call the SSAI API at each ad milestone. SSAI validates the event and fires the matching VAST beacons.”

Follow one 30-second break on the cooking channel, from the first cue to the midpoint beacon. The APIs, IDs, timings, and fallback policy are illustrative.

```mermaid
sequenceDiagram
    participant O as Channel HLS origin
    participant F as SSAI manifest fetcher
    participant S as Publisher SSAI service
    participant A as Publisher Ad server
    participant M as Creative preparation
    participant P as Publisher player
    participant T as VAST tracking endpoints
    participant R as Publisher reporting

    Note over M: Prepackage creatives with timed ID3 metadata
    loop While the live channel is active
        F->>O: 1. Poll source HLS media playlists
        O-->>F: Rolling playlists with segments and break cues
        F->>S: 2. Make latest playlist and normalized break available
    end
    P->>S: 3. Start session or refresh playback playlist
    S->>A: 4. Request ads for the upcoming break
    Note over A: Combine direct demand with candidates from Go and other sources, then assemble pod
    A-->>S: Ordered VAST ads with inline creatives or wrappers
    Note over S: Resolve wrappers and save media and event URLs
    S->>M: 5. Check creative readiness
    M-->>S: Compatible packaged renditions
    Note over S: Bind VAST event URLs to a session-specific ad instance
    S-->>P: 6. Return stitched playlist and provide ad-instance context
    loop As playback reaches ad milestones
        P->>S: 7. Call SSAI API with ad instance and playback milestone
        Note over S: Validate and deduplicate the event
        S->>T: 8. Send the matching VAST tracking request
    end
    S->>R: 9. Record delivery milestones for reconciliation
```

### 1. Fetch the channel playlist

**Input:** The origin’s rolling HLS playlist for `cook1`. Here’s what one poll sees. The SCTE-35 payload is abbreviated.

```m3u8
#EXTM3U
#EXT-X-VERSION:6
#EXT-X-TARGETDURATION:5
#EXT-X-MEDIA-SEQUENCE:103
#EXT-X-PROGRAM-DATE-TIME:2026-11-30T20:15:25Z
#EXT-X-DATERANGE:ID="cue-77",START-DATE="2026-11-30T20:15:30Z",PLANNED-DURATION=30,SCTE35-OUT=0x...
#EXTINF:5.000,
https://origin.example.com/cook1/program-103.ts
```

**Output:** A shared view of the channel with segment 103 and cue 77. The fetcher can reuse that view across viewer sessions until the next poll.

### 2. Turn the cue into a break

**Input:** Cue 77 says the break starts at source time `20:15:30Z` and is planned to last 30 seconds.

**Output:** An internal break record such as `channel=cook1, break=b77, source_start=20:15:30Z, planned_duration_s=30`. Use the same break ID when the cue reappears on the next poll. Use the actual return cue when available to determine where program resumes. For VOD, the input is a preset asset cue, such as two minutes into an episode. [HLS mapping for SCTE-35 cues](https://www.rfc-editor.org/rfc/rfc8216.html#section-4.3.2.7.1)

### 3. Start or look up the viewer session

**Input:** The player opens `cook1` and requests a playback playlist.

**Output:** A session record such as `session=s7, channel=cook1, profile=720p, next_break=b77`. Later playlist requests still use `s7`. Save that session’s decision for `b77` so a playlist refresh or bitrate switch keeps the same ads in the same order.

### 4. Ask the ad server for ads

**Input:** SSAI sends the publisher’s ad server a request like this. The field names are an example of an internal API.

```json
{
  "session_id": "s7",
  "channel_id": "cook1",
  "break_id": "b77",
  "duration_s": 30,
  "allowed_ad_durations_s": [15],
  "max_ads": 2
}
```

**Output:** The ad server returns VAST XML describing an ordered **pod**, the ads selected for the break. It can evaluate direct campaigns, deals, and programmatic bids under the publisher’s rules. Here’s an excerpt from the response. The second ad’s inner XML is omitted.

```xml
<VAST version="4.2">
  <Ad id="pan15" sequence="1">
    <InLine>
      <AdSystem>Publisher Ad Server</AdSystem>
      <AdTitle>Cookware offer</AdTitle>
      <Impression>https://track.example.com/pan15/impression</Impression>
      <Creatives>
        <Creative>
          <Linear>
            <Duration>00:00:15</Duration>
            <TrackingEvents>
              <Tracking event="midpoint">https://track.example.com/pan15/midpoint</Tracking>
            </TrackingEvents>
            <MediaFiles>
              <MediaFile delivery="progressive" type="video/mp4" width="1280" height="720">
                https://ads.example.com/source/pan15.mp4
              </MediaFile>
            </MediaFiles>
          </Linear>
        </Creative>
      </Creatives>
    </InLine>
  </Ad>
  <Ad id="grocery15" sequence="2">
    <!-- Second ad's InLine details omitted -->
  </Ad>
</VAST>
```

The ad server’s plan is **15 seconds of cookware, then 15 seconds of grocery**, for 30 seconds total. A VAST wrapper can point to another VAST document. Follow it only within the time available and retain the applicable tracking URLs. [README VAST example](../README.md#vast-response)

### 5. Turn VAST into a playable ad plan

**Input:** Ordered VAST ads, the media preparation service’s list of ready HLS renditions, and the publisher’s playback requirements. A *rendition* is a version of the same video at a particular quality.

**Output:** A session-specific plan that the stitcher can use:

| Slot | Break offset | Ad instance | Ready media for the 720p playlist |
|---|---|---|---|
| 1 | 0–15 s | `ai1` for `pan15` | `pan15/720p/0.ts` through `2.ts` |
| 2 | 15–30 s | `ai2` for `grocery15` | `grocery15/720p/0.ts` through `2.ts` |

The MP4 in VAST identifies source media. The stitcher uses prepared HLS segments that the player can play at each required quality. Record the VAST tracking URLs under `s7/ai1` and `s7/ai2`. The same prepared ad can play for many viewers, but each occurrence has its own ID. If slot 2 is unusable at the cutoff, replace it with another compatible ad or a 15-second fallback under publisher policy. [What if the creative cannot be stitched?](#what-if-the-selected-creative-cannot-be-stitched)

### 6. Write the viewer’s stitched playlist

**Input:** The channel’s program playlist, break boundaries, and the ready ad plan above. Suppose the upstream feed signals a return to program at `20:16:00Z` and segment 110 is available.

**Output:** A media playlist for `s7`. This is one 720p snapshot showing the complete replacement break. Each ad is three five-second segments. The player gets the slot-to-ad-instance mapping and a short-lived tracking token separately under the example API contract.

```m3u8
#EXTM3U
#EXT-X-TARGETDURATION:5
#EXT-X-MEDIA-SEQUENCE:103
#EXTINF:5.000,
https://origin.example.com/cook1/program-103.ts
#EXT-X-DISCONTINUITY
#EXTINF:5.000,
https://media.example.com/pan15/720p/0.ts
#EXTINF:5.000,
https://media.example.com/pan15/720p/1.ts
#EXTINF:5.000,
https://media.example.com/pan15/720p/2.ts
#EXT-X-DISCONTINUITY
#EXTINF:5.000,
https://media.example.com/grocery15/720p/0.ts
#EXTINF:5.000,
https://media.example.com/grocery15/720p/1.ts
#EXTINF:5.000,
https://media.example.com/grocery15/720p/2.ts
#EXT-X-DISCONTINUITY
#EXTINF:5.000,
https://origin.example.com/cook1/program-110.ts
```

The discontinuity tags signal timestamp changes in this example. Keep break boundaries aligned across qualities so switching bitrate preserves the same break. [HLS discontinuity rules](https://www.rfc-editor.org/rfc/rfc8216.html#section-4.3.2.3)

### 7. Use a timed cue to report playback

**Input:** The first cookware segment includes timed ID3 metadata, a small tag carried in the media with an associated playback time. Here is its decoded value at the ad’s start. The JSON shape is illustrative.

```json
{"type":"ad_start","creative_id":"pan15","duration_ms":15000}
```

The packaged cue can be shared across sessions. The player combines its playlist position with the session’s ad plan to identify `ai1`. This also handles the same creative appearing twice. When the playhead reaches 7.5 seconds into this ad, it reports midpoint.

**Output:** An API call from the player to SSAI, with its tracking token in the authorization header.

```http
POST /v1/ad-events
Authorization: Bearer <tracking-token>
Content-Type: application/json

{"session_id":"s7","ad_instance_id":"ai1","event":"midpoint","ad_position_ms":7500}
```

### 8. Fire the matching VAST beacon

**Input:** The player’s midpoint report and the tracking URL SSAI saved for `s7/ai1`.

**Output:** SSAI verifies the token and ad instance, checks for a duplicate using `s7/ai1/midpoint`, and calls the tracking endpoint directly. For example, `GET https://track.example.com/pan15/midpoint` returns `204`. A player retry of the same milestone should count once. Record the outcome if the tracking endpoint times out. [Server-side tracking and duplicate events](#what-are-weaknesses-of-server-side-pixel-tracking-and-how-do-we-prevent-fraud-and-other-problems)

### 9. Compare selected ads with what played

**Input:** The pod decision, the stitched ad instances, player reports, and beacon responses.

**Output:** For example, `b77 / ai1 / midpoint / reported / beacon HTTP 204`. If the viewer leaves at 8 seconds, slot 1 has no completion report and slot 2 has no start report. Reporting can show two ads selected, one started, and zero completed for this session.

### When exactly does each beacon fire?

For the **15-second** cookware ad, these times are relative to the start of that ad. Slot 2 starts its own clock at zero.

| Playback reported to SSAI | Beacon SSAI fires if provided in VAST |
|---|---|
| Ad starts | Impression and start, as defined by the integration |
| 3.75 seconds | First quartile |
| 7.5 seconds | Midpoint |
| 11.25 seconds | Third quartile |
| Ad finishes | Complete |

The player may download all three segments before it reaches midpoint. In this design, the API call comes from the player’s playback clock. SSAI sends the third-party tracking request. [Tracking modes](https://www.ltvadx.com/blog/ssai-ad-tracking-server-side-vs-client-side-beacons)

## How do VOD insertion and live break replacement differ?

> “VOD gives me a known asset and cue, so I can prepare ahead. For live, I work backward from when the publisher must publish the stitched playlist and budget for the cue and creative being late.”

- **VOD example.** The publisher inserts a 30-second ad at the 12:00 content cue in `pasta42:v3`. In an illustrative stitched timeline, a playhead at 12:40 maps to 12:10 of source content. The SDK uses that source offset for an overlay lookup and suppresses program overlays during the ad under the assumed policy.
- **Live example.** On `cook1/e9`, an SCTE-35 cue maps to 20:15:30Z on the source content timeline. SSAI requests video ads early enough to publish the next playlist, then replaces the publisher-designated break window and resumes program at the mapped return point. A DVR viewer may play the break later. The lookup still uses 20:15:30Z and the same feed epoch. Follow the publisher’s cue-update and fallback policy if live break duration changes. [README live and VOD publisher integrations](../README.md#scaling-scenebid-vod-and-live-linear-tv)

## What if the selected creative cannot be stitched?

> “I’d give SSAI a cutoff for checking the ad media. If it can’t play by then, use a ready backup and keep the stream moving.”

A **creative** is the ad itself. Say a cookware ad wins a 30-second slot, but its video URL returns 404 or it lacks an audio track the publisher requires.

1. **Check before publishing the playlist.** Resolve the VAST response, which describes the ad and points to its media. Check that the files are reachable, fit the slot, and are available in the formats the player needs.
2. **Use a ready replacement.** If there’s time, take the next eligible, compatible ad. If there isn’t, publisher SSAI can use a prepared house ad, a slate (a filler clip), or the original break content, depending on its policy.
3. **Record the reason.** Log “ad won, media missing” against the creative and decision IDs. That explains why a winning ad never played. [README VAST example](../README.md#vast-response)

## What does the Go decision service decide?

> “For a video break, Go decides which scene context to share, which demand partners to ask, how long to wait, and which bids are eligible to send back. The publisher’s ad server chooses and orders the final pod, and SSAI stitches it.”

- **Context.** Match the VOD cue or live break to source content time. Use context that is available by the deadline and permitted to share.
- **Routing.** Enrich the request and send it to approved demand partners within the time budget.
- **Eligibility.** Check timely bids against format, duration, price floors, and publisher policy. Return the eligible candidates with VAST markup or references, or return no-bid.

If the publisher delegates an auction across Go’s demand, Go can choose a candidate or shortlist under the agreed rules. For an overlay, Go can choose the ad for that placement. The local SceneBid demo does this with simulated demand. [Who assembles the pod?](#who-assembles-the-pod)

## How do I meet the SSAI deadline during a traffic spike?

> “Start with when the publisher needs the stitched playlist. Give our ad decision its own cutoff and leave the publisher enough time to prepare the ad or choose a fallback.”

Suppose SSAI gives our Go service **150 ms**. Here’s one possible budget:

| Time | What happens |
|---|---|
| First 20 ms | Read already-computed scene context from Redis and apply the basic ad rules. |
| Next 90 ms | Ask eligible demand partners in parallel. Stop waiting at the same cutoff for all of them. |
| Next 20 ms | Check the bids that arrived and prepare the response. |
| Last 20 ms | Leave room for normal variation and return the result. |

- If one partner responds at 70 ms and another misses the cutoff, use the eligible bid that arrived if the auction rules allow it.
- If 1,000 callers on one server need the same scene, share one Redis read. Apply viewer and campaign rules to each request as needed.
- If no eligible ad arrives in time, return **no-bid**. The publisher can still fill the break from other demand or use its fallback, such as slate. If SSAI retries the same break for the same session, use the same request ID so the retry can reuse a valid decision. [Super Bowl failure scenarios](#how-do-i-handle-super-bowl-traffic-and-failures)

## How do I select a programmatic ad under a deadline?

> “For video, I’d return the bids that can actually run and arrived before the cutoff. The publisher’s ad server chooses among those bids and its other demand.”

Suppose there is one **15-second** opening after a cooking scene. These bids are illustrative. **CPM** is the price per thousand impressions.

| Bid | What I’d do |
|---|---|
| 30-second cookware ad at $20 CPM | Reject it. The ad is too long. |
| 15-second cookware ad at $16 CPM | Keep it if it passes the publisher’s rules and arrives on time. |
| 15-second ad at $22 CPM that arrives after the cutoff | Leave it out of this decision. SSAI already needs its answer. |

The auction follows the agreed price floors, deal priorities, safety rules, and restrictions on competing advertisers in the same break. If the request is for an overlay, also check that the player supports the creative’s format and that it can still appear during the scene.

The buying platform often checks the campaign’s **budget** (total spend limit), **pacing** (how quickly it should spend), and **frequency cap** (how often a viewer can see the ad). For example, if our service owns a three-impression cap and the viewer has already seen the ad three times, pass on it. Enforce a cap we own with a retry-safe, atomic check and reservation, then reconcile it with playback. If the viewer can’t be identified under the privacy rules, use the agreed contextual-only or no-fill policy. [README CTV bid flow](../README.md#openrtb-bid-flow-for-ctv)

## How do you identify the scene associated with the ad break?

**Short answer:** Match the break to the same content timeline used by our analysis, then retrieve the agreed pre-break context.

While the channel is playing, our analysis workers continuously produce records such as:

```text
Channel:        cooking-channel
Content time:   20:15:00–20:15:20
Context:        cooking, pasta, cookware
```

When the publisher’s SSAI service requests an ad, it supplies something like:

```text
Channel:          cooking-channel
Break start:      20:15:30 on the agreed content timeline
Break duration:   120 seconds
```

Our service looks up the relevant program context before `20:15:30`. For example, our agreed policy might be:

> “Use eligible program context from the 30 seconds before the break.”

That can return the cooking scene, which the service includes in the programmatic opportunity.

**What to say to Jan:**

> “I’d have our analysis and the publisher’s SSAI service use the same channel-content timeline. The SSAI request identifies the break, and we look up the relevant pre-break scene or context window. We’d agree with the publisher whether to use the last scene or a broader window.”

If the feed has a reliable HLS program-date-time mapping, that can be the common time reference. If not, the publisher needs another mapping—such as a channel/asset position—to match its break to our analysis.

**Important timing detail:** The pre-break context must already be available **when the SSAI service needs the decision**, which may be before the viewer reaches the break. If the latest scene hasn’t been analyzed yet, use an agreed earlier context or no-fill. Don’t pretend we have future information.

Also, the last item before a break could be a promo or ad rather than program content. The publisher and Kontext should agree which material is eligible as context.

## Who assembles the pod?

> “For this design, I’ll assume the publisher’s ad server owns the final pod. Go supplies timestamped scene context and brings back eligible programmatic candidates. The ad server combines those candidates with its other demand, and SSAI stitches the ordered pod. Does that match the role you want Kontext to play?”

| Component | What it decides or does |
|---|---|
| **Go service** | Matches the source time to eligible context, decides what it can share, routes requests to approved demand partners, enforces deadlines, and filters responses by format, duration, floor, and policy. Returns eligible candidates or no-bid. |
| **SSP and DSPs** | DSPs decide whether and how much to bid. The SSP applies its own auction rules and returns bids or auction results. |
| **Publisher ad server** | Chooses and orders the final pod across programmatic candidates, direct campaigns, and other demand, applying break-wide rules. |
| **Publisher SSAI** | Detects the break, requests the pod from the ad server, and prepares and stitches the selected media into the manifest. |

For a 60-second break after a cooking scene, Go might return a 30-second cookware bid at $30 CPM and a 15-second grocery bid at $24 CPM. If the publisher has committed the first 30 seconds to a direct cookware campaign and enforces competitor separation, the grocery bid may fit alongside another eligible 15-second ad. Returning both candidates gives the publisher that option. If Go is delegated an auction across its own demand, it can return a winner or shortlist under the agreed contract.

In the SceneBid demo, Go selects the overlay from simulated demand. The interview design assumes a publisher-owned video pod. Owning the player and SSAI does not establish who owns ad selection, so confirm that allocation with Jan.

## What if one ad is only 15 seconds?

**Short answer:** A 15-second ad can be eligible if the break’s rules allow it. Whether it helps fill the whole pod depends on the remaining duration and maximum number of ads.

Your example allows:

```text
Break duration:        120 seconds
Allowed ad durations:  15–30 seconds
Maximum ads:           4
```

Suppose the pod contains:

| Ad | Duration |
|---|---:|
| Ad 1 | 30 seconds |
| Ad 2 | 30 seconds |
| Ad 3 | 30 seconds |
| Ad 4 | 15 seconds |
| **Total** | **105 seconds** |

That leaves **15 seconds unfilled**. Because the maximum is four ads, you can’t simply add a fifth 15-second ad under those constraints.

To fill all 120 seconds with at most four ads, each would need to be 30 seconds in this example.

**What to say to Jan:**

> “A 15-second ad is eligible if the allowed durations include it. The pod assembler checks the total duration and maximum ad count. In our 120-second, four-ad example, three 30-second ads plus one 15-second ad leave 15 seconds unfilled.”

In an actual live break, the publisher may support only particular creative durations rather than every duration between 15 and 30 seconds. The request should communicate the supported constraints.

OpenRTB 2.6 supports dynamic pod information such as total pod duration and maximum ad count, but the specific rules still come from the publisher and partners.

## What if the pod is partially filled?

**Short answer:** The publisher’s SSAI service applies the publisher’s agreed underfill policy. Go should return eligible candidates or no-bid in time for the publisher to apply that fallback.

Continuing the example, suppose 105 seconds of ads are available for a 120-second break. The remaining 15 seconds might be filled with:

- A publisher-approved **slate**.
- A house ad or promo, if available and permitted.
- Underlying break content, if the publisher’s workflow supports it.
- Another eligible demand source, if there is enough time and the integration allows it.

The exact behavior depends on whether this live workflow is replacing existing break content, inserting into a timeline, or following another publisher-specific policy. AWS MediaTailor, for example, documents slate or underlying content as possible behavior when an ad break isn’t fully filled.

**What to say to Jan:**

> “I’d return available eligible candidates or no-bid before the publisher’s deadline. The publisher’s SSAI service handles the remaining time according to its underfill policy—such as slate, a promo, or underlying break content. I’d clarify whether partial pods are accepted and who owns fallback.”

For a live channel, preserving playback continuity and the scheduled break behavior is more important than waiting indefinitely to fill every second.

## What if a DSP or SSP times out?

**Short answer:** Stop waiting before the publisher’s deadline, use any valid responses available under the agreed auction policy, and return a result or no-fill.

Imagine the publisher gives Kontext **300 ms total** for the decision. That is an illustrative assumption; the actual deadline must be agreed.

Our service needs to reserve time for:

```text
Context lookup
→ request to demand
→ response validation and selection
→ return response to publisher
```

So we cannot give an SSP the entire 300 ms and still expect to return on time. We set a shorter downstream timeout.

### If one DSP times out

In the assumed flow, the SSP is calling multiple DSPs. It can proceed under its auction rules with eligible bids received before its deadline. A late bid doesn’t hold up the publisher’s break.

### If the SSP times out

If Kontext has another configured demand source and there is still enough time, it may use that source according to the agreed policy. Otherwise, it returns **no-fill** to the publisher.

**What to say to Jan:**

> “I’d propagate a deadline through the request path and reserve time to validate and return the response. A late DSP or SSP response doesn’t delay playback. If no eligible demand returns in time, we return no-fill and let the publisher apply its fallback.”

Monitor:

- Decision latency, especially tail latency.
- SSP/DSP timeout rates.
- No-bid and no-fill rates.
- Partial-fill rate.
- Failures by publisher, channel, and demand partner.

## How do you prevent two competitors in the same pod?

**Short answer:** The component assembling or validating the pod needs advertiser and category information for the ads and applies the publisher’s separation rules before finalizing the pod.

For example:

```text
Ad 1: Meal-kit company A
Ad 2: Meal-kit company B
```

If the publisher’s rule says **no competing meal-kit advertisers in the same pod**, those two ads cannot both be selected.

A pod assembler might evaluate:

| Candidate | Advertiser | Category | Rule result |
|---|---|---|---|
| Ad A | Meal-kit company A | Meal kits | Eligible. |
| Ad B | Meal-kit company B | Meal kits | Reject if Ad A is selected and the rule prohibits competitors. |
| Ad C | Cookware company C | Cookware | Potentially eligible. |

The system may need to handle several different rules:

- **Creative deduplication:** Don’t show the identical creative twice.
- **Advertiser separation:** Don’t show the same advertiser twice.
- **Competitor/category separation:** Don’t show competing advertisers or product categories together.

These are related but different checks.

**What to say to Jan:**

> “Whoever assembles or validates the full pod needs advertiser and category metadata for the selected ads. I’d apply the publisher’s separation rules across the pod before finalizing it. If metadata is missing, I’d follow the agreed policy—reject, use another identifier, or accept the risk.”

### Important ownership detail

If the **SSP assembles the entire pod**, it may enforce separation across the ads it selects.

If the publisher combines ads from **multiple SSPs or sources**, no single SSP necessarily sees the full pod. The publisher’s ad server or SSAI workflow may need to enforce the rule across the final combination.

For an interview, this is an opportunity to connect to your interests in **creative deduplication and pod construction**. You can say that identity is harder than URL equality: the same creative may have different URLs or transcodes, so stronger identifiers or fingerprinting may be useful if the system owns that problem.

## How do you know whether the viewer watched the later ads?

Your instinct about **tracking pixels** is close. The more general term is **tracking beacons**.

A beacon is often an HTTP request to a tracking URL. On the web, some tracking is described as a “pixel,” but for video ads the important concept is the **event and its tracking URL**, not whether an image is visibly displayed.

A VAST response can provide tracking URLs for events such as:

```text
Impression
Start
First quartile
Midpoint
Third quartile
Complete
Error
```

For your 120-second pod, suppose:

| Ad | Duration | Viewer behavior |
|---|---:|---|
| Ad 1 | 30 s | Plays to completion. |
| Ad 2 | 30 s | Viewer leaves halfway through. |
| Ad 3 | 30 s | Never starts. |
| Ad 4 | 30 s | Never starts. |

The expected measurement story would be approximately:

```text
Ad 1: impression / start / quartiles / complete
Ad 2: impression / start / midpoint, if those events were reached and reported
Ad 3: no playback event
Ad 4: no playback event
```

The exact definition of an impression and which party fires each event depend on the integration and measurement contract.

### Who fires the beacons?

There are two common approaches:

**Client-side tracking**

The publisher’s player or SDK receives ad timing and tracking information. As playback reaches an event, it fires the corresponding beacon.

This has direct access to player playback state, subject to the quality and capabilities of the integration.

**Server-side tracking**

The SSAI service or another server-side component fires beacons based on its available signals. For example, AWS MediaTailor documents server-side tracking based on ad-segment requests.

The distinction matters: a **segment request is evidence of delivery**, but a player may fetch media ahead of display. It does not, by itself, prove a human actually watched the ad. Client playback events and viewability measurement can provide different signals, depending on platform support.

### Do the beacons come directly to Kontext?

Not necessarily. VAST can contain tracking URLs for multiple parties, and the player or SSAI workflow may send events to several endpoints.

If Kontext needs to know the outcome, the integration must ensure that Kontext has a tracking endpoint or receives the relevant event information through another agreed path. Don’t assume every DSP’s beacon is automatically reported back to Kontext.

**What to say to Jan:**

> “The VAST response provides impression and playback tracking URLs. The publisher’s player or SSAI integration fires the agreed beacons as ads progress. We correlate those events with the decision and break. A winning bid or stitched manifest is not proof that an ad played, and server-side segment requests are not necessarily proof of actual viewing.”

That is stronger and more precise than saying simply, “We use pixel tracking.”

## What are weaknesses of server-side pixel tracking and how do we prevent fraud and other problems?

> “In our design, the player tells SSAI when it reaches an ad milestone. SSAI sends the tracking request. I’d check that the event belongs to the session, count it once, and investigate suspicious playback before billing.”

A **beacon** or **pixel** here is an HTTP request that reports an event such as ad start or completion.

| What can go wrong? | Example and response |
|---|---|
| **Buffering can look like viewing.** | A player downloads a whole 30-second ad but the viewer leaves at 8 seconds. A download-based tracker could report completion. Our player reports from its playback clock, so it should report only milestones reached. Even a player event cannot tell us whether someone paid attention. |
| **One event can arrive twice.** | If the player retries the midpoint report three times, count it once using session, ad occurrence, and event type. If the same ad runs later, it gets a new occurrence ID. Assign one source to each billable milestone. |
| **Someone can send a fake event.** | Reject an expired or altered tracking token and check that the ad occurrence was in that viewer’s session. If we use signed beacon URLs, the receiver checks the signature before counting. In a download-based design, also verify that the signed segment URL belongs to the session. |
| **A real event can fail to reach a partner.** | If SSAI records a completion but the partner times out, record the two facts separately. Check the receiver’s retry and duplicate rules before resending. Compare both sides before settling disputed counts. |

Valid credentials can still be used to report fake playback. For example, hundreds of completions with no matching sessions deserve a closer look. Check the playback and delivery records before deciding whether the traffic is invalid. [Tracking modes and duplicate events](https://www.ltvadx.com/blog/ssai-ad-tracking-server-side-vs-client-side-beacons) · [Retries and late events](#how-do-i-make-measurement-reliable-under-retries-and-late-events)

### How do we detect SSAI spoofing?

> “If a server claims it ran ads in a TV app, I check three things. Can it sell that app’s ads? Do I know who sent the request? Does the playback evidence match?”

1. **Check who can sell the ad space.** Look up the app’s developer domain through the app store. Its `app-ads.txt` lists authorized seller accounts. The bid request’s `schain` field lists the sellers and resellers involved. Each ad platform’s `sellers.json` says who is behind its account IDs. For example, if a request uses account 999 but the app authorizes only account 123 on that exchange, look for an authorized resale path before accepting the request. [IAB Tech Lab CTV guide](https://iabtechlab.com/standards/advanced-tv/ctv-programmatic-guide/)
2. **Check the sender.** Verify the publisher’s or partner’s credentials or request signature. Accept forwarded app and device details only from approved partners. A data-center IP can be normal for SSAI. An unfamiliar sender claiming a known app is a reason to investigate.
3. **Check the playback claim.** Suppose a partner reports 500 completions but the publisher can match only 200 to ad instances and playback sessions. Compare the source records, allow for delayed reports, and hold the disputed counts for review. An authorized seller account confirms who may sell the ad space. It takes playback evidence to support an individual impression. [LtvAdx on SSAI spoofing](https://www.ltvadx.com/blog/ctv-ad-fraud-ssai-ivt-detection)

## How do I make measurement reliable under retries and late events?

If Jan asks about Kafka/Flink or measurement correctness, this is an excellent place to go deeper.

### Duplicate events

A player may retry a beacon, a network request may be repeated, or a consumer may replay events after a failure.

Give each event a stable identity when possible and deduplicate according to the **specific event’s semantics**. For example, one might use a publisher-issued event ID or a carefully defined combination of decision, event type, and occurrence.

Don’t blindly deduplicate all events by `decision_id + event_type`: some event types can legitimately occur more than once, and the right rule depends on the contract.

> “Kafka can redeliver events, so my consumer and sink need idempotent behavior. Exactly-once processing within a streaming framework doesn’t automatically eliminate duplicates already produced by a client or guarantee correctness in every external system.”

### Late events

An impression can arrive late because of buffering, network interruptions, or delayed processing.

- Use **event time** when the event timestamp is trustworthy.
- Keep **ingestion time** too.
- Use windows and an allowed lateness policy for near-real-time reporting.
- Define how very late events are corrected or reconciled.

Also distinguish this from our **video context time**: the time identifying the scene and the time an ad event occurred are related but serve different purposes.

### Reporting vs. billing

> “A dashboard can show near-real-time, provisional counts. If we are responsible for billing or settlement, I’d define the authoritative event source and reconcile provisional results before finalizing amounts.”

Batch reconciliation is a useful option, not proof that every billing system must ignore all streaming-derived results. The necessary controls depend on the commercial contract and accuracy requirements.

---

## What should I monitor in production?

You can show strong senior-level judgment by discussing what operators need to see.

### You

“I’d make every decision explainable through a correlation ID, while keeping sensitive data out of logs.”

For each request, we might record:

- Publisher, channel, and opportunity ID.
- Context record ID and model version.
- Context freshness.
- Candidate count at each filtering stage.
- Winning campaign and creative.
- High-level selection reason.
- Dependency latency.
- Response status.
- Reservation ID.
- Linked playback events, if received.

### Key metrics

**Context pipeline**

- Feed availability.
- Analysis lag.
- Context freshness.
- Model error rate.
- Missing or invalid timeline mappings.

**Decision service**

- Requests per second.
- p50/p95/p99 latency.
- Timeout and error rate.
- Fill rate.
- No-context fallback rate.
- Candidate counts.
- Budget reservation failures.

**Delivery and measurement**

- Decision-to-start rate.
- Start-to-completion rate.
- Creative fetch failures.
- Event lag and duplication.
- Budget reconciliation discrepancies.

**Business quality**

- Revenue and fill by publisher.
- Campaign pacing.
- Contextual match rate.
- Brand-safety incidents.
- Performance compared with a baseline.

### Jan

“What would you do if fill rate suddenly drops?”

### You

“I’d narrow it down by publisher, channel, region, creative format, and time.

“Then I’d check where candidates disappear: did context become unavailable, did an index update accidentally exclude campaigns, did budget reservations fail, or did publisher rules change?

“An explainable decision funnel is much more useful than a single fill-rate number.”

### Jan

“What if a brand complains that its ad ran next to inappropriate content?”

### You

“I’d retrieve the decision ID, context record, model version, campaign exclusions, timeline mapping, and playback evidence. Then I’d determine whether the problem was:

- Incorrect scene analysis.
- Wrong timeline alignment.
- Missing or stale metadata.
- An exclusion-rule bug.
- An advertiser configuration issue.
- A delivery mismatch downstream.

“I’d also have a way to pause the affected campaign or publisher integration quickly while we investigate.”

---

## How do I handle Super Bowl traffic and failures?

> “I’d size for the rush at a single commercial break, find each service’s limit before kickoff, and make sure the publisher can keep playing when an ad call fails.”

### How big is the rush?

Suppose **15 million viewers** each need a decision for one break. Spread over **30 seconds**, that’s **500,000 requests per second**. Squeezed into **6 seconds**, it’s **2.5 million per second**, plus normal traffic and retries. These are planning examples. Ask the publisher how many separate calls it actually makes and how much warning it gets before a break.

Load-test that arrival pattern with the publisher and the ad partners. When the cue arrives early enough, start some requests ahead of the break. Prepare backup ads and slate before kickoff. For the same shared football scene, hundreds of calls on one API instance can use one Redis read. Each viewer’s ad rules still apply.

### What breaks and what do I do?

| What I see | What I’d do |
|---|---|
| **SSAI gets HTTP 429** | A service is saying “too many requests.” Find the endpoint returning it. If our decision API is rejecting calls, check per-publisher limits and tested capacity. If a demand partner is rejecting calls, reduce traffic to that partner and use other eligible demand only if there’s time. Adding our servers won’t raise a partner’s quota. |
| **The next 429 comes during the break** | Avoid an immediate retry from every session. Honor `Retry-After` if present and retry only if there’s time left, with randomized delays and the same request ID. Otherwise return or treat the result as no-fill. SSAI uses the prepared fallback. |
| **Our API slows down or Redis fails** | Stop waiting once the deadline is close. Use still-valid cached scene context if available. If the required state is missing, return no-fill or the agreed generic result. Give other publishers their own request limits so the game cannot consume every worker. |
| **Ads win but the media is unavailable** | Publisher SSAI fills with ready house ads, slate, or original break content under its policy. Keep that fallback available before the first ad call. |
| **An entire AWS region is unavailable** | A *region* is a geographic group of data centers, such as US East. If our decision service in US East is unreachable, route to a prepared second region with current rules and usable context. Carry the original request ID. If required budget or viewer-cap state is unavailable, use only eligible fallback options or no-fill. The publisher owns playback continuity if both decision endpoints are down. |

In the interview, I’d ask where the **429** happened first. The fix for a quota on the SSAI service itself differs from the fix for a quota on something it calls. If the SSAI endpoint itself is rejecting playlist requests, the publisher needs capacity or a playable fallback at that layer too. An ad decision fallback alone cannot return a playlist to a player.

## How do I isolate publishers and protect viewer data?

> “If publisher A signs in, its requests can read or change only publisher A’s data. I send each ad partner only the fields the publisher has agreed to share.”

- **Keep accounts separate.** Suppose publisher A and B both use channel ID `cook1`. Store context under the publisher’s account as well as the channel ID. If A sends B’s account ID in a request, use the account from A’s credentials and reject attempts to access B’s data.
- **Share the minimum.** A cookware bid can include a cooking category and a 15-second slot. If the publisher permits a viewer identifier for frequency caps, use a publisher-scoped ID and share it only where allowed. Otherwise use scene context alone or return no-fill under the agreement.
- **Keep sensitive data out of routine logs.** Log the decision ID and a reason such as “ad too long.” Restrict access to stored media and transcripts and delete them after the agreed retention period.

## How do I prove contextual targeting improves results safely?

> “First I check that the system understands the scene and its timing. Then I try it on a small group of viewers and compare it with what the publisher already does.”

1. **Test with known answers.** Get people to label scenes. A reviewer marks cookware from 20:15:00 to 20:15:06, then marks a scene change. If the system keeps recommending cookware after the cut or misses unsafe content, inspect the frames, transcript, and timestamps.
2. **Try the model without showing its ads.** Run the old and new logic on the same requests and compare what each would select. Check how often the new context is ready before the deadline and whether safety exclusions still work.
3. **Give a small group the new experience.** For example, pick 5% of eligible sessions for contextual targeting and compare them with a comparable group using the existing rules. Keep ad slots and access to demand comparable. Measure revenue per opportunity, how often an ad fills, and viewer or safety problems.
4. **Agree when to roll back.** If the deadline miss rate crosses an agreed 1% limit or a serious safety problem shows up, restore the old behavior and inspect the affected decisions. These numbers are interview examples.

## How do I handle failures and retries across the live and VOD pipelines?

> “For live, I retry while the context can still help a viewer, then mark a gap and move forward. For VOD, I resume from durable checkpoints and publish only a complete version. Both paths use stable IDs so a retry can safely repeat an operation.”

The following policies are illustrative. [README architectures](../README.md#scaling-scenebid-vod-and-live-linear-tv)

| Live step | Failure, overload, and recovery |
|---|---|
| HLS poll and fetch | Give one ingest worker temporary ownership of a feed. If worker A stops renewing ownership, worker B takes over with a newer token. When A returns and tries to mark segment 104 complete, reject its old token so it cannot overwrite B’s progress. Jitter polls, bound fetch concurrency per origin, and retry transient errors within the useful window. A segment key can be `publisher/channel/feed_epoch/variant/discontinuity_sequence/media_sequence`. Ignore signed query strings as identity. Persist a recent completion ledger and detect sequence gaps after reassignment. |
| Decode and map | Retry a transient download or decoder crash once if time permits. Reject corrupt bytes and invalid time mappings, record the affected interval as unavailable, and re-anchor after a discontinuity. Continue with newer segments when older ones have expired. |
| Speech and vision | Use separate bounded pools with deadline-aware microbatching and per-feed quotas. Speech can use validated captions when available. Emit partial evidence with missing modalities marked, and apply stricter fallback when safety evidence is missing. An observation ID includes source unit, modality, and analysis version. Publish before marking the unit complete, so a crash can cause a replay with the same ID. |
| Kafka and Flink | Batch producer sends within the latency budget. If Kafka stops accepting writes, save observations to a bounded local buffer or durable temporary storage. Retry after recovery if they are still useful. For example, drop a five-minute-old overlay observation if every supported viewer has already passed that scene. Retry while useful and alert on lag. Flink restores checkpointed state and offsets, deduplicates observation IDs, and can publish revisions if late evidence is still useful. |
| Context storage | Redis failover can lose recent cache writes. Rebuild from the context topic and use bounded in-process caching for still-valid entries. Skip stale, absent, or safety-incomplete context under publisher policy. |
| Go decisioning and demand | Load-balance healthy instances, limit per-publisher and per-partner concurrency, propagate deadlines, and reuse a decision keyed by publisher, session and opportunity on safe retry. Under overload shed expired work first. If eligible demand or required state is unavailable, return no-fill or the agreed fallback by the deadline. |
| Publisher playback and measurement | Publisher SSAI uses slate, house ads, or underlying break content according to policy. The player skips an unavailable overlay. A separate ingestion path validates stable event IDs and retries durable delivery without delaying playback. |

**What if a channel stops sending usable video?**

- **The playlist stops moving.** If segment 104 remains the newest entry and repeated downloads return 404, mark a gap and slow down retries for that feed. When it recovers, resume with the newest segment that can still help a viewer.
- **The playlist moves but the video is black and silent.** Check several segments for missing tracks, decode errors, or sustained black frames and silence. A single quiet shot can be valid. If the feed goes dark, mark that interval as unavailable and use the agreed ad fallback.
- **One signal is missing.** If speech works and video is unavailable, keep the transcript and mark vision missing. If a campaign requires visual safety evidence, skip that campaign for the gap.

| VOD step | Failure, overload, and recovery |
|---|---|
| Publisher upload or MRSS → S3 | Keep immutable source versions. Retry transient transfers with backoff, validate the uploaded size/checksum, and reconcile the source catalog with scheduled jobs to recover missed notifications. |
| EventBridge/SQS → Step Functions | Absorb upload bursts in SQS, bound workflows by worker capacity, and dedupe on publisher, asset version, and analysis version. Acknowledge delivery after a durable workflow handoff. Move repeatedly failing messages to a dead-letter queue and alert. |
| CPU probe, shots and extraction | Write chunk artifacts to S3, then commit a checkpoint manifest after validating outputs. A retry reuses committed chunks. Flag unsupported or corrupt media for review rather than repeatedly retrying it. |
| AWS Batch speech and vision | Track chunk heartbeats, job exits and wall-time limits. Retry failed chunks with bounded backoff after a worker loss. Split an out-of-memory chunk or route it to an appropriate worker. Queue GPU work independently from CPU work. |
| Merge, validate, publish → PostgreSQL | Verify expected chunks, source version and time coverage, then atomically promote a complete analysis version. Use uniqueness constraints and conditional upserts. During database failover, retry the same publish operation and keep serving the previous published version where valid. |
| PostgreSQL → Redis and serving | If 100 requests miss Redis for the same published asset version, share one PostgreSQL read. Limit total fallback reads. When that limit is reached, use a still-valid cached result or return no-fill so a cache outage does not overwhelm the database. Use the same decision and measurement safeguards as live. Publisher playback continues under its own fallback. |

**Checkpoint example.** For `p1/pasta42/v3/model7`, 17 of 20 chunks are committed. Chunk 18 stops heartbeating, so the workflow times it out and retries the three uncommitted chunks as needed. Each attempt writes to a temporary location and only a fenced or conditional commit can install its result. If a worker died after committing but before acknowledgment, the retry finds the completed checkpoint. Preserve the previous published version until all 20 chunks validate. If allowed retries run out, alert an operator. After they fix an expired source credential, they can restart the same job and keep the 17 completed chunks.

**Authorization.** Use scoped publisher credentials for HLS and service roles for internal S3 access. An expiring signed upload or read URL is useful when delegating access to a particular object. Refresh expired access through the authorized integration. Keep tokens out of logs and deduplication keys. Publisher playback URL signing is a separate ownership decision.

## What keys and partition counts would I use for Kafka, Flink, Redis, and PostgreSQL?

> “I partition context by feed and high-volume playback events by decision or session. A popular channel still produces one analysis feed. Its hotspots are typically shared context reads, auctions, or reporting aggregates.”

These partition counts are starting points for a load test. Measure records and bytes per second on the busiest partition, and repeat the test with fewer workers to see how quickly the survivors catch up.

| Stream | Kafka key and trial partitions | Flink key and output |
|---|---|---|
| `live.observations` | `p1:cook1:e9`, 64 partitions. Vision and speech records carry interval, modality, stable observation ID, and model version. | `keyBy(publisher, channel, epoch)` aligns evidence and emits a revision for a source interval. |
| `live.context` | `p1:cook1:e9`, 64 partitions. Value includes interval, confidence, safety, revision, and evidence IDs. | A consumer writes revision 2 to Redis and ignores revision 1 if Kafka delivers it again. Replay archived records to rebuild the cache. |
| `ad.playback.events` | `publisher:decision_id`, 256 trial partitions on a separate capacity budget. Value carries event ID, ad instance, event type and playback time. | Dedup by event ID under the event contract, then aggregate by campaign, event-time minute and `hash(decision_id) % 32`. Merge the partial counts by campaign and minute. Publish replacement totals or versioned partials, with idempotent sink writes. |

At an illustrative **500K playback events/s**, 256 partitions average about **2K events/s per partition** before skew. Measure at real record sizes and replication settings. The 500K decision request target does not directly determine playback event rates. A pod may yield multiple milestones per ad, while some decisions yield none. If a raw stream grows, increase parallelism and plan a controlled repartition or topic migration when key ordering matters. Kafka ordering is per partition. Changing partition counts can move a key. [Hello Interview Kafka lesson](https://www.hellointerview.com/learn/courses/system-design/lesson/scaling-writes/kafka) · [Apache Kafka design](https://kafka.apache.org/43/design/design/)

**Flink timing.** The [live context timing example](#what-aggregation-window-and-flush-interval-should-flink-use-for-live-context) gives the six-second source interval and publication policy. Reporting has its own illustrative schedule: group playback events by minute and publish changed counts every five seconds, with corrections for late events.

### What does recent channel context look like in Redis?

> “I keep a short timeline of what was on each channel. Redis holds the start and end times and a few tags for each window. The same timeline can serve every viewer of that feed.”

- `p1:cook1:e9` **identifies the feed.** `p1` is publisher 1, `cook1` is its cooking channel, and `e9` is feed epoch 9. An **epoch** identifies one generation of the source timeline. If the feed restarts and its timestamps reset, use a new epoch so a request for the new timeline cannot accidentally read an old scene.
- `w104` **identifies one context window.** In this example it covers segment 104. It stays the same when late speech results update the window. Its version changes from 1 to 2.
- **The two Redis keys work together.** `ctx:{p1:cook1:e9}:starts` is a sorted set, a list ordered here by start time in UTC epoch milliseconds. `ctx:{p1:cook1:e9}:windows` is a hash, a lookup table from window ID to its record. The braces keep both keys on the same Redis Cluster slot so they can be updated together. [Redis Cluster hash tags](https://redis.io/docs/latest/management/scaling/)

Example sorted set, with times shown in UTC for readability:

| Start time | Window ID |
|---|---|
| 20:15:00 | `w104` |
| 20:15:06 | `w105` |
| 20:15:12 | `w106` |

Example fields in `ctx:{p1:cook1:e9}:windows`:

```text
w104 → {"from":"20:15:00Z","to":"20:15:06Z","rev":2,"tags":["pasta","cookware"],"safety":"eligible"}
w105 → {"from":"20:15:06Z","to":"20:15:12Z","rev":1,"tags":["tomato","cookware"],"safety":"eligible"}
w106 → {"from":"20:15:12Z","to":"20:15:18Z","rev":1,"tags":[],"safety":"unknown","kind":"promo"}
```

For an **overlay** request at `20:15:04Z`, find the latest start at or before that time. Redis finds `w104`. Its end is `20:15:06Z`, so the service can use its tags. At exactly `20:15:06Z`, the next window takes over. If no window contains the requested time, that position has no cached context. These examples assume windows do not overlap.

### How does one ad break use the Redis cache?

> “SSAI gives me the break’s position on the source timeline. I look backward from that position for recent, eligible program context, then use what I found to ask for ads.”

1. **Get the break position.** Publisher SSAI asks for two 15-second ads for break `b77` on `p1:cook1:e9`. Suppose it starts at `20:15:18Z` in source time. A delayed viewer can reach it later. The lookup still uses `20:15:18Z`.
2. **Look back for recent program context.** Suppose the agreed rule is to use the latest eligible program window overlapping the **12 seconds before the break**, from `20:15:06Z` up to but excluding `20:15:18Z`. Read the window IDs from the sorted set by start time, newest first, then fetch their records. For a range that starts mid-window, also check the window starting just before the lower bound for overlap. [Redis sorted-set range queries](https://redis.io/docs/latest/commands/zrange/)
3. **Pick the eligible window.** `w106` is newer but it’s a promo with unknown safety. Skip it under this example policy. `w105` is eligible and supplies `tomato` and `cookware`. `w104` ended at the lookback boundary and is outside the range.
4. **Request and return ads.** Go uses the context tags, duration constraints, and publisher rules to ask demand for eligible video ads. Several viewers can reuse the same cached window. Their decisions may differ based on campaign and viewer rules. Go returns eligible candidates or no-bid to the publisher’s ad server. The ad server builds the final pod and SSAI handles stitching. If `w105` has yet to arrive by the deadline, use the agreed generic fallback or no-fill.

The **12-second lookback** says how far before the break we’re willing to look. The **Redis retention period** says how far back in the feed the cache can answer at all. A viewer who is 10 minutes behind can still use a 12-second lookback around their delayed break if those windows are still cached.

### How much live video history should Redis keep?

> “I’d start with 30 minutes of context, assuming we support viewers up to 20 minutes behind the source. Redis holds small descriptions of the video. The publisher serves the video itself.”

An illustrative budget is **20 minutes of supported playback delay + 1 minute for pre-break lookback + 9 minutes of margin** for timing variation and operational recovery. Increase it if the product supports more DVR or time-shifted playback. For example, a two-hour DVR product could keep the most recent half hour in Redis and use a separate historical store for older positions if that lookup fits the deadline.

Six-second windows give **300 records per channel in 30 minutes**. Across 10,000 channels that’s **3 million records**. At 1 KB of data each, that’s roughly **3 GB of record data** before Redis overhead, the sorted-set index, replicas, and spare capacity. Measure real key sizes before choosing the fleet.

Prune the index entry and its matching record together when the window ends before the retention cutoff. A busy feed needs periodic cleanup even if its keys never expire. Expire abandoned feed keys as well. Update the index and value together and reject an older version if a retry arrives out of order. Keep the matching context fresh enough for the requested source position and policy. An entry still being cached does not automatically make it eligible.

### What shard keys should I use and why?

> “A shard is one slice of the data or work. I use a key that keeps records together when they need to be read or combined together. I split high-volume work where the pieces can be processed independently.”

**Choose grouping keys from day one. Add physical shards when you need them.** Use `publisher:channel:epoch` in a single database or worker so a cooking feed’s results stay separate from other feeds. In Kafka, choose the partition key when you first create the producer. In Flink, choose the grouping key when you first write the join. Those choices are useful even on a tiny deployment.

- **At 10 channels**, one worker can keep ten separate groups in memory. Store the feed key in PostgreSQL and index it. You can do this with one primary database.
- **At 100 channels**, split feeds among ingest tasks if one task misses the freshness deadline. For example, assign half the feeds to each of two workers using the feed key. Keep one database while its reads and writes meet the target.
- **At 10K channels**, test distributed analysis and serving, then split the component that fails the test. Add Kafka partitions if a busy group of partitions cannot catch up and the keys can be spread across more consumers. Add Redis shards when a single primary cannot meet the memory or latency budget after caching repeated reads. Shard PostgreSQL only if its write or storage limits are still a problem after indexing, caching, and batching.

For example, suppose the Redis load test passes at 25K lookups/s spread across channels, but fails when one sports feed gets most of those reads. Cache that shared scene near Go first. Splitting unrelated feeds across more Redis shards still leaves that sports feed’s key together.

| System | Shard or grouping key | Why and example |
|---|---|---|
| **Kafka live analysis** | `publisher:channel:epoch`, for example `p1:cook1:e9` | Speech and vision for the same feed go to the same partition. Some partitions hold many feeds. Avoid publisher alone, which could send all of a large publisher’s channels to one partition. |
| **Flink live context** | Group by the same feed key, then by source-time interval within that feed | One worker can combine speech and frames for `w105`. If decoding a feed is the expensive part, run its segments in parallel upstream, then group the results back together in Flink. |
| **Redis Cluster** | Hash tag `{publisher:channel:epoch}` | A feed’s start index and records land together, so one shard can answer a break lookup. A different feed can land on a different shard. Sharding across feeds spreads their load. |
| **Kafka playback events** | `publisher:decision_id` | One viewer’s events for a decision stay together, while requests from a million sports viewers can spread across partitions. Using channel alone would put all of those viewers on one partition. |
| **Flink reporting** | `publisher:campaign:minute:bucket`, with `bucket = hash(decision_id) % 32` for a busy campaign | For example, split a campaign’s 320,000 starts into 32 partial counts, then add those counts for its minute total. Count each distinct event once before summing. |
| **PostgreSQL VOD metadata**, if one primary becomes a bottleneck | Hash `publisher:asset_id` | All versions and scenes of `p1:pasta42` go to one database. Most lookups can go straight there. Start with an indexed primary and cache first. Split the database when measurements show the primary is still overloaded. |

**What if one channel is hot?** If 1,000 decisions on one API instance all need the same sports window, group those requests around one Redis read and share the result briefly. A replica can help with reads if its lag is acceptable. Adding more Redis shards alone leaves `{p1:sports:e1}` on one shard. If that feed’s stored history itself becomes too large or expensive to read, consider including the source hour in the Redis hash tag, for example `{p1:sports:e1:2026-11-30T20}`. The decision service then checks both hour buckets when a break straddles 21:00. Start with the simpler feed key until you need that tradeoff. [Redis Cluster placement](https://redis.io/docs/latest/operate/oss_and_stack/reference/cluster-spec/) · [Sharding lesson](https://www.hellointerview.com/learn/courses/system-design/lesson/thinking-in-scale/sharding)

## How do I recover with seven days of Kafka retention?

> “Kafka keeps the last seven days of records in this design. After a short outage, restart where we left off. If Kafka has already deleted the records we need, recover them from an archive, if we saved them.”

| Failure | What happens next |
|---|---|
| **One Kafka server goes down** | Keep three copies of each partition across zones in the example setup. Require at least two in-sync copies for producer writes. If Kafka cannot accept a billable playback event, save it to another durable store before acknowledging it. Publish it later with the same event ID. [Kafka replication](https://kafka.apache.org/43/design/design/) |
| **Flink is down for two hours** | Restore its checkpoint, a saved copy of its working state and Kafka read positions. Read the missed records. If Flink writes the same scene version twice during recovery, Redis keeps one copy. For example, save checkpoints in object storage every 30 seconds. [Flink checkpointing](https://nightlies.apache.org/flink/flink-docs-stable/docs/dev/datastream/fault-tolerance/checkpointing/) |
| **A consumer falls eight days behind** | Some input may have expired. Rebuild the missing range from archived events in S3, then continue from a known Kafka position. Track which partitions and positions made it into the archive so you can spot gaps. |
| **Nobody saved the original event** | A Kafka-to-S3 archive can only copy what reached Kafka. For important measurement events, protect them before the first publish. For expired live context with no media copy, record the gap and move on. |

Alert on the **age of the oldest unread record** and the time needed to catch up. If a consumer is six days behind and needs two more days to catch up, act before deletion starts.

## Do live TV and VOD need a load balancer or API gateway?

> “I’d put a load balancer in front of the Go decision service for both. I’d add a gateway if we need one shared place for partner API rules.”

- **Load balancer.** It chooses a healthy copy of the Go service for each call. Suppose there are three instances and one stops answering. Calls go to the other two. A live break request and a VOD overlay request can use the same decision service.
- **API gateway.** It can apply rules before a call reaches Go, such as checking a publisher’s credentials, routing API versions, or enforcing a per-publisher limit. For example, partner A might need an agreed limit of 5,000 requests per second. Check the gateway’s own limits and delay under load. The Go service can enforce those rules directly if that’s simpler.
- **Keep bulk traffic on its own path.** A movie upload goes to S3, the live worker reads the publisher’s HLS feed, and playback events use a separate ingestion path. Those workloads don’t need to compete with ad calls for the same workers.

## Are these kappa designs and when should I add reconciliation or OLAP?

> “I’d replay saved records when something goes wrong, check billing counts against raw events, and rerun the AI only when the AI output needs fixing.”

- **Live context is kappa-style.** That means one stream-processing path handles new records and can process old records again. If speech and vision had correct timestamps but Flink joined them incorrectly, replay the saved observations through the corrected logic. Compare the output before replacing the affected scene intervals.
- **VOD analysis is batch processing.** It analyzes a finite asset, then publishes the result. If the vision model missed a pan in one episode, rerun the affected chunks from the saved media. Use human-labeled frames and time-aligned captions to check new model versions on a sample.
- **Reconciliation means checking and correcting published totals.** Suppose the dashboard shows 9,980 starts for a campaign at 20:15. A daily job reads archived playback events and finds 10,000 distinct valid starts. Replace that minute’s count with 10,000 and save why it changed. Reapplying the correction leaves the same total. This is the extra batch check in the Hello Interview example. It can run without repeating AI analysis. [Ad Click Aggregator review](https://www.hellointerview.com/learn/courses/system-design/lesson/scaling-writes/review-ad-click-aggregator)
- **OLAP is a database for reporting queries.** For example, a user wants completion rates by channel, creative, and hour across a month. Start with stored summary files and scheduled queries. If advertisers need fast interactive reports at scale, load the summaries into a database such as Redshift. Keep reporting queries off the ad decision service.

## How do I cut live and VOD inference cost with a temporal montage?

> “A temporal montage is a contact sheet in time order. I’d try sending one small image to the vision model, then measure whether it saves money and still catches details that matter.”

- **Live example.** Use FFmpeg to grab frames at 1, 3, and 5 seconds of a segment. Put them in one row. Ask the model which tile shows the pan and map its answer back to the saved timestamp. All three frames come from the same segment, so there’s no need to wait for another one.
- **VOD example.** Make a grid of representative frames for a scene. Save the result with the asset version, model version, and sampling settings. When the exact same episode airs again, map the channel position to the episode and reuse the analysis. Analyze new edits or live inserts separately.
- **Check what you might lose.** A small logo may be legible in a full frame and unreadable in a thumbnail. For uncertain or safety-sensitive scenes, send the relevant crop or full frame. Compare the two approaches on cost per hour, time to get a result, and how often they miss logos, short shots, or unsafe content. One combined image can be cheaper, depending on how the model processes its size. [Temporal montage engineering example](https://code.tubitv.com/adrise-brand-intelligence-how-we-use-ai-to-recognize-brands-in-ad-video-bc036aeeabf1)

## How do I close the interview in sixty seconds?

> “For a 120-second live break, the publisher’s ad server sends us the channel, break position, duration, constraints, and deadline. We map the break to the same timeline as our analysis and retrieve the agreed pre-break context.
>
> Our service sends the contextual opportunity to an SSP and returns eligible candidates to the publisher’s ad server. The ad server combines them with other demand and assembles the final pod under the break’s duration, maximum ad count, and competitive-separation rules.
>
> If demand times out, we return any eligible candidates or no-bid by the deadline. The publisher’s ad server can use other demand, and SSAI stitches the resulting pod and applies the publisher’s fallback if needed.
>
> Finally, we track playback separately from the decision. The player or SSAI integration fires VAST tracking beacons for the applicable events, so an ad that was selected but never played doesn’t count as a played impression.”
