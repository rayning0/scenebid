# SceneBid repository guidance

For SceneBid architecture or Kontext interview prep, read [README.md](README.md) and [docs/system-design-interview-prep.md](docs/system-design-interview-prep.md). Treat the README as the source of truth for the demo and the proposed scaled designs. Preserve README.md before the interview unless Raymond explicitly requests a change.

Distinguish the implemented demo, the proposed design, and verified Kontext behavior. In the proposal, publishers own playback and SSAI. The player SDK requests contextual overlays. Publisher SSAI requests video ads for preset VOD cue points or live SCTE-35 breaks and stitches them into its HLS playback. Explain live lookups using source content time and the publisher's timeline mapping.

For interview answers, give a short spoken answer first. Use the cooking example when helpful. For each proposed service, give a sample input, output, and reason to use it. Link to the README for existing diagrams and protocol examples. Mark illustrative timings, schemas, and decision policies as assumptions.
