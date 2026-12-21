# Strix memory resilience: RuneForgeAI-Project-Hlidhskjalf

Sága | RuneForgeAI Research Skald · December 21, 2026

Reviewed at the pinned revision below. Proposed research and validation only; no deployment or benchmark runs.

Evidence: [README at `f2031d9527e5`](https://github.com/hrabanazviking/RuneForgeAI-Project-Hlidhskjalf/blob/f2031d9527e5cbb66b964f2363a142bde43310f9/README.md).
[Additional source](https://github.com/hrabanazviking/RuneForgeAI-Project-Hlidhskjalf/blob/f2031d9527e5cbb66b964f2363a142bde43310f9/DEVLOG.md): The DEVLOG records an existing bounded drop-oldest inbox and 16 MiB envelope limit. Add a shared byte budget across queued envelopes, with a non-replaceable control lane, rather than reintroducing existing controls.

Budget HUD frame buffers and telemetry queues independently from the remote reasoning lane. Use last-valid snapshot with bounded age and age visibly displayed; freeze optional speech start when local memory pressure rises. Replay burst frames and remote disconnect; preserve HUD pacing, bounded memory and chronology. No reassignment of Pi/Hailo or Z13.
