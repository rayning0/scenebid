# SceneBid: AI Video Intelligence and Contextual Ad Decisioning

### by Raymond Gan. See [YouTube video](https://youtu.be/xCv5L5h6D8A) of my demo.

SceneBid is a local proof of concept that analyzes video and audio to find timestamped contextual ad opportunities. It uses a compilation of [1977 television commercials](https://archive.org/details/1977TVCommercials) as a sample video.

I combine real AI-generated video intelligence with fictional ad campaigns and simulated bids:

1. The [Python analysis worker](https://github.com/rayning0/scenebid/tree/main/analysis-worker) produces timestamped transcript and scene annotations.
2. The Go decisioning service generates simulated ad decisions and serves playback APIs. It picks eligible ads using the generated annotations and explains each decision.
3. The browser shows synchronized contextual information and overlay ads at the right video moments. It plays the video and shows contextual overlays, timestamped dialogue, scene summaries, and active ad info.

Relevant Go decisioning code:

- [`cmd/scenebid/main.go`](cmd/scenebid/main.go): implements the `decide` command and the HTTP `serve` mode, including the `/api/decision`, `/api/opportunities`, and `/api/context` playback endpoints.
- [`internal/auction/auction.go`](internal/auction/auction.go): evaluates bids and selects eligible winners or returns no-fill decisions.
- [`internal/model/model.go`](internal/model/model.go): defines bids and ad decision data structures.
- [`internal/model/contract.go`](internal/model/contract.go): defines the generated analysis and ad-opportunity contract consumed by decisioning.

## Problem

Streaming video publishers must understand what's happening at a specific moment in a video, decide if an ad matches that moment, and choose among advertisers interested in that context.

SceneBid explores the relation between:

- Multimodal video and audio AI understanding.
- Timestamped scene-level metadata.
- Contextual ad targeting and brand separation.
- Ad eligibility and auction decisions.
- Video playback and contextual ad presentation.

## Table of Contents

- [Demo](#demo)
- [MVP Scope](#mvp-scope)
- [Architecture](#architecture)
- [Process Flow](#process-flow)
- [Priorities](#priorities)
- [Repository Layout](#repository-layout)
- [Run and Verify](#run-and-verify)
  - [Generated analysis and decision files](#generated-analysis-and-decision-files)
  - [Apple Silicon GPU setup](#apple-silicon-gpu-setup)
  - [Analysis worker command and parameters](#analysis-worker-command-and-parameters)
- [MVP Limitations](#mvp-limitations)
- [Ad Tech Terms](#ad-tech-terms)
- [Scaling SceneBid: VOD and live linear TV](#scaling-scenebid-vod-and-live-linear-tv)
  - [VOD: Analyze once, serve many viewers](#vod-analyze-once-serve-many-viewers)
  - [Live linear TV: Analyze each channel feed continuously](#live-linear-tv-analyze-each-channel-feed-continuously)
  - [Follow one cooking scene through the whole system](#follow-one-cooking-scene-through-the-whole-system)
  - [OpenRTB bid flow for CTV](#openrtb-bid-flow-for-ctv)
    - [Bid Request](#bid-request)
    - [Bid Response](#bid-response)
    - [VAST Response](#vast-response)
    - [Programmatic Ad Buying Models](#programmatic-ad-buying-models)
  - [Capacity and tradeoffs](#capacity-and-tradeoffs)

## Demo

I finished the "P0: end-to-end" local demo for my sample video!

Place `TV_Commercials_1977.mp4` in `data/input/` before starting the demo. You can generate HLS assets separately using the FFmpeg command in [Run and Verify](#run-and-verify). The browser falls back to the local MP4 when HLS is unavailable.

1. In Terminal, first run `go run ./cmd/scenebid serve`
2. Playing my `TV_Commercials_1977.mp4` video in http://localhost:8080/ shows this:

- Start of video, showing Oscar Mayer bologna commercial. No overlay ad yet:

![Start of video. Oscar Mayer commercial.](https://github.com/rayning0/scenebid/blob/main/img/scenebid_demo_no_ad.png)

- At 22.5 secs, it shows overlay ad #1 at bottom of video. It's for Oscar Mayer Bologna. Clicking "Learn more" link opens Oscar Mayer site:

![Oscar Mayer Bologna overlay ad](https://github.com/rayning0/scenebid/blob/main/img/scenebid_demo_ad1.png)

- At 67.5 secs, overlay ad #2, for Del Monte corn:

![Del Monte corn overlay ad](https://github.com/rayning0/scenebid/blob/main/img/scenebid_demo_ad2.png)

- At 157.5 secs, overlay ad #3, for "Hardy Boys and Nancy Drew Mysteries" TV show:

![Hardy Boys TV show overlay ad](https://github.com/rayning0/scenebid/blob/main/img/scenebid_demo_ad3.png)

- At 187.5 secs, overlay ad #4, for Triscuit wafers:

![Triscuit overlay ad](https://github.com/rayning0/scenebid/blob/main/img/scenebid_demo_ad4.png)

3. In 2 cases, we see overlay ads:

- If video naturally hits that ad time while playing.
- If we click orange dot placed at the ad time.

4. Right side shows **Dialogue**, which changes as video plays.
5. Right side shows **Scene Summary**, AI understanding of what's happening in each scene.
6. As each ad pops up, right side shows **Ad Playing**.

Mock OpenRTB exchange behavior remains exploratory; campaign demand and bids are still fictional.

## MVP Scope

### Real analysis

- Read the local `TV_Commercials_1977.mp4` file.
- Detect visual shot boundaries and extract timestamped frames.
- Transcribe speech with `faster-whisper`.
- Analyze frames and transcript excerpts with AI models.
- Produce timestamped scene annotations containing visual and audio evidence, categories, and model metadata.
- Identify likely advertisers or products when supported by the available evidence; retain unknown values when uncertain.

### Simulated demand

- Load fictional campaigns and bids from local JSON fixtures.
- Match fictional campaigns against detected categories or entities and apply a simulated bid floor of $2 CPM by default.
- Record the model's safety assessment in the simulated decision.
- Return the winning eligible bid or a no-fill reason.

### Real playback and presentation

- Play HLS assets when available or fall back to the local MP4.
- Use playback time and generated annotations to request an ad decision.
- Display the selected fictional campaign as a bottom banner overlay.
- Show a campaign logo from each campaign's `logo_url` fixture field.
- Synchronize transcript dialogue and scene summaries in the live context panel.
- Mark ad opportunities on the playback timeline.

## Architecture

```mermaid
%%{init: {"flowchart": {"wrappingWidth": 210}}}%%
flowchart TD
    classDef wide width:210px;
    V["Local MP4"] --> A["Python analysis worker"]
    A --> S["Timestamped annotations"]
    V --> H["FFmpeg HLS packaging"]
    S --> G["Go decisioning API"]
    B["Fictional bids/campaigns"] --> G
    G --> D["Ad decision/explanation"]
    H --> P["Browser player"]
    D --> P
    P --> O["Contextual overlay"]
    class V,A,S,H,G,B,D,P,O wide
```

## Process Flow

1. Place the source MP4 under `data/input/`.
2. Analyze its audio and video to produce timestamped model-generated annotations.
3. Optionally package the video into an HLS playlist and media segments.
4. Start the Go API and browser player.
5. Load candidate timestamps from `/api/opportunities`.
6. Evaluate fictional campaign bids against the matching context when the browser calls `/api/decision`.
7. Display the winning overlay, campaign logo, and decision reason, or show a no-fill explanation.
8. Update the dialogue, scene summary, and active-ad panel as playback time advances.

Video analysis happens offline. The browser requests simulated ad decisions when loading the timeline and can refresh them during playback. It displays the selected overlays at the matching timestamps.

## Priorities

### P0: End-to-end demonstration

- Real speech transcription and frame analysis on a short sample.
- Timestamped annotations with evidence.
- HLS playback in a browser.
- Fictional campaign selection using real generated annotations.
- Visible overlay and decision explanation.

### P1: Better analysis and decisioning

- Process the full video.
- Improve shot grouping and brand identification.
- Enforce configurable brand and competitor separation.
- Enforce brand-safety rules and define when unknown safety results in no-fill.
- Evaluate selected predictions against manually verified examples.

### P2: Ad-tech integration

- Simulate SSP/DSP communication with mock OpenRTB-style requests and responses.
- Add request deadlines, no-bid behavior, and decision traces.
- Add simple playback and overlay event logging.

### P3: Search and future extensions

- Add embedding-based visual and transcript search with CLIP/FAISS using ideas from [In-Video Search](https://github.com/rayning0/ivs).
- Explore linear video ads, VAST, and HLS-based SSAI separately.
- Explore live streaming analysis and low-latency updates.

## Repository Layout

- `cmd/scenebid/`: Go application entry point.
- `internal/`: Go analysis orchestration, decisioning, models, and storage.
- `analysis-worker/`: Python analysis worker for shots, transcription, and scene intelligence.
- `web/`: browser player, live context panel, timeline markers, and overlay UI.
- `data/input/`: local source video and creative assets.
- `data/fixtures/`: fictional campaigns and bids.
- `data/output/`: generated media, analysis, and decision traces.
- `docs/`: design notes.

## Run and Verify

The Python worker analyzes the MP4 and writes `analysis.json` and `transcript.json`. For browser playback, Go builds `/api/opportunities` from `analysis.json`, uses `transcript.json` for dialogue, and evaluates fictional campaigns from `campaigns.json` when the browser calls `/api/decision`.

Run `go run ./cmd/scenebid decide` if you want offline exports of the candidate opportunities and simulated auction results. The `decide` command is optional for browser playback.

Both `decide` and `serve` default to a bid floor of $2 CPM. Use the same `-floor` value on both commands when comparing offline decisions with the browser API at a custom floor.

### Generated analysis and decision files

- [`data/output/TV_Commercials_1977/analysis.json`](data/output/TV_Commercials_1977/analysis.json) is the complete analysis contract. It contains video metadata and duration, model/run information,
detected shots, transcript references, grouped analysis segments, visual
and transcript-derived categories, detected entities/products, advertiser
identification, brand-safety assessments, and candidate overlay
opportunities. This is the source input for decision generation.
- [`data/output/TV_Commercials_1977/transcript.json`](data/output/TV_Commercials_1977/transcript.json) contains timestamped dialogue that Go includes in `/api/context` alongside scene summaries from `analysis.json`.
- [`data/output/TV_Commercials_1977/opportunities.json`](data/output/TV_Commercials_1977/opportunities.json) is an offline opportunity index generated by `decide`. Each record identifies an opportunity with its
ID, segment, start/end timestamps, categories, products, and scene summary.
- [`data/output/TV_Commercials_1977/decisions.json`](data/output/TV_Commercials_1977/decisions.json) is an offline export from `decide` containing one simulated auction decision per candidate opportunity. Records include the
opportunity and segment IDs, timestamps, fill status, selected winning
campaign, CPM, advertiser, headline, destination, candidate bids, decision
reason, demo-mode status, and model-safety status.

We have 2 ways to run AI video analysis. Either:

1. Run Python worker `main.py` if you want to customize every parameter, or
2. Run Go wrapper `scenebid analyze` for convenience, when its limited options are good enough:

```bash
go test ./...
go run ./cmd/scenebid analyze \
  -video data/input/TV_Commercials_1977.mp4 \
  -start 0
```

`analysis-worker/main.py` is the full analysis interface. It accepts the video and output directory as positional arguments and fully accepts the command-line options shown below, including `--start`, `--end`, `--frames-per-shot`, and `--shot-threshold`. Environment variables like `VISION_PROVIDER`, `VISION_MODEL`, `VISION_ENDPOINT`, `VISION_API_KEY`, and `WHISPER_MODEL` are also read by the worker.

`go run ./cmd/scenebid analyze` is a Go convenience wrapper. It accepts `-video`, `-out`, `-start`, `-end`, and the optional `-at` probe-frame flag, then invokes the Python worker. It does not expose all worker options, so it cannot directly customize `--frames-per-shot`, `--shot-threshold`, `--vision-mode`, or the other worker-specific flags. The Go wrapper inherits worker environment variables, but use the direct Python command if you want to change more parameters.

The analysis worker defaults to **[Qwen3-VL 2B Instruct](https://ollama.com/library/qwen3-vl:2b-instruct)** (an open-source vision-language model) through local Ollama. With Ollama running, install the model with `ollama pull qwen3-vl:2b-instruct`.

- `VISION_PROVIDER=ollama`
- `VISION_MODEL=qwen3-vl:2b-instruct`
- `VISION_ENDPOINT=http://localhost:11434/api/chat`
- `VISION_API_KEY` is optional for Ollama.

An explicit `--vision-model` takes precedence over `VISION_MODEL`. Run `unset VISION_MODEL` to use the built-in default if your shell exports another model.

On an M4 MacBook Air with 24 GB of unified memory, both models processed the same first 60 seconds of the demo MP4 with four 15-second windows and CPU Whisper. Qwen3-VL 2B Instruct spent 22–31% less time in the vision stage across the two run orders.

| Run order | `qwen2.5vl:3b` vision | `qwen3-vl:2b-instruct` vision |
| --- | ---: | ---: |
| Qwen2.5-VL first | 83.2 s | 57.1 s |
| Qwen3-VL first | 79.0 s | 61.4 s |

For an OpenAI-compatible vision service, set the provider, model, endpoint, and API key explicitly. The worker also supports:

- `WHISPER_MODEL`, default `base`, for `faster-whisper` transcription.
- `VISION_MAX_TOKENS` is not an environment variable; use `--vision-max-tokens` when invoking the worker.
- `VISION_ENDPOINT` defaults to the Ollama endpoint above and can point to another OpenAI-compatible chat endpoint.

The Go `analyze` command invokes the worker with the selected video and analysis range. Worker configuration is read from the environment or uses the defaults above. For example, this changes the vision provider and model while leaving worker-specific flags at their defaults:

```bash
VISION_PROVIDER=openai_compatible \
VISION_MODEL=gpt-4o-mini \
VISION_ENDPOINT=https://api.openai.com/v1/chat/completions \
VISION_API_KEY=... \
go run ./cmd/scenebid analyze \
  -video data/input/TV_Commercials_1977.mp4 \
  -start 0 \
  -end 360
```

### Apple Silicon GPU setup

Run the worker with native arm64 macOS Python. SceneBid's local Ollama vision
provider uses Metal automatically when Ollama runs on macOS. Run `ollama ps`
while an analysis request is active and check the `PROCESSOR` column.
A remote vision endpoint runs inference on the remote host.

CPU is the default for `faster-whisper` transcription. On the M4 MacBook Air,
the local Whisper `base` model produced these transcription-stage timings for
the first 60 seconds of `TV_Commercials_1977.mp4`:

| Run order | CPU (INT8) | MPS (FP32) |
| --- | ---: | ---: |
| CPU first | 4.9 s | 6.2 s |
| MPS first | 4.3 s | 4.4 s |

CPU INT8 was slightly faster in one order and 1.3 seconds faster in the other.
That makes CPU the better default for this clip and model. These measurements
compare SceneBid's device and precision settings together. The timing comes
from the worker's transcription stage and includes model loading and audio
extraction. Ollama vision runs independently on Metal, so total analysis time
also reflects changes in vision inference time.

To also run Whisper transcription on Metal, use an arm64 CTranslate2 build
with MPS support (verified with CTranslate2 4.9.0). From the repository root:

```sh
analysis-worker/.venv/bin/python -c 'import platform, ctranslate2 as c; print(platform.machine(), c.__version__, c.get_supported_compute_types("mps"))'
WHISPER_MODEL=analysis-worker/models/faster-whisper-base \
analysis-worker/.venv/bin/python analysis-worker/main.py \
  data/input/TV_Commercials_1977.mp4 /tmp/scenebid-mps \
  --end 60 --whisper-device mps
```

Use `WHISPER_DEVICE=mps` for the Go launcher, with the worker's virtualenv on
`PATH`. The MPS backend is experimental and SceneBid uses float32 with it.
Compare the logged transcription time with `--whisper-device cpu` using the
same clip and model and a separate output directory without `--resume`.
Shot detection and FFmpeg frame extraction are separate from model inference.

### Analysis worker command and parameters

The committed demo analysis used `qwen3-vl:2b-instruct` for the first six minutes in 15-second windows. A window can cross a commercial boundary. The following command reproduces that model configuration:

```bash
VISION_PROVIDER=ollama \
VISION_MODEL=qwen3-vl:2b-instruct \
WHISPER_MODEL=analysis-worker/models/faster-whisper-base \
analysis-worker/.venv/bin/python analysis-worker/main.py \
  data/input/TV_Commercials_1977.mp4 \
  data/output/TV_Commercials_1977 \
  --start 0 \
  --end 360 \
  --frames-per-shot 2 \
  --shot-threshold 27
```

Command-line parameters accepted by `analysis-worker/main.py`:

- `video`: path to input MP4 video file.
- `output_dir`: path for `analysis.json`, `transcript.json`, extracted frames, and checkpoint data.
- `--start`: starts analyzing video from this time (seconds). `0` starts at the beginning.
- `--end`: analyzes video up to this time (seconds). `360` analyzes the first six minutes. If omitted, analyzes the full video.
- `--shot-threshold`: scene-change sensitivity used by shot detection. Default = `27`, which my demo used.
- `--frames-per-shot`: number of frames sampled from each detected shot. Default = `2`, which my demo used.
- `--vision-max-tokens`: maximum tokens requested for each vision response. Default = `512`.
- `--vision-mode`: vision grouping mode, either `window` or `shot`. Default = `window`, which my demo used.
- `--window-sec`: duration of each fixed analysis window when using window mode. Default = `15.0` seconds.
- `--vision-timeout`: per-request vision client timeout (seconds). Default = `180`.
- `--resume`: **If video AI analysis crashes, run same** `main.py` **command again with** `--resume`**. This continues analysis from a compatible checkpoint, from time where video crashed.** It does not restart analysis from start of video.
- `--whisper-device`: transcription device, `cpu` (default) or `mps`. Can also be set via `WHISPER_DEVICE`.
- `--whisper-model`: `faster-whisper` model name or local model directory. Default = `base`, but the demo used the downloaded local directory `analysis-worker/models/faster-whisper-base` from Hugging Face.
- `--vision-provider`: vision backend. Default = `ollama`.
- `--vision-model`: vision model name. Defaults to `VISION_MODEL` when set, or `qwen3-vl:2b-instruct`.
- `--vision-endpoint`: chat endpoint for selected vision provider. Ollama default = `http://localhost:11434/api/chat`.
- `--api-key`: optional vision API key, read by default from `VISION_API_KEY`.

The demo downloaded the `faster-whisper-base` model [from Hugging Face](https://huggingface.co/Systran/faster-whisper-base) and passed its local directory through `WHISPER_MODEL`. The name `base` alone did not work with the installed Python transcription libraries, so using the downloaded local model directory made model resolution explicit and reproducible. Install Python dependencies from `analysis-worker/requirements.txt` inside `analysis-worker/.venv` before running the command.

To run the completed six-minute analysis in the browser without re-running AI analysis:

```bash
go test ./...
go run ./cmd/scenebid serve
open http://localhost:8080
```

The demo serves the locally generated HLS playlist with `.ts` segments when `data/output/TV_Commercials_1977/hls/index.m3u8` exists. To generate HLS assets separately from the local MP4, run:

```bash
mkdir -p data/output/TV_Commercials_1977/hls
ffmpeg -i data/input/TV_Commercials_1977.mp4 \
  -c:v copy -c:a aac -f hls -hls_time 6 -hls_playlist_type vod \
  -hls_segment_filename data/output/TV_Commercials_1977/hls/segment_%05d.ts \
  data/output/TV_Commercials_1977/hls/index.m3u8
```

The overlay and live context panel are rendered client-side. Playback-time Go APIs provide ad decisions and combined transcript/analysis context. Campaigns, bids, logo URLs, and destination links are fictional; this is not SSAI, OpenRTB, or a production auction.

Campaign fixtures support these key fields:

- `target_categories`: categories eligible for contextual matching.
- `bid_cpm_usd`: simulated CPM bid.
- `destination_url`: fictional click-through destination.
- `logo_url`: image displayed to the left of the active overlay ad.

The server also exposes `/api/opportunities`, `/api/decision?time=...`, and `/api/context` for the browser demo.

`analyze` runs `analysis-worker/main.py`. The worker detects shots and transcribes the audio. In the default window mode, it sends representative frames and overlapping transcript excerpts for each fixed analysis window to the vision model. A timing rule proposes a candidate overlay near the midpoint of each window. Use `-end -1` to analyze the full video, or invoke the worker directly for all options. A provider or model failure exits nonzero.

Install Python dependencies from `analysis-worker/requirements.txt` and ensure `ffmpeg` is on PATH. The OpenAI-compatible provider accepts `VISION_ENDPOINT` and `VISION_API_KEY`; Ollama uses `VISION_PROVIDER=ollama`, `VISION_ENDPOINT=http://localhost:11434/api/chat`, and a vision model.

## MVP Limitations

- Model outputs can be inaccurate; detected objects, brands, and safety assessments require validation.
- The input is a compilation of commercials, not a normal TV episode.
- Campaigns, bids, and demand-side participants are fictional.
- An overlay is rendered by the browser; this does not itself demonstrate server-side ad insertion.
- The project is not a production ad server or a claim of OpenRTB compliance.
- Source video and generated media should stay out of the repository.
- Verify usage and redistribution rights for video and creative assets.

## Ad Tech Terms

- **Publisher / supply:** The party providing an advertising opportunity.
- **Advertiser / demand:** The buyer seeking to show an advertisement.
- **[SSP](https://advertising.amazon.com/library/guides/supply-side-platform):** A platform representing or enabling publisher-side supply.
- **[DSP](https://advertising.amazon.com/library/guides/demand-side-platform):** A platform that evaluates opportunities for advertisers.
- **CPM:** The price per 1,000 impressions.
- **Bid floor:** The minimum eligible bid for an opportunity.
- **[OpenRTB](https://bidscube.com/blog/what-is-openrtb-and-how-does-it-power-programmatic-advertising/):** Protocol used to exchange programmatic ad bid requests and responses.
- **[VAST](https://developers.broadpeak.io/docs/the-vast-protocol):** A standard for describing video ad creatives and tracking.
- **[SSAI](https://bitmovin.com/blog/ssai-server-side-ad-insertion/):** Server-side ad insertion.
- **Impression:** A measured ad-display event, distinct from selecting an ad.

## Scaling SceneBid: VOD and live linear TV

The SceneBid demo analyzes one local video and serves a small set of simulated campaigns. But these diagrams below show proposed publisher integrations to scale SceneBid on AWS. Capacity figures below are design assumptions.

In this proposal, the publisher controls playback and final video pod selection. The diagrams combine the publisher’s ad server and SSAI in one box. The ad server selects and orders the ads, and SSAI prepares and stitches the pod into the HLS manifest.

1. Publisher players (through SDKs) may call our Go ad decisioning service to get contextual ad overlay opportunities/ad decisions to show in their players.
2. The publisher’s ad server requests contextual video ad candidates from Go for preset VOD cue points or SCTE-35-signaled live breaks. It combines the candidates with direct campaigns and other demand before handing the final pod to SSAI.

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

1. **Ingest the video.** A publisher uploads an MP4 or gives an MRSS feed, which has links to MP4 files for movies and TV episodes. We store each video in S3. For example, a revised edit of a cooking episode becomes `pasta42/v3`. An S3 event goes through EventBridge to SQS, where the job can wait if a publisher uploads many titles at once. [Amazon S3](https://aws.amazon.com/s3/) · [Amazon SQS](https://aws.amazon.com/sqs/)
2. **Extract the evidence.** Step Functions coordinates the stages. AWS Batch starts CPU jobs as ECS tasks on EC2. Those jobs use FFmpeg to inspect the file, find shot changes, and extract audio and representative frames. [AWS Step Functions](https://aws.amazon.com/step-functions/) · [AWS Batch](https://docs.aws.amazon.com/batch/latest/userguide/what-is-batch.html) · [FFmpeg](https://www.ffmpeg.org/about.html)
3. **Run the models.** AWS Batch starts GPU tasks to transcribe audio and analyze sampled frames. For example, the transcript says “add the pasta,” and a frame shows a frying pan. After a task writes a chunk’s timestamped results to S3, the workflow records the chunk as complete. That record is a **checkpoint**. If chunk 18 fails, the workflow retries it and reuses the results from chunks 1–17.
4. **Publish the finished version.** Validate the time ranges and required fields before publishing. Keep the source media, transcripts, frames, and versioned results in S3. Store searchable scene rows, model versions, and publication status in Aurora PostgreSQL. Cache frequently read scene rows in Redis so repeated requests for `pasta42/v3` can reuse the same lookup. [Aurora PostgreSQL](https://aws.amazon.com/rds/aurora/) · [ElastiCache for Redis](https://aws.amazon.com/elasticache/)

**Where analysis costs come from**

Sample frames at useful points, such as shot changes, and transcribe each version once. Start with cheaper checks for objects, logos, or on-screen text. Send ambiguous or safety-sensitive scenes to a larger model. Cache results using the media, frame, model, and prompt versions. Track the evidence and confidence alongside GPU time, model tokens, and cost.

AWS Batch is the starting point for offline jobs. Compare managed inference with self-hosted models using measured throughput and cost. Consider a dedicated GPU pool on EKS when sustained load or custom scheduling justifies running it. Add a search engine or vector index if the product needs similarity search. [Amazon Bedrock](https://aws.amazon.com/bedrock/) · [SageMaker asynchronous inference](https://aws.amazon.com/sagemaker/ai/) · [Amazon EKS](https://aws.amazon.com/eks/)

**How publishers use the scene index**

| Caller         | Example request                                                                      | What the publisher does with the result                                         |
| -------------- | ------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------- |
| Player SDK     | Ask for an overlay at 12:10 in `pasta42/v3`.                                         | Show the selected overlay while the pasta scene is still playing.               |
| Publisher ad server/SSAI | Ask for candidates for the preset cue point at 12:30 in the same asset version. | The ad server builds the final pod, and SSAI stitches it into HLS. |

Go looks up the scene on the exact asset version. For a video break, it decides which context is relevant and shareable, which approved partners to call, when to stop waiting, and which bids meet the requested format, duration, floor, and policy. It returns eligible candidates or no-bid by the publisher’s deadline. For overlays, Go can return an overlay decision or no-fill. Run Go behind a load balancer so requests can scale independently of offline analysis. [CTV bid flow](#openrtb-bid-flow-for-ctv)

**Playback measurement.** Publish impression, completion, click, and error events to Kafka. Flink groups them for reporting and writes the results to S3. For example, if a viewer leaves after the first ad, the second ad can be selected without producing a playback event. Retain distinct decision and playback records, count duplicate events once, and allow late reports to update totals. [Apache Kafka](https://kafka.apache.org/intro/) · [Apache Flink](https://flink.apache.org/)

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

Analyze each feed once and reuse the results across its viewers. In the proposed AWS deployment, one CPU-based ECS service handles polling and decoding. Two separate ECS services on GPU-backed EC2 keep the speech and vision models loaded. They can scale independently. If vision falls behind while speech is on time, add vision capacity. A smaller CPU speech model is also an option if it meets the deadline. [AWS ECS GPU task definitions](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/ecs-gpu.html)

| Step | Example input → output |
|---|---|
| **Poll and fetch** | The cooking channel’s rolling HLS playlist → new `segment_104.ts` and its timeline metadata. Track which segments have already been fetched and detect discontinuities or feed restarts. |
| **Decode and map time** | Segment bytes and timing information → audio and sampled frames tagged with source content time. FFmpeg handles the media extraction. |
| **Speech-to-text** | The segment’s audio → “Add the pasta to the pan,” with start and end times. |
| **Vision inference** | Sampled frames → `pasta`, `frying pan`, and `stovetop`, with the times those items were visible. |
| **Kafka, Flink, and Redis** | Separate speech and vision observations → a timed scene record in Redis, such as `20:15:00–20:15:06 UTC`, tagged `pasta` and `cookware`. |

The CPU task sends audio and frames to both models in parallel. It publishes each completed result to Kafka, keyed by feed. If vision times out, speech can still reach Kafka with vision marked missing. Flink aligns results by source time, even when they arrive out of order. It publishes recent context to Redis. If Flink restarts, it can replay the completed observations without rerunning the models. An initial deployment can use a worker and write context directly to Redis.

**How publishers use live context**

- **Overlays.** The player SDK sends the channel and source content position for the scene on screen. A viewer watching ten minutes behind still requests the timestamp of the cooking scene they’re seeing. Before displaying a prefetched overlay, the player checks that the viewer is still within its valid window. A seek or a scene change may require a fresh decision.
- **Video breaks.** Publisher SSAI detects an SCTE-35 cue and maps it to the source timeline. The publisher’s ad server requests candidates using the break position, duration, and deadline. For a break at `20:15:30 UTC`, Go can use the latest eligible pre-break context. The publisher’s ad server builds the final pod, and SSAI stitches it into the HLS playlist.
- **Shared context, individual decisions.** Both calls can read the same scene tags, timestamps, and safety signals. Go and its demand partners still apply the publisher’s rules and any permitted audience signals. For example, one viewer may already have reached a campaign’s frequency cap.

**Reusing analysis for scheduled reruns**

A FAST channel may air an episode we’ve already analyzed. If the publisher can map the channel’s source time to the exact asset version and offset, reuse the VOD scene index. Run live inference for new segments, live inserts, or content we can’t safely match. [VOD analysis design](#vod-analyze-once-serve-many-viewers)

**Meeting the live deadline**

For an overlay, measure how much time passes between the source segment becoming available and the viewer reaching the intended scene. Analysis, decisioning, and loading the overlay all have to fit in that time. For a video break, work backward from when publisher SSAI must publish the playlist. Leave time to look up context, get bids, and prepare playable ad media.

In one demo run, `qwen3-vl:2b-instruct` took about 15 seconds of vision inference for each 15 seconds of video. At that rate a serial worker has almost no time left for downloading, decoding, or variation between scenes. Benchmark smaller models, frame sampling, batching, and parallel workers at the target rate. If a model fails or context arrives too late, use a publisher-approved generic ad or return no-fill so playback can continue.

### Follow one cooking scene through the whole system

Let's walk through an example. A viewer watches a live cooking TV channel. A chef starts making pasta in a pan. Our system analyzes that scene once, then uses the resulting context for both an overlay ad and for an upcoming ad break.

**Show cooking overlay ad during a scene**

At a specific channel content time, our analysis worker examines sampled video frames/audio from the publisher's HLS feed. It IDs signals like **cooking, pasta, and cookware**.

We store those context signals with channel ID and content-time interval. That lets the decision service get the right scene later, even if viewers watch the channel at different time delays. We ID an ad opportunity during a cooking scene.

The publisher’s player SDK gets that ad opportunity and requests an ad decision. The decision service gets the matching context and asks programmatic demand (SSP/DSP) for an eligible overlay ad.

If a cookware ad is picked and the viewer is still watching a related scene, the publisher’s player shows the ad as that scene plays.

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

This diagram combines opportunity retrieval with ad decisioning. The player SDK could make two API calls for these.

**Fill SCTE-35 ad break**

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

The publisher’s ad server requests candidates using the agreed pre-break context. If that context is unavailable, Go follows the agreed fallback policy and returns eligible candidates or no-bid by the deadline.

The publisher’s ad server combines candidates with its other demand and selects the final pod. SSAI stitches it into the viewer’s playback manifest. Playback reporting measures which ads viewers actually saw.

### OpenRTB bid flow for CTV

The blue bid request and bid response arrows in the VOD and live TV architecture diagrams above show the exchange between "Go ad decisioning" and "SSP/DSP demand." [IAB Tech Lab OpenRTB 2.6 specification](https://github.com/InteractiveAdvertisingBureau/openrtb2.x/blob/main/2.6.md)

![OpenRTB Reference Model - Request Sequence](img/openrtb_request_sequence.png)

![BidsCube illustration of a bid request flowing from the seller through an SSP to DSPs, with bids returning for an auction](img/openrtb_transaction_flow.png)

- **Identify the video ad break.** The publisher identifies a VOD cue point or an SCTE-35-signaled live break and requests candidates from Go.
- **Send the bid request.** Go ad decisioning sends the video opportunity and relevant content context to the supply-side platform (SSP). The SSP offers the publisher's inventory to eligible demand-side platforms (DSPs).
- **Bid or pass.** A DSP checks campaign targeting, pacing, frequency caps, and whether its creative fits. If it bids, it returns a CPM and creative details before the bid deadline.
- **Evaluate demand.** The SSP runs its auction under its own rules and returns bids or auction results. Go checks which responses meet the publisher’s request and returns eligible candidates or no-bid in time. The publisher-to-Go API can use an agreed internal format, with OpenRTB on supported demand connections.
- **Build and stitch the final pod.** The publisher’s ad server combines those candidates with direct campaigns and other demand. It applies break-wide rules such as total duration and competitive separation, then sends the ordered pod to SSAI for stitching.
- **Measure playback.** Track auction wins separately from playback and billable events. A winning ad later in the pod may never play if the viewer leaves during the break.

[BidsCube transaction overview and illustrations](https://bidscube.com/blog/what-is-openrtb-and-how-does-it-power-programmatic-advertising/)

![BidsCube illustration of common OpenRTB bid request fields](img/openrtb_bid_request.png)

#### [Bid Request](https://rtblint.org/docs/openrtb/bid-request/)

A cooking show offers a 120-second ad pod for up to four 15–30 second ads. The open-auction floor is $12.50 CPM, and an eligible private marketplace deal has an $18.00 CPM floor. Bids are due in 300 ms. [Full sample CTV pod request](https://rtblint.org/docs/openrtb-examples/ctv-pod-bid-request/)

- `id` identifies the request, and `tmax` sets the bid deadline in milliseconds.
- `imp` lists the opportunities. Each `imp.id` identifies an opportunity, and `imp.bidfloor` sets its minimum CPM. A private deal can set its own floor in `imp.pmp.deals`.
- `imp.video` lists accepted media types and creative protocols, allowed ad durations, and pod limits. `poddur` is the available time in seconds, and `maxseq` is the maximum number of ads.
- `app.content` identifies the program and carries the analyzed scene’s topic. Here, `cat` contains Cooking (`216`) from IAB Content Taxonomy 3.1 (`cattax: 9`). The keywords describe what is visible in the scene. The optional `ext.scenebid.scene_id` is an example of a field that partners would agree to support. `device` identifies the playback environment. [IAB Content Taxonomy 3.1](https://github.com/InteractiveAdvertisingBureau/Taxonomies/blob/main/Content%20Taxonomies/Content%20Taxonomy%203.1.tsv)

```json
{
  "id": "9d2f3a7e-ctv-pod",
  "tmax": 300,
  "app": {
    "bundle": "com.streambox.tv",
    "content": {
      "title": "Chef's Table",
      "cat": ["216"],
      "cattax": 9,
      "keywords": "cooking,cast-iron skillet,searing vegetables",
      "ext": { "scenebid": { "scene_id": "ep-2201-scene-14" } }
    }
  },
  "device": { "devicetype": 3 },
  "imp": [
    {
      "id": "1",
      "bidfloor": 12.5,
      "video": {
        "mimes": ["video/mp4"],
        "protocols": [14],
        "minduration": 15,
        "maxduration": 30,
        "poddur": 120,
        "maxseq": 4
      },
      "pmp": { "deals": [{ "id": "deal-777", "bidfloor": 18 }] }
    }
  ]
}
```

#### [Bid Response](https://rtblint.org/docs/openrtb/bid-response/)

A DSP uses the cooking scene to choose a 30-second meal-kit ad and bids $21.50 CPM for `deal-777`, above the $18.00 deal floor.

- The response `id` matches the request, and `seatbid` groups bids by buyer seat.
- Each bid has its own `id`. Its `impid` matches the opportunity, `price` gives the offered CPM, and `dealid` identifies the deal when applicable.
- The bid’s `cat` and `cattax` describe the advertised product. Here, Meal Kits (`1201`) uses IAB Ad Product Taxonomy 2.0 (`cattax: 8`). `adomain` identifies the advertiser for seller checks. [IAB Ad Product Taxonomy 2.0](https://github.com/InteractiveAdvertisingBureau/Taxonomies/blob/main/Ad%20Product%20Taxonomies/Ad%20Product%20Taxonomy%202.0.tsv)
- `protocol: 14` matches the requested VAST 4.2 Wrapper. `dur` gives the ad length in seconds. `adm` can carry VAST XML that tells SSAI where to get the video creative.

```json
{
  "id": "9d2f3a7e-ctv-pod",
  "seatbid": [
    {
      "seat": "seat-meal-kit-dsp",
      "bid": [
        {
          "id": "bid-9901-30s",
          "impid": "1",
          "price": 21.5,
          "dealid": "deal-777",
          "dur": 30,
          "protocol": 14,
          "adomain": ["meal-kits.example"],
          "cat": ["1201"],
          "cattax": 8,
          "adm": "<VAST version='4.2'><Ad id=\"meal-kit-5510\"><Wrapper><AdSystem>ExampleDSP</AdSystem><VASTAdTagURI>https://ads.example.com/vast/5510</VASTAdTagURI><Impression>https://ads.example.com/impression/5510</Impression><Creatives><Creative><Linear><TrackingEvents><Tracking event=\"start\">https://ads.example.com/track/5510/start</Tracking><Tracking event=\"complete\">https://ads.example.com/track/5510/complete</Tracking></TrackingEvents></Linear></Creative></Creatives></Wrapper></Ad></VAST>"
        }
      ]
    }
  ]
}
```

#### [VAST Response](https://developers.broadpeak.io/docs/the-vast-protocol)

The VAST 4.2 Wrapper in `adm` points to a second VAST document at `VASTAdTagURI`. The destination serves the InLine ad with the actual media URLs. This example shows one 30-second meal-kit ad with a high-quality `Mezzanine` source, two ready-to-play MP4 renditions, and an optional companion image. The publisher’s SSAI workflow or its designated transcoder can use the mezzanine to produce renditions that match the stream. The `Impression` and `TrackingEvents` URLs are measurement beacons. The player or SSAI workflow calls them according to the integration as playback reaches each event. All URLs are placeholders. [IAB Tech Lab VAST 4.2 schema](https://github.com/InteractiveAdvertisingBureau/vast/blob/master/vast_4.2.xsd)

```xml
<VAST version="4.2">
  <Ad id="meal-kit-5510">
    <InLine>
      <AdSystem>ExampleDSP</AdSystem>
      <AdTitle>Weeknight Meal Kit</AdTitle>
      <Impression>https://ads.example.com/impression/5510/inline</Impression>
      <Creatives>
        <Creative id="meal-kit-30s">
          <Linear>
            <TrackingEvents>
              <Tracking event="start"><![CDATA[https://ads.example.com/track/5510/inline/start]]></Tracking>
              <Tracking event="firstQuartile"><![CDATA[https://ads.example.com/track/5510/inline/firstQuartile]]></Tracking>
              <Tracking event="midpoint"><![CDATA[https://ads.example.com/track/5510/inline/midpoint]]></Tracking>
              <Tracking event="thirdQuartile"><![CDATA[https://ads.example.com/track/5510/inline/thirdQuartile]]></Tracking>
              <Tracking event="complete"><![CDATA[https://ads.example.com/track/5510/inline/complete]]></Tracking>
            </TrackingEvents>
            <Duration>00:00:30</Duration>
            <MediaFiles>
              <MediaFile delivery="progressive" type="video/mp4" width="1920" height="1080" bitrate="6000">
                https://cdn.example.com/ads/meal-kit-30s-1080p.mp4
              </MediaFile>
              <MediaFile delivery="progressive" type="video/mp4" width="1280" height="720" bitrate="3000">
                https://cdn.example.com/ads/meal-kit-30s-720p.mp4
              </MediaFile>
              <Mezzanine delivery="progressive" type="video/mp4" width="1920" height="1080">
                <![CDATA[https://cdn.example.com/ads/meal-kit-30s-master.mp4]]>
              </Mezzanine>
            </MediaFiles>
          </Linear>
        </Creative>
        <Creative id="meal-kit-companion">
          <CompanionAds>
            <Companion width="300" height="250">
              <StaticResource creativeType="image/png">https://cdn.example.com/ads/meal-kit-companion.png</StaticResource>
            </Companion>
          </CompanionAds>
        </Creative>
      </Creatives>
    </InLine>
  </Ad>
</VAST>
```

**Pacing and frequency capping**

- **Pacing spreads a campaign’s budget or impression goal over time.** Suppose a cookware campaign has a $700 budget for seven days. An even plan averages $100 per day. If it spends $160 on day one, the DSP can bid on fewer eligible opportunities to bring spending back toward the plan.
- **Frequency capping limits how often the same viewer or household sees a campaign.** With a cap of three impressions per day, a DSP can pass on the next opportunity once it has counted three eligible impressions for that household. The cap applies where the DSP can identify the household and has permission to use that information.
- **Publishers can also set rules for a single break.** For example, a publisher or SSP can stop the same creative from appearing twice in one ad pod. A cap across devices or publishers depends on which exposures the party enforcing it can recognize and measure.

#### Programmatic Ad Buying Models

The four models differ in who can buy, how ad price is set, and if the publisher reserves inventory.

![BidsCube comparison of programmatic buying models, from broad buyer access to reserved inventory](img/programmatic_buying_models.png)

| Buying model                  | Who can buy                                                                                               | How price is set                                                                                                                               | Inventory commitment                                                                                         |
| ----------------------------- | --------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------ |
| **Programmatic Guaranteed**   | Buyer and publisher negotiate directly. For brand campaigns that need guaranteed inventory.               | Fixed price (CPM) agreed in advance. Highest price.                                                                                            | Publisher reserves inventory and parties commit to an agreed volume and delivery terms. Exclusive inventory. |
| **Preferred Deal**            | 1 preferred buyer gets preferential access and can say yes or no to eligible impressions. Premium access. | Fixed price (CPM) agreed in advance. If preferred buyer says no, publisher can offer opportunity to other buyers, through PMP or open auction. | No reserved inventory or guaranteed volume. Exclusive inventory.                                             |
| **Private Marketplace (PMP)** | Invited buyers compete in a private auction. Priority access.                                             | Dynamic auction pricing, based on deal’s floor and rules                                                                                       | No reserved inventory or guaranteed volume in this private auction. Exclusive inventory.                     |
| **Open Exchange**             | A broad pool of buyers competes in open auction                                                           | Dynamic auction pricing, based on seller’s floor and rules                                                                                     | No reserved inventory or guaranteed volume. Open exchange inventory.                                         |

In cooking channel bid request above, invited buyers can bid under the PMP deal ID with an **$18 CPM floor price**. The open-auction floor for that same request is **$12.50 CPM**. [StackAdapt on programmatic guaranteed and other buying models](https://www.stackadapt.com/resources/blog/programmatic-guaranteed) · [BidsCube comparison and illustration](https://bidscube.com/blog/what-is-a-private-marketplace-pmp-and-how-does-it-work/)

#### Capacity and tradeoffs

**Recommended rollout.**

1. Start with S3, SQS, Step Functions, AWS Batch, S3 artifacts, PostgreSQL, and the stateless Go API.
2. Separate CPU and GPU queues, add checkpointed retries, batch inference, content-hash caching, and dashboards for queue depth and GPU utilization.
3. Add Bedrock or SageMaker where managed inference is cheaper or easier than self-hosting.
4. Consider EKS and a persistent model server such as vLLM only after measured workload justifies GPU-pool and scheduling complexity.

Track these metrics before choosing a more complex platform:

- GPU-seconds and model requests per video-minute.
- Input/output tokens and total analysis cost per video-hour.
- Queue wait time, end-to-end analysis latency, and retry rate.
- GPU utilization, cache hit rate, and percentage of segments escalated to a larger model.
- Annotation confidence, review rate, and false-positive/false-negative rates for products, brands, and safety.
- **VOD throughput:** As an example, 5,000 videos/day averaging 30 minutes is 150,000 video-minutes/day. Required worker capacity depends on measured model throughput, input length, GPU utilization, retries, and peak ingest rate—not just the number of files.
- **Viewer scale:** Millions of viewers **per day** does not specify concurrent viewers or requests per second. Size and load-test decisioning, Redis, event ingestion, and partner connections for peak concurrency and ad opportunities per session. Cache shared context; keep viewer-specific decisions and identity separate.
- **Quality and cost:** Sampling fewer frames and using smaller models reduce inference cost but can miss brief products or unsafe moments. Evaluate accuracy against reviewed examples and retain evidence and model versions.
- **Operational complexity:** Kafka, Flink, and Kubernetes add operational work. Start with managed services or simpler queues where sufficient, then introduce the extra components when measured scale or streaming requirements justify them.
