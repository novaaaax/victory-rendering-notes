# VIctory rendering notes

Independent rendering tests for [VIctory-NVIDIA](https://github.com/trustno1-coder/VIctory-NVIDIA). Each entry identifies the scene or workload, the change under test, and what another tester can verify.

## Parole-office eye reflections

Replay the parole-office close-up where Lucia says “He’s got a record.” On an RTX 5090 with a release build based on `a4d05e7f`, both irises appeared white or pink. Replaying the same save with `VICTORY_AMBIENT_SPECULAR=1` restored dark irises with small catchlights. A bright diagonal patch on her cheek persisted. The opening boat scene also retained blown-out highlights.

Both runs used the Series X profile, 4K output, a 30 FPS cap, `VICTORY_AMBIENT=0.8`, and `VICTORY_AMBIENT_AIR=1.5`. DLSS and frame generation were off. The build included local input and frame-timing changes.

| Scene and capture | Specular unset | Specular enabled |
| --- | ---: | ---: |
| Boat, stationary “Collect the package,” 60 s PresentMon | 29.98 FPS / 40.02 ms p95 | 30.00 FPS / 39.82 ms p95 |
| Interview, RTSS | 29.99 FPS / 34.15 ms p95 | 29.94 FPS / 35.83 ms p95 |

These are single paired runs under a frame cap. Windows HDR was enabled, and window captures were 8-bit. The outdoor highlight investigation needs measurements from inside the renderer. [Upstream report and reproduction details](https://github.com/trustno1-coder/VIctory-NVIDIA/issues/163#issuecomment-7242822569)

## Ambient lighting gather benchmark

A prototype assigned 32 GPU threads to each lighting probe and combined their partial results in shared memory. On the RTX 5090, median GPU time per gather fell from **0.4470 ms to 0.0807 ms** across 15 interleaved repetitions using the same FXC compiler. All 172,800 tested output channels passed the comparison. The largest absolute difference from baseline was 0.0000151. Whole-game frame-time impact remains unmeasured.
