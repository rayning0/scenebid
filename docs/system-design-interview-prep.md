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
    - [How does the cooking scene flow through both integrations?](#how-does-the-cooking-scene-flow-through-both-integrations)
    - [What goes into and comes out of each live TV step?](#what-goes-into-and-comes-out-of-each-live-tv-step)
    - [What goes into and comes out of each VOD step?](#what-goes-into-and-comes-out-of-each-vod-step)
  - **Live timeline and program identity**
    - [What are program date-time and PTS, and how do they relate to wall-clock time?](#what-are-program-date-time-and-pts-and-how-do-they-relate-to-wall-clock-time)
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
    - [How do I scale live channel analysis?](#how-do-i-scale-live-channel-analysis)
      - [What runs the live inference worker pool?](#what-runs-the-live-inference-worker-pool)
    - [Should Flink run the models?](#should-flink-run-the-models)
- **SSAI and programmatic video ads**
  - **Cue detection, media preparation, and stitching**
    - [How does SSAI work inside a publisher?](#how-does-ssai-work-inside-a-publisher)
    - [How do VOD insertion and live break replacement differ?](#how-do-vod-insertion-and-live-break-replacement-differ)
    - [What if the selected creative cannot be stitched?](#what-if-the-selected-creative-cannot-be-stitched)
  - **Decision latency, auctions, and scene lookup**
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
    - [How do I size a synchronized break and survive a regional failure?](#how-do-i-size-a-synchronized-break-and-survive-a-regional-failure)
    - [How do I isolate publishers and protect viewer data?](#how-do-i-isolate-publishers-and-protect-viewer-data)
    - [How do I prove contextual targeting improves results safely?](#how-do-i-prove-contextual-targeting-improves-results-safely)
- **Scaling and failure deep dives**
  - **Reliability and serving**
    - [How do I handle failures and retries across the live and VOD pipelines?](#how-do-i-handle-failures-and-retries-across-the-live-and-vod-pipelines)
    - [What keys and partition counts would I use for Kafka, Flink, Redis, and PostgreSQL?](#what-keys-and-partition-counts-would-i-use-for-kafka-flink-redis-and-postgresql)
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

    PUB["Publisher player<br />or SSAI"] --> DECIDE["Ad decision service"]
    CONTEXT --> DECIDE
    DECIDE <--> DEMAND["Programmatic demand"]
    DECIDE --> PUB
    PUB --> EVENTS["Ad events"]
    class H,ANALYSIS,CONTEXT,PUB,DECIDE,DEMAND,EVENTS wide
```

Then expand the **publisher** box verbally or on the whiteboard:

- **Player/SDK:** overlay opportunities and rendering.
- **SSAI service:** video ad requests and manifest stitching.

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

> “For this design, we continuously analyze the publisher’s live HLS feed once per channel and reuse timestamped scene context across viewers. Our Go service matches an ad opportunity to the relevant source content time. The publisher’s player requests and renders contextual overlays, and the publisher’s SSAI requests and stitches video ads into its HLS playback.”

| Hello Interview step | What to cover |
|---|---|
| Requirements · 5 min | Analyze publisher content and serve both ad formats. Match the viewer’s content position and return by the caller’s deadline, with safe fallback. Ask about live/DVR scope, caller deadline, and ownership. Defer math until it drives a decision. |
| Core entities · 2 min | Asset or channel/feed epoch, scene interval and version, opportunity or break, decision and creative, playback event. |
| API · 5 min | Two caller contracts and the media position in each. |
| Data flow · 5 min | Trace one cooking scene to both publisher integrations. |
| High-level design · 10–15 min | Sketch the common decision path and only the analysis path the scenario needs. |
| Deep dives · 10 min | Prioritize live timing, pod ownership and deadlines, or GPU throughput depending on Jan’s questions. Leave the rest of the hour for interaction. |

## What should I clarify and what are the minimum requirements?

You already have a concrete scenario, so keep this short:

> “I’ll design an ad decision system for live linear TV. Publishers give us an HLS channel feed to analyze. They control the player and SSAI service. We’ll support two opportunities: a conventional video ad in an ad break, and an overlay during the program. Our demand is programmatic. Does that match the scope you have in mind?”

Then ask the questions that most affect the design:

> “Will the publisher provide the channel ID and the relevant position in the stream when requesting an ad? And for overlays, do we have an integration in the player that can render the ad?”

If Jan doesn’t specify, state your assumptions and move on.

### Functional requirements

Keep it to **three**:

1. **Analyze live channels:** Continuously analyze each publisher’s HLS feed and produce timestamped contextual signals.
2. **Make ad decisions:** For a publisher’s ad opportunity, use the relevant context and programmatic demand to choose an eligible ad.
3. **Support both formats:** Return a linear ad for an ad break or an overlay ad for display during the program.

That’s enough to drive the whole architecture.

### Non-functional requirements

Again, keep it to **three**:

1. **Low-latency decisions:** Return an ad within the publisher’s deadline. I’d propose a target such as **p99 under 200 ms**, then ask Jan whether that fits the scenario. It’s an interview assumption, not a Kontext SLA.
2. **Correct, timely context:** Match the ad request to the right channel and content time; don’t use stale or mismatched context.
3. **Availability at scale:** Keep serving through failures and handle large, synchronized spikes when many viewers reach an ad break.

A useful sentence:

> “I’ll prioritize returning a safe, timely decision over waiting indefinitely for perfect context or every bid.”

That means a fallback or no-ad response is sometimes the correct outcome.

### Capacity estimation

Say exactly what you proposed:

> “I’d like to skip detailed capacity estimates upfront and do the math later if it affects a specific design decision—for example, how many analysis workers we need or how much ad-request traffic a live break creates.”

---

## Which core entities belong on the whiteboard?

I’d start with the identifiers that cross service boundaries. A scene and a break are different records even when the scene supplies its context.

| Entity | Example | Why it exists |
|---|---|---|
| Content reference | `publisher=p1, channel=cook1, epoch=e9` or `asset=pasta42, version=v3` | Distinguishes feeds and edits. |
| Scene | `c91, [20:15:02.400Z,20:15:09Z), tags=[pasta,cookware], revision=2` | Reusable context and provenance for the lookup. |
| Opportunity | `o42, format=overlay, valid_interval=…` or `b77, format=video, duration=60s` | Captures what can be filled and when. |
| Decision | `d1, break=b77, slot=2, creative=c4, duration=15s` | Connects selection, retries, and downstream measurement. |
| Playback event | `evt9, decision=d1, slot=2, type=complete` | Records an observed outcome with its own identity. |

For live, preserve the source timeline in the first three records. For VOD, use offsets against the exact asset version. Keep shared scene context independent of viewer-level data so it can be reused across sessions.

## What APIs and system interfaces map to the core entities for live TV and VOD?

> “I’d use the same decision interfaces for both designs. The player SDK requests an overlay for its current content position, and publisher SSAI requests video ads for a break. Live requests identify a channel, feed epoch, and mapped source time. VOD requests identify an asset version and a source offset. Both return a decision ID that we can join to playback events.”

The endpoint names and payloads below are illustrative. The publisher owns playback and stitching.

| Interface and caller | Core entities | Live TV example | VOD example | Result and purpose |
|---|---|---|---|---|
| Publisher supplies content for analysis | Content reference | Register an HLS feed for `cook1/e9` with its source timeline mapping | Supply an MP4 or discover it from MRSS as `pasta42/v3` | A registered feed or asset version gives the analysis pipeline a stable identity for publishing scenes. |
| Internal context lookup by the decision service | Content reference, scene | `cook1/e9 @ 20:15:04Z` in source time, or an eligible pre-break range | `pasta42/v3 @ 12400 ms` in source time, or an eligible pre-cue range | A matching scene ID, interval, tags, safety signals, and revision, or no eligible context. Both decision paths reuse this lookup. |
| `POST /v1/overlay-decisions` from the player SDK | Content reference, opportunity, decision | `session=s7, opportunity=o42, cook1/e9, content_utc=20:15:04Z` | `session=s7, opportunity=o42, pasta42/v3, content_ms=12400` | Decision ID, renderable creative, and validity interval on the source timeline, or no-fill. The SDK checks the playhead before rendering. |
| `POST /v1/video-ad-decisions` from publisher SSAI | Content reference, break opportunity, decision | `break=b77, cook1/e9, break_utc=20:15:14Z, duration_s=60` from a mapped SCTE-35 break | `break=b77, pasta42/v3, cue_ms=120000, duration_s=60` from a preset cue | The request includes the deadline and slot constraints. Return a decision ID and an ordered selection in VAST or the agreed format, or no-fill. SSAI stitches ready ads or applies its fallback. |
| `POST /v1/playback-events` from the agreed publisher integration | Decision, playback event | `event_id=evt9, session=s7, decision=d1, slot=2, type=complete` | Same event contract for a VOD decision | Acknowledge the event and deduplicate by its stable identity. The decision ID joins observed playback to the original selection. |

On live requests, the publisher maps the player position or splice cue to the same source timeline the analysis feed uses. On VOD requests, it maps any stitched playback position back to the exact asset version’s source offset. Scope requests to the authenticated publisher, and use a stable request key for retries of the same session and opportunity while the decision is valid. [Publisher API details](#what-do-the-two-publisher-apis-receive-and-return) · [README live and VOD designs](../README.md#scaling-scenebid-vod-and-live-linear-tv)

### Sample API requests and responses

#### `POST /v1/overlay-decisions`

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

#### `POST /v1/video-ad-decisions`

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
  "deadline_utc": "2026-11-30T20:15:11.250Z"
}
```

**Live TV response · HTTP 200**

```json
{
  "status": "filled",
  "decision_id": "d-video-live",
  "break_id": "b77",
  "ads": [
    {
      "slot": 1,
      "creative_id": "cookware-30",
      "duration_s": 30,
      "vast_url": "https://ads.example.com/vast/d-video-live/1"
    },
    {
      "slot": 2,
      "creative_id": "grocery-30",
      "duration_s": 30,
      "vast_url": "https://ads.example.com/vast/d-video-live/2"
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
  "status": "filled",
  "decision_id": "d-video-vod",
  "break_id": "b77",
  "ads": [
    {
      "slot": 1,
      "creative_id": "cookware-30",
      "duration_s": 30,
      "vast_url": "https://ads.example.com/vast/d-video-vod/1"
    },
    {
      "slot": 2,
      "creative_id": "grocery-30",
      "duration_s": 30,
      "vast_url": "https://ads.example.com/vast/d-video-vod/2"
    }
  ]
}
```

The VOD cue is an asset offset. The deadline is a wall-clock cutoff in both designs. In this example, each VAST URL addresses one selected ad. The publisher integration could also agree on a single pod-level VAST response.

Either decision API can return HTTP 200 with a no-fill outcome when there is no eligible ad before the cutoff. The player skips the overlay or SSAI applies the publisher’s fallback.

**Example no-fill response**

```json
{
  "status": "no_fill",
  "decision_id": "d-video-empty",
  "reason": "no_eligible_ad"
}
```

#### `POST /v1/playback-events`

The same payload works for live or VOD. This example reports playback of slot 2 from the live video decision above. The publisher uses the same event ID on retry.

**Request**

```json
{
  "event_id": "evt9",
  "session_id": "s7",
  "decision_id": "d-video-live",
  "slot": 2,
  "type": "complete",
  "occurred_at_utc": "2026-11-30T20:16:20Z"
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

Use the second sequence diagram. Publisher SSAI supplies the break position and Go looks up eligible pre-break context before asking demand. [README SCTE-35 break sequence diagram](../README.md#follow-one-cooking-scene-through-the-whole-system)

## How does the OpenRTB bid flow work for CTV?

Trace the opportunity from publisher SSAI to Go, the SSP, and DSPs. Then trace the selected video ads back to SSAI. [README OpenRTB CTV bid flow](../README.md#openrtb-bid-flow-for-ctv)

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
| Publisher SSAI | `break=b77, channel=cook1, epoch=e9, break_utc=20:15:14Z, duration_s=60, deadline=…`. For VOD send the asset version and preset cue time. | Ordered video selection with durations and VAST or equivalent agreed response, or no-fill. SSAI stitches ready media into the playback manifest and applies its fallback. |

The SDK can ask at publisher-approved overlay opportunities, or prefetch opportunity windows from Kontext and request a decision shortly before the viewer reaches one. Recheck the window on seek, pause/resume, or scene change. Use a stable opportunity ID so a retry can return the same decision within its validity period.

## How does the cooking scene flow through both integrations?

Start with the chef making pasta. The HLS worker gets the relevant frames and audio, and the context pipeline publishes a timed interval tagged cooking, pasta, and cookware. The player can request an eligible overlay for that interval. The SDK checks that the scene still applies when the creative is ready, particularly after a seek or pause.

When the publisher’s SSAI detects a subsequent SCTE-35 break, it requests video demand with a mapped break time, duration, and deadline. Go looks up recent program context, asks eligible demand, and returns a selection or no-fill. SSAI stitches the selected video and the player or publisher reports creative-level playback. For VOD, use the same calls with asset offsets and a publisher-defined cue. [Both cooking sequence diagrams](../README.md#follow-one-cooking-scene-through-the-whole-system)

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

Example: analyze **two consecutive six-second `.ts` segments** as one roughly **12-second** window when a sentence or action spans the boundary.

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
    W["AI workers"] --> K["Kafka observations"]
    K --> F["Flink context<br />processing"]
    F --> R["Redis: recent context"]
    F --> D["PostgreSQL:<br />retained context"]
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
Topic: channel-observations
Key:   publisher_id + channel_id
Value: timestamped observation
```

For example:

```text
Key:
publisher-1:cooking-channel
```

A vision observation:

```json
{
  "event_id": "vision-seg104-frame1",
  "event_type": "vision_observation",
  "publisher_id": "publisher-1",
  "channel_id": "cooking-channel",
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
  "event_id": "speech-seg104",
  "event_type": "transcript_observation",
  "publisher_id": "publisher-1",
  "channel_id": "cooking-channel",
  "media_start_pdt": "2026-11-29T20:15:01.500Z",
  "media_end_pdt": "2026-11-29T20:15:04.500Z",
  "transcript": "Add the pasta to the pan.",
  "model_version": "speech-model-v1",
  "processed_at": "2026-11-29T20:15:08.000Z"
}
```

These JSON messages are **illustrative**. You might use JSON initially and choose a schema-controlled format such as Protobuf or Avro if interoperability and schema evolution justify it.

The key detail is that each observation contains:

- **Which publisher and channel?**
- **Which media-time interval?**
- **What did the model observe?**
- **When was it processed?**
- **Which model and source produced it?**

`media_start_pdt` is the event’s content-time reference. `processed_at` measures when the system finished the work. We don’t substitute one for the other.

## How should I organize Kafka topics?

I’d keep the initial topic design simple:

| Topic | What goes into it | Example key |
|---|---|---|
| `channel-observations` | Vision and transcription observations. | `publisher_id:channel_id` |
| `channel-context` | Aggregated scene or short-window context produced downstream. | `publisher_id:channel_id` |
| `ad-playback-events` | Decisions, impressions, ad starts, completions, and errors, as supported by the integration. | Depends on the ordering and processing needs. |

You could split vision and transcription into separate topics if they have different producers, security rules, retention, throughput, or consumers:

```text
channel-vision-observations
channel-transcript-observations
```

That’s a reasonable evolution, not something I’d add automatically.

Likewise, the `ad-playback-events` topic is **separate from content analysis**. Its best partition key depends on whether a consumer needs ordering by decision, session, campaign, or something else. There isn’t one universally correct key for all event-processing jobs.

## How do I partition Kafka by channel?

Suppose:

```text
Topic: channel-observations
Partitions: 64
```

The producer sends each event with a key such as:

```text
publisher-1:cooking-channel
```

With a consistent key-based partitioner and an unchanged partition count, records with the same key go to the same partition.

A possible distribution might be:

| Channel key | Example partition |
|---|---:|
| `publisher-1:cooking-channel` | 3 |
| `publisher-1:news-channel` | 8 |
| `publisher-2:sports-channel` | 3 |

The numbers are illustrative; multiple channels can share a partition.

For the cooking channel, the stream might contain:

```text
Partition 3:

1. cooking-channel → vision observation, 20:15:00–20:15:06
2. cooking-channel → transcript observation, 20:15:01–20:15:04
3. cooking-channel → vision observation, 20:15:06–20:15:12
```

### Why key by channel?

It makes channel-based processing natural:

> “All observations for the same channel go through the same logical stream, so a consumer can maintain channel-specific context.”

For **10,000 channels**, imagine one Kafka topic named `channel-observations` with **64 partitions** for an initial load test. A topic is the named stream. A partition is one ordered log within that stream. The key tells the producer which log to write to. For example, the cooking channel’s vision and transcript records both use `publisher-1:cooking-channel`, so both go to partition 3 in the example above. The sports channel can share partition 3 and still have its own records and Flink state. With 10,000 channel keys, you would average about **156 keys per partition** if they were evenly distributed.

- **Estimate the record rate.** If each channel publishes one vision record and one transcript record every six seconds, that’s about **3,300 records/s** across the topic, or **52 records/s per partition** on average. At 1 KB per record, that’s about **3.3 MB/s** before replication. These are observations, independent of the viewer-facing ad request rate.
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

The 250 ms timeout covers the decision call. The publisher needs separate time for media readiness and stitching. Estimate measurement traffic independently from decision QPS. [Live polling cadence](#how-often-should-i-analyze-the-live-hls-feed) · [Sports burst and failover](#how-do-i-size-a-synchronized-break-and-survive-a-regional-failure) · [README capacity and tradeoffs](../README.md#capacity-and-tradeoffs)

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
    M --> K["Kafka observations"]
    K --> F["Flink context<br />aggregation"]
    F --> R["Redis: recent context"]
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

> “I’d run three long-lived ECS services on EC2. CPU tasks poll and decode the feed. Two independently scaled GPU services handle speech and vision. The CPU worker calls both services in parallel, and Kafka carries their completed observations to Flink.”

| Live box | Proposed deployment | Example input → output |
|---|---|---|
| Decode segments and map media timestamps | FFmpeg and timestamp-mapping code in the feed ingest service on CPU EC2 instances. One task can own multiple feeds. | `cook1/e9/segment_104.ts` and its playlist time anchor → six seconds of PCM audio and three sampled frames with source timestamps. |
| Speech-to-text | A separate ECS service on GPU EC2 instances, with a warm Whisper model in each task. Benchmark a smaller CPU model before committing to GPU speech. | Timestamped PCM → “Add the pasta to the pan,” with its source start and end times. |
| Vision inference | Another ECS service on GPU EC2 instances, with a warm vision model in each task. | Three source-timestamped frames or a montage → observations such as pasta and cookware with supporting frame times. |

The ingest task sends two internal RPCs with the same segment identity and a deadline. It publishes each successful result to Kafka as it arrives using a stable observation ID. If speech completes and vision times out, publish speech, record the missing vision result, and advance to the next segment. Retry only while the result can still arrive in time. Bound the number of outstanding requests so a slow model cannot fill the ingest task’s memory or delay newer segments indefinitely.

Keep a minimum number of warm tasks and GPU instances. Scale each model separately using sustained queue age, deadline misses, and measured capacity per replica. For example, when vision requests start waiting while speech remains current, add vision replicas and, if needed, GPU instances to place them on. ECS runs and replaces the containers. The application handles feed assignment, request deadlines, and inference results. Step Functions and AWS Batch remain the VOD path for tracking and retrying finite asset jobs. [AWS ECS GPU task definitions](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/ecs-gpu.html)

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

The sample IDs, timings, and fallback policy are illustrative.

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
    Note over A: Apply campaign rules, gather eligible demand, assemble pod
    A-->>S: Ordered VAST ads with inline creatives or wrappers
    Note over S: Resolve wrappers and save media and event URLs
    S->>M: 5. Check creative readiness
    M-->>S: Compatible packaged renditions
    Note over S: Bind VAST event URLs to a session-specific ad instance
    S-->>P: 6. Return stitched playlist and provide ad-instance context
    loop As playback reaches ad milestones
        P->>S: 7. Call SSAI API with ad instance and playback milestone
        Note over S: Validate and deduplicate the event
        S->>T: 8. Fire matching ad beacons, showing the ad played
    end
    S->>R: 9. Record delivery milestones for reconciliation
```

1. **Keep the source playlist current.** The SSAI service regularly downloads each active channel’s rolling HLS media playlists from the origin. For example, it sees the media sequence advance and discovers fresh segment URLs and cue metadata. Share that source view across sessions on the same channel so each viewer’s playlist reload can use the latest available copy.
2. **Identify the break.** Read the splice-out signal and any planned duration from the source playlist. For example, an SCTE-35 cue carried in `EXT-X-DATERANGE` announces a 120-second break. Use a stable break ID across playlist refreshes and track the splice-in or updated end when available. In VOD, the starting point is a preset cue on the asset timeline. [HLS mapping for SCTE-35 cues](https://www.rfc-editor.org/rfc/rfc8216.html#section-4.3.2.7.1)
3. **Maintain viewer playback state.** When someone tunes in, the player starts a playback session and reloads its live playlist as playback advances. SSAI associates that session with the channel and looks up breaks in the relevant playlist window. Reuse the session’s break decision on playlist refreshes and rendition switches so the pod stays consistent. When a cue and session eligibility are known, start the ad call ahead of the splice. Work back from the playlist publish deadline and leave time for selection, VAST resolution, media preparation, and fallback.
4. **Call the publisher’s ad server and assemble the pod.** SSAI calls the ad server with the break ID, placement, available duration, creative constraints, content metadata, and permitted session signals. The ad server evaluates direct campaigns, deals, and eligible programmatic demand under publisher policy. For a programmatic slot it can issue OpenRTB requests with a cutoff, then choose ads that fit together within the pod’s duration and separation rules. It returns an ordered VAST response to SSAI.
5. **Resolve VAST and bind each ready ad to the session.** Follow wrappers within a time and depth limit and collect the applicable event URLs. The creative preparation pipeline validates, transcodes, and packages creative renditions ahead of playback, with generic timed ID3 metadata such as creative ID, ad start, and duration. The same packaged creative can serve many viewers. SSAI checks that the required renditions are ready, then gives each selected occurrence its own ad-instance ID. For example, `ps_123 / ai_8f2` links this placement of `creative-123` to its break, duration, and VAST event URLs. If only 105 seconds are ready for a 120-second break, an illustrative policy fills the remaining 15 seconds with slate. [LtvAdx on decisions, wrappers, and validation](https://www.ltvadx.com/blog/how-ctv-ad-serving-works-end-to-end)
6. **Stitch the playback playlist.** SSAI provides the player with session-scoped ad-instance context and a short-lived tracking token. For each rendition, SSAI publishes an HLS media playlist that references program segments, the prepared ad and fallback segments during the break, and the returning program segments as they become available. Keep each rendition’s media sequence and timing consistent across refreshes, align splice boundaries across renditions, and add HLS discontinuity signaling where required, such as when the timestamp sequence changes. [HLS discontinuity rules](https://www.rfc-editor.org/rfc/rfc8216.html#section-4.3.2.3)
7. **Report milestones from the player’s playback clock.** A timed ID3 cue identifies the creative and its ad boundary. The player associates the cue with the current ad instance using SSAI’s session context. When playback reaches a milestone, the player calls the SSAI API with the ad-instance ID and milestone. For example, the midpoint of a 30-second spot is reported at roughly 15 seconds of ad playback. Downloading or buffering the media may happen earlier than the playback event.
8. **Fire the VAST beacons from SSAI.** After receiving the player’s API call, SSAI validates the tracking token, session, ad instance, event, and applicable consent. It deduplicates by session, ad instance, and event, looks up the matching VAST tracking URLs, and sends the beacon requests directly.
9. **Reconcile delivery.** Record the pod selection, stitch outcome, and each beacon outcome so ad operations can tell a no-bid, missing creative, and early viewer exit apart. An auction win notification records the auction outcome under the demand contract. Impression and completion beacons record their own delivery milestones. Reconcile delivery before using it for billing or advertiser reporting.

### When exactly does each beacon fire?

Suppose the first ad lasts 30 seconds. The player can use an ad-start ID3 cue and its playback clock to calculate the milestones below. Another option is to package timed cues for each milestone and report them when the playhead reaches their presentation times.

| Playback milestone reported to SSAI | VAST beacon sent by SSAI |
|---|---|
| Ad starts playing | Impression and start, when configured |
| Ad reaches 7.5 seconds | First quartile |
| Ad reaches 15 seconds | Midpoint |
| Ad reaches 22.5 seconds | Third quartile |
| Ad finishes playing | Complete |

If the viewer changes channels at 8.2 seconds, the 7.5-second milestone can already have been reported. The later milestones remain unreached even if the device buffered the full ad. This is **player-triggered, server-fired tracking**. The player supplies the playback signal and SSAI controls delivery to the VAST endpoints. A segment-request-triggered design uses media retrieval as its signal, which can get ahead of playback. [LtvAdx tracking comparison](https://www.ltvadx.com/blog/ssai-ad-tracking-server-side-vs-client-side-beacons)

## How do VOD insertion and live break replacement differ?

> “VOD gives me a known asset and cue, so I can prepare ahead. For live, I work backward from when the publisher must publish the stitched playlist and budget for the cue and creative being late.”

- **VOD example.** The publisher inserts a 30-second ad at the 12:00 content cue in `pasta42:v3`. In an illustrative stitched timeline, a playhead at 12:40 maps to 12:10 of source content. The SDK uses that source offset for an overlay lookup and suppresses program overlays during the ad under the assumed policy.
- **Live example.** On `cook1/e9`, an SCTE-35 cue maps to 20:15:30Z on the source content timeline. SSAI requests video ads early enough to publish the next playlist, then replaces the publisher-designated break window and resumes program at the mapped return point. A DVR viewer may play the break later. The lookup still uses 20:15:30Z and the same feed epoch. Follow the publisher’s cue-update and fallback policy if live break duration changes. [README live and VOD publisher integrations](../README.md#scaling-scenebid-vod-and-live-linear-tv)

## What if the selected creative cannot be stitched?

> “I track media readiness independently from ad selection. If the creative cannot play across the publisher’s required renditions by the cutoff, SSAI uses its ready fallback and keeps the break playable.”

For example, a 30-second cookware creative is eligible in the auction but its packaged audio or a required video rendition is missing. Cache ready renditions by creative version and packaging profile, validate duration and segment availability, and exercise transitions during rendition switches on representative devices. If a VAST wrapper fails, media preparation runs late, or the duration differs from the bid, log the reason against the creative and decision. Keep creative fetch failures and stitching errors visible separately from demand no-bids. [README VAST example](../README.md#vast-response)

## How do I meet the SSAI deadline during a traffic spike?

Work backward from **when SSAI must publish the manifest**. If it gives Go 150 ms, an illustrative budget is 20 ms for context and eligibility, 90 ms for eligible demand, 20 ms for selection and serialization, and 20 ms of margin. Fetch ready context from Redis. Bound parallel demand calls by a common cutoff and return eligible results available at that cutoff. Keep enough time on the publisher side for creative readiness and stitching.

Cache shared scene context by feed/asset, time and version. Keep session decisions scoped to publisher policy and permitted identity. Use the same decision for safe retries to the same break/session when valid. Watch p99 latency, deadline misses, late context and fill rate separately. A missed deadline should leave the publisher with a playable break.

## How do I select a programmatic ad under a deadline?

After context lookup, filter by format, placement, duration, safety, and publisher rules. If the scene is cookware and the break has a 15-second opening, a 30-second bid cannot fill that opening. Send the eligible placement to demand with a bounded deadline. Score eligible bids under the integration’s pricing and policy rules, then select the pod subject to duration and separation constraints. For an overlay, verify creative eligibility against the player’s supported render format and content window.

Budget is a spend ceiling. Pacing controls the rate of spend through a period. Frequency caps control repeated exposure for an eligible identity. Demand partners may apply those rules before returning bids. If Kontext also owns a cap, claim or update it atomically for the applicable viewer and campaign, with retry semantics and measurement reconciliation defined by policy. If no permitted stable identity is available, use contextual targeting and the publisher’s agreed fallback policy. [CTV bid flow and payloads](../README.md#openrtb-bid-flow-for-ctv)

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

**Short answer:** It depends on the integration. For the interview, state one assumption clearly.

A **pod** is the ordered set of ads selected for the break. For your README example, you can say:

> “For this example, the SSP runs the demand auction and assembles the selected ads for the 120-second break. Our decision service validates and returns the result to the publisher’s SSAI service, which prepares and stitches the ads into the manifest.”

The roles would be:

| Component | Responsibility in this example |
|---|---|
| **Publisher SSAI** | Identifies the break, requests ads, and inserts selected ads into the manifest. |
| **Kontext decision service** | Retrieves scene context, sends the opportunity to demand, applies agreed checks, and returns the result. |
| **SSP** | In this assumed integration, evaluates demand responses and assembles a pod subject to its auction and pod rules. |
| **DSPs** | Decide whether to bid and return eligible creatives and prices. |

Other arrangements are possible: the publisher’s ad server, Kontext, or the SSAI workflow may assemble some or all of the pod.

**What to say if Jan challenges you:**

> “Pod ownership is an integration choice. I’m assuming the SSP assembles it here. If the publisher’s ad server owns pod construction, Kontext can return eligible ads or bids in the format that service expects.”

That also affects **who can guarantee competitive separation**, which matters when [enforcing competitive separation](#how-do-you-prevent-two-competitors-in-the-same-pod).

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

**Short answer:** The publisher’s SSAI service applies the publisher’s agreed underfill policy. Kontext should return its result or no-fill in time for that fallback.

Continuing the example, suppose 105 seconds of ads are available for a 120-second break. The remaining 15 seconds might be filled with:

- A publisher-approved **slate**.
- A house ad or promo, if available and permitted.
- Underlying break content, if the publisher’s workflow supports it.
- Another eligible demand source, if there is enough time and the integration allows it.

The exact behavior depends on whether this live workflow is replacing existing break content, inserting into a timeline, or following another publisher-specific policy. AWS MediaTailor, for example, documents slate or underlying content as possible behavior when an ad break isn’t fully filled.

**What to say to Jan:**

> “I’d return the available valid ads or no-fill before the publisher’s deadline. The publisher’s SSAI service handles the remaining time according to its underfill policy—such as slate, a promo, or underlying break content. I’d clarify whether partial pods are accepted and who owns fallback.”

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

> “The player reports playback milestones to SSAI, and SSAI sends the beacons. I’d authenticate each event, bind it to the ad instance we actually selected, and count retries once. That protects the reporting path. To detect fake viewing, I’d also compare playback signals with delivery records and filter suspicious traffic before billing.”

- **Playback evidence has limits.** A segment request can fire early when a player buffers. In the player-triggered flow, report milestones when the playhead reaches them during playback. Even a valid player event has limited evidence about whether a person saw the ad. Keep segment delivery, reported playback, and measured viewability as separate signals. [LtvAdx on tracking modes](https://www.ltvadx.com/blog/ssai-ad-tracking-server-side-vs-client-side-beacons)
- **Authenticate and scope each event.** In the player-to-SSAI flow, verify a short-lived signed tracking token and confirm the ad instance belongs to that session. Validate the reported milestone against the stored ad decision. Where a tracking receiver supports signed beacon URLs, validate the signature and expiry before counting the event and reject missing or altered signatures. In a segment-triggered design, also sign ad segment URLs and verify that the segment belongs to the session’s stitched plan before it can trigger a beacon. [LtvAdx on beacon and segment signing](https://www.ltvadx.com/blog/ssai-ad-tracking-server-side-vs-client-side-beacons)
- **Make counting idempotent.** Use a stable identity such as `session_id + ad_instance_id + event_type` for a once-per-ad milestone. For example, three retries of the midpoint for slot 2 count once. The same creative appearing later gets its own ad-instance ID. Give each billable milestone one authoritative trigger, so a segment fetch and a player API call cannot each generate a billable impression. Track outbound attempts per event and destination, and reconcile ambiguous timeouts with the receiver where possible. [LtvAdx on deduplication and event ownership](https://www.ltvadx.com/blog/ssai-ad-tracking-server-side-vs-client-side-beacons)
- **Filter invalid traffic (IVT).** A valid signature establishes authenticity and scope for the signed fields. A compromised player or dishonest stitcher can still claim fake playback. Trust forwarded device and app details only from vetted, authenticated partners. Check for impossible progress, bursts of near-identical sessions, or high completion counts without corresponding playback activity. Investigate anomalies across publisher, app, and device, and exclude confirmed invalid traffic from billing. Treat anomalies as signals to corroborate because buffering, clock skew, and late events can also cause mismatches. [LtvAdx on CTV fraud and IVT detection](https://www.ltvadx.com/blog/ctv-ad-fraud-ssai-ivt-detection)
- **Reconcile gaps and failures.** Join the ad decision, stitched instance, player milestone, and beacon delivery outcome. The player may go offline and the measurement endpoint may time out, so distinguish events never observed from events observed but undelivered. A selected ad or auction win is a separate record from a playback milestone. Keep provisional counts and reconcile delivery before settlement. [LtvAdx on the ad-serving lifecycle](https://www.ltvadx.com/blog/how-ctv-ad-serving-works-end-to-end) · [Retries and late events](#how-do-i-make-measurement-reliable-under-retries-and-late-events)

### How do we detect SSAI spoofing?

> “I check who is authorized to sell the app’s inventory, who sent the request, and whether the claimed playback lines up with real session activity. An authorized seller can still send fabricated impressions.”

1. **Check the seller chain at bid time.** Resolve the claimed CTV app ID through its app-store listing. Use the listed developer domain to find `app-ads.txt`, which lists the advertising systems and seller account IDs authorized to sell that app’s inventory. Read the bid request’s OpenRTB SupplyChain object (`schain`) to see the declared sellers and resellers on this transaction. For each node, look up its seller ID in the corresponding advertising system’s `sellers.json` and check that the seller identity and role agree with the declared path and the app’s applicable authorizations. For example, if the app authorizes account `123` on an exchange and the request claims account `999`, flag the mismatch unless there is a valid authorized resale path. [IAB Tech Lab CTV Programmatic Guide](https://iabtechlab.com/standards/advanced-tv/ctv-programmatic-guide/)
2. **Authenticate the stitcher and check the claims.** Require authenticated partner connections or signed requests where supported. Compare the sender’s network with known partner infrastructure as an additional signal. Cross-check the claimed app and device against the integration’s expected traffic. Accept forwarded device data only from vetted partners. An SSAI server can legitimately sit in a data center, so treat an unfamiliar network as a reason to investigate alongside other signals. [LtvAdx on SSAI spoofing and invalid traffic](https://www.ltvadx.com/blog/ctv-ad-fraud-ssai-ivt-detection)
3. **Correlate the beacon to playback.** Use shared identifiers where available to join the decision, ad instance, authenticated player milestone, and beacon. On the publisher side, compare those records with independent delivery or playback telemetry. A burst of completion beacons with no matching sessions, or many sessions reporting identical milestone timing, warrants investigation. On the buyer side, use agreed publisher logs or independent verification where available. Hold suspicious counts for reconciliation before billing. Seller authorization verifies the commercial relationship. Corroborating playback evidence addresses the claimed impression. [LtvAdx on detecting fabricated SSAI delivery](https://www.ltvadx.com/blog/ctv-ad-fraud-ssai-ivt-detection)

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

## How do I size a synchronized break and survive a regional failure?

> “I size serving for the burst at a popular break and share the work that is common to its viewers. If a region or dependency fails, I preserve the publisher’s deadline and let playback use its fallback.”

At a Super Bowl scenario with **15M peak concurrent viewers**, model how many unique decision calls the publisher actually makes. If all 15M require a decision within 30 seconds, the break alone averages **500K requests/s**. Over six seconds it averages **2.5M requests/s**, before retries and background traffic. These are burst scenarios. The 30-second option assumes enough advance notice and a valid decision window.

Before kickoff, reserve regional API and partner capacity, prewarm shared context and creative readiness with the publisher, and rehearse a break plus a regional failure. Where cue lead time permits, prefetch and stagger requests under publisher control. Reuse eligible decisions only within their allowed scope. If 1,000 requests on one API instance need the same sports scene at once, make one Redis read and let those requests share it. Cache the scene briefly on API instances across the region. Each request still evaluates its own ad eligibility. Reserve headroom for other publishers, enforce concurrency limits, and return a deadline-safe fallback when demand saturates. The publisher owns the video stream and SSAI fallback. One or two hot sports channels may dominate serving and measurement traffic while each still needs only one analysis feed.

For regional recovery, define the freshness and replay window from the product’s availability target. Replicate or rebuild shared context in a warm region, keep publisher policies versioned, and carry the same request identity to avoid a second auction on retry where the contract supports it. If frequency-cap or budget state cannot be safely read or updated, use only publisher-approved options that do not require that state, or return no-fill. Exercise the failover with a load test and confirm playback continues when both decision paths are unavailable.

## How do I isolate publishers and protect viewer data?

> “I authenticate each publisher, scope every read and write to its inventory, and use only the viewer signals allowed for that placement. I can still serve from contextual signals when audience targeting is unavailable.”

For example, publisher `p1` can ask for `cook1/e9` under its own credentials. Derive tenant identity from authentication, include it in context, decision, and event keys, and authorize access to stored evidence and configuration. Build a partner-specific field allowlist for outgoing bids. Keep raw viewer identifiers and transcripts out of decision logs, use an opaque permitted identifier only if the agreed cap requires it, and apply retention to stored media, evidence, and events. Define a contextual-only or no-fill path explicitly for each publisher.

## How do I prove contextual targeting improves results safely?

> “First I test whether we found the right scene and applied safety rules. Then I compare contextual targeting against the publisher’s current approach on real playback and revenue.”

Start with human-labeled scenes covering fast cuts, weak audio, inaccurate timestamps, and unsafe adjacency. Measure category accuracy, unsafe misses, alignment errors, and how often context is ready before serving. For example, verify that a cookware match belongs to the pasta segment and does not bleed into the following scene. Keep the model version and evidence for review. Shadow-score a new model or policy and compare changes in eligibility before it can affect playback.

For a limited rollout, assign eligible sessions consistently to contextual targeting or the publisher’s existing baseline. Keep demand access and slot constraints comparable, and monitor rendered overlay engagement or revenue per eligible opportunity alongside fill, deadline misses, playback disruption, and safety incidents. For example, if the rollout’s deadline miss rate goes above an agreed 1% limit, switch those sessions back to the previous model or policy and compare the timeout traces.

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

**Empty, black, or silent channels.** Track playlist age, media-sequence progress, segment fetch results, track presence, frame luminance, and audio energy. A black frame or quiet scene can be valid. Over several segments, combine those signals with decoder and origin health before flagging a blackout. For example, a stalled sequence plus repeated segment 404s marks a gap and opens a per-feed circuit breaker. Retry occasional probes and resume from the newest useful segment when the feed recovers. An advancing feed with sustained black video and silence gets an unavailable context interval under the agreed policy. Preserve unaffected modalities if useful and avoid inferring safety or carrying stale context across the gap.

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

**Redis example.** In the key names below, the hash tag keeps the two keys for one feed epoch in the same cluster slot. Use UTC epoch milliseconds for scores, with readable times in the values for this example.

```text
ctx:{p1:cook1:e9}:starts   ZSET   score=<epoch ms for 20:15:00Z> member=w104
ctx:{p1:cook1:e9}:windows  HASH   field=w104
value={"from":"20:15:00Z","to":"20:15:06Z","rev":2,"tags":["pasta","cookware"],"safety":"eligible","coverage":["vision","speech"]}
```

For a viewer at source time `20:15:04Z`, find the latest start at or before that time. Redis finds `w104` at `20:15:00Z`, and the service returns its pasta and cookware tags because the interval ends at `20:15:06Z`. At exactly `20:15:06Z`, look for the next window. If it is missing, return no eligible context for that position. Keep the serving windows non-overlapping, or query candidate overlaps explicitly. Update the index and record together, reject older revisions, and prune members and records outside retention. Start with an illustrative 30-minute live history if it covers the supported delay. For very hot reads, replicate shared immutable context in regional and process-local caches, coalesce misses, and bound cache age. Keep viewer-specific decisions scoped to eligibility and session.

**PostgreSQL.** Start with a highly available writer and use replicas for read-heavy workloads that tolerate replication lag. Index VOD lookup by publisher, asset ID, version, and start offset. Add table partitioning when pruning or retention warrants it. If one writer is measurably saturated after batching and cache fixes, distribute assets by a hash of publisher and asset ID so each asset’s versions stay together. Avoid a write per playback event in the metadata database. For actual inference overload on one feed, distribute pure work by segment or modality before Flink regroups by feed and source time. Salt associative counters, while preserving per-feed scene alignment. [Hello Interview sharding lesson](https://www.hellointerview.com/learn/courses/system-design/lesson/thinking-in-scale/sharding)

## How do I recover with seven days of Kafka retention?

> “Kafka gives me a bounded replay window. I store Flink checkpoints outside Kafka, make sinks safe to replay, and archive the records I need beyond seven days.”

- **Broker failure.** An illustrative multi-AZ setup uses three replicas, `min.insync.replicas=2`, and idempotent producers with `acks=all`. If the cluster cannot accept writes, retry with backoff. For billable events, acknowledge only after Kafka confirms the write or a separate durable store has saved it for later delivery. For example, if Kafka is down, save event `evt9` in that store and publish it when Kafka recovers. Keep `evt9` unchanged so a retry counts once. For expired live inference, record and surface gaps. [Apache Kafka replication and retention](https://kafka.apache.org/43/design/design/)
- **Processor or sink failure.** For example, checkpoint Flink to durable object storage every 30 seconds, then restore source offsets and keyed state after a crash. Keep the context sink idempotent by interval and revision, and reporting writes idempotent by aggregate key and version. Buffer through Kafka on sink outages within retention. Monitor oldest unread offset age, archive lag, storage limits, and time to catch up. Seven-day retention applies even while consumers are down, and size-based limits must support the target. [Apache Flink checkpointing](https://nightlies.apache.org/flink/flink-docs-stable/docs/dev/datastream/fault-tolerance/checkpointing/)
- **Long or regional outage.** Archive required raw measurement events and selected observations to durable object storage, with event IDs and completeness manifests by source partition and offset range. Recover older ranges from the archive and bridge to Kafka at a known boundary. Replicate critical archives or outboxes across regions if the RPO requires it. A Kafka-to-S3 consumer cannot recover records that never reached Kafka, so buffer critical inputs durably upstream during broker unavailability. If the source media also expired and no copy exists, record the loss rather than promising replay. Store source media only where rights and recovery needs justify it.

## Do live TV and VOD need a load balancer or API gateway?

> “Both share a regional load-balanced decision tier. I add a gateway when partner authentication, quotas, or API management warrant it, and measure that hop against the deadline.”

An illustrative path is `publisher SSAI → regional load balancer → healthy stateless Go instance → decision or no-fill`. An L7 load balancer spreads traffic across zones, terminates TLS where appropriate, and drains failed instances. It can handle routing while the service validates partner credentials. A managed API gateway can add centrally managed authentication, per-tenant throttles, and version routing if its quotas, cost, and added latency work at peak. Avoid retry amplification across layers. Keep event ingestion isolated from decision traffic. VOD uploads go straight to object storage with scoped access and workers consume queues. Live ingest polls publisher origins. Neither media path needs to pass through the decision gateway.

## Are these kappa designs and when should I add reconciliation or OLAP?

> “Live context has a kappa-style replay path through Kafka and Flink. VOD analysis is a batch pipeline. I’d separately reconcile billable events from archived raw data, and rerun AI only for sampled evaluation or targeted backfills.”

- **Recover streaming state.** Replay durable observations into the same aggregation logic or a shadow output and compare it with the serving view. For example, rerun `p1:cook1:e9` from 20:00 to 20:10 and compare window revisions. Replay existing observations when the aggregation was wrong. Re-run inference on retained media or frames when the model output itself was wrong. Publish repairs with explicit versions after validation.
- **Reconcile measurement where the stakes justify it.** The Ad Click Aggregator example adds a periodic batch check alongside streaming aggregates. Here, archive qualified inputs and compare finalized counts per publisher, campaign, minute and event type. Start with a scheduled SQL or batch job over S3. Use Spark when data volume or joins warrant it. For example, if the dashboard shows 9,980 starts for campaign C at 20:15 and the archived events yield 10,000 unique valid starts, publish a correction that replaces the count with 10,000. Applying the same correction twice still leaves 10,000. Reconcile decisions, reported playback, accepted beacons and partner campaign delivery at the appropriate grains. A selected ad alone contributes no impression. [Hello Interview Ad Click Aggregator review](https://www.hellointerview.com/learn/courses/system-design/lesson/scaling-writes/review-ad-click-aggregator)
- **Evaluate model quality separately.** Sample replayable live and VOD assets, compare speech to synchronized caption references and vision to human-labeled frames. Captions can lag or paraphrase. Validate Flink with deterministic replay fixtures and compare persisted intervals and counts against expected results. For example, check whether a pan was labeled at the right time and whether published context stayed within the approved scene. Run this on releases, incidents, and representative samples before funding continuous duplicate AI processing.
- **Add OLAP when the query workload calls for it.** S3 columnar files and scheduled aggregates can support early reporting. If advertisers need interactive queries over campaign, publisher, creative, and time at high concurrency, load aggregates into an OLAP store such as Redshift. Example input is validated minute-level playback metrics, and output is a campaign completion-rate report. Keep it off the ad decision path.

## How do I cut live and VOD inference cost with a temporal montage?

> “I’d sample frames with FFmpeg and try a small time-ordered contact sheet as the first visual input. I’d measure whether it lowers cost at the same quality, and send full frames only for ambiguous or safety-sensitive cases.”

- **Live.** Decode one low-resolution variant, sample two or three frames per six-second unit, and keep their source timestamps. For example, tile frames at +1, +3 and +5 seconds left to right and ask the model to cite tile numbers for cookware or brand evidence. Build the grid inside the current unit to avoid waiting on the next segment. Use validated captions or voice activity detection where appropriate, and bound batching by how soon context is needed.
- **VOD and reruns.** Use FFmpeg shot detection and representative frames to build a montage per shot group. Cache results by asset version or content hash, sampling recipe, model, and prompt version. For a rerun of a known episode, map the channel’s source timeline to the exact asset version and reuse its durable annotations. Reanalyze changed edits, unmatched intervals, and live inserts. Expire routine live segments and low-value observations after the useful recovery window.
- **Measure the tradeoff.** Compare GPU-seconds, visual tokens, cost per video hour, p95 time to ready context, and recall for short appearances, text, logos, and unsafe scenes. Grid downscaling can hide small details, and a larger composite may still use many tokens depending on the model. Preserve tile-to-frame timestamps and escalate uncertain tiles to crop or frame inference. The engineering example applies montages to ad brand recognition. Its savings are a hypothesis to test for program context. [Temporal montage engineering example](https://code.tubitv.com/adrise-brand-intelligence-how-we-use-ai-to-recognize-brands-in-ad-video-bc036aeeabf1)

## How do I close the interview in sixty seconds?

> “For a 120-second live break, the publisher’s SSAI service sends us the channel, break position, duration, constraints, and deadline. We map the break to the same timeline as our analysis and retrieve the agreed pre-break context.
>
> In this example, our service sends the contextual opportunity to an SSP, which assembles an eligible pod under its auction rules. A 15-second ad is valid if allowed, but the total pod must respect the break duration and maximum number of ads. The pod owner also applies advertiser and competitive-separation rules.
>
> If demand times out or the pod is underfilled, we return the valid result or no-fill by the deadline, and the publisher’s SSAI service applies its fallback policy.
>
> Finally, we track playback separately from the decision. The player or SSAI integration fires VAST tracking beacons for the applicable events, so an ad that was selected but never played doesn’t count as a played impression.”
