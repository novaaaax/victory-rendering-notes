# VIctory rendering notes

Independent rendering tests for [VIctory-NVIDIA](https://github.com/trustno1-coder/VIctory-NVIDIA). Each entry identifies the scene or workload, the change under test, and what another tester can verify.

## Parole-office eye reflections

Replay the parole-office close-up where Lucia says “He’s got a record.” On an RTX 5090 with a release build based on `a4d05e7f`, both irises appeared white or pink. Replaying the same save with `VICTORY_AMBIENT_SPECULAR=1` restored dark irises with small catchlights. A bright diagonal patch on her cheek persisted. The opening boat scene also appeared blown out in the 8-bit Windows captures.

Both runs used the Series X profile, 4K output, a 30 FPS cap, `VICTORY_AMBIENT=0.8`, and `VICTORY_AMBIENT_AIR=1.5`. DLSS and frame generation were off. The build included local input and frame-timing changes.

| Scene and capture | Specular unset | Specular enabled |
| --- | ---: | ---: |
| Boat, stationary “Collect the package,” 60 s PresentMon | 29.98 FPS / 40.02 ms p95 | 30.00 FPS / 39.82 ms p95 |
| Interview, RTSS | 29.99 FPS / 34.15 ms p95 | 29.94 FPS / 35.83 ms p95 |

These are single paired runs under a frame cap. Windows HDR was enabled, and window captures were 8-bit. Native boat measurements follow below. [Upstream report and reproduction details](https://github.com/trustno1-coder/VIctory-NVIDIA/issues/163#issuecomment-7242822569)

### Eye brightness and timing in both orders

We matched frames on the same subtitle and measured approximate eye regions in frames scaled to 960×540. In display code values (0–255, luma-weighted), the 95th-percentile brightness of the two eyes was 228 and 143 with the specular estimate unset, and 39 and 36 with `VICTORY_AMBIENT_SPECULAR=1`. Pixels at 100 or above fell from 28% and 12% to none. This is a local brightness comparison, not a check of console fidelity.

We timed a fixed 60-second window around the line with PresentMon app-frame intervals, in both orders and with the settings above:

The first pair is the same two runs as the RTSS row above, measured over a different 60-second interval; these PresentMon windows are aligned to the subtitle.

| Order | Specular unset | Specular enabled |
| --- | ---: | ---: |
| Unset, then enabled | 1,801 frames / 34.048 ms p95 | 1,800 frames / 35.206 ms p95 |
| Enabled, then unset | 1,801 frames / 33.927 ms p95 | 1,743 frames / 34.611 ms p95 |

In the reversed pair, the enabled run presented 242 frames in its first 10 seconds, against 301 unset, and then 1,501 against 1,500 over the remaining 50 seconds. The cause of that early slowdown is unknown. Two pairs at a 30 FPS cap do not show whether the estimate costs frame time. Until that early slowdown is explained, we keep the specular estimate opt-in.

## Boat highlights before Windows presentation

On the Series X profile with Windows HDR enabled, a paired capture at the “Collect the package” bridge view shows cloud outlines and individual reflections in the native 4K image. The emulator’s scene and backbuffer contained identical RGB values in all three sampled regions. Both buffers were `R8G8B8A8_UNORM`. The nearby 8-bit Windows screenshot clipped much more of the image.

| Region | Native game frame | Windows capture |
| --- | ---: | ---: |
| Sky above bridge | 0.03% | 89.13% |
| Sunlit water to the right of the boat | 1.29% | 52.58% |
| Shaded water to the left | 0.00% | 0.00% |

Values are the fraction of pixels with all three RGB codes at least 250/255, measured at the original resolution. The game buffers came from the same presented frame. The Windows image was acquired separately at the same camera, so moving water can differ. These measurements locate the large loss of detail in the window capture; they do not establish what a particular display shows or console parity. A raw game frame is a better reference for tuning this scene.

## Ambient lighting gather benchmark

A prototype assigned 32 GPU threads to each lighting probe and combined their partial results in shared memory. On the RTX 5090, median GPU time per gather fell from **0.4470 ms to 0.0807 ms** across 15 interleaved repetitions using the same FXC compiler. All 172,800 tested output channels passed the comparison. The largest absolute difference from baseline was 0.0000151. The first in-game timing comparison follows.

### In-game check at the boat stern

We then ran the game with that 32-thread gather off and on, using a local switch in our build. The switch changes only how the ambient stand-in's gather step is computed. It is separate from `VICTORY_AMBIENT_SPECULAR`, which was the same in both runs. Both runs used the same binary, settings, save snapshot and a copy of the same shader-cache seed. The scene was the stationary stern-to-bridge start of the boat scene, with the Series X profile, 4K output, DLSS and frame generation off, and a 30 FPS cap. Each mode had one 60-second PresentMon capture with the game in the foreground throughout.

| 60 s, one run per mode | Gather off | Gather on |
| --- | ---: | ---: |
| Frames presented | 1,801 | 1,801 |
| Presented FPS | 30.017 | 30.017 |
| Frame time p50 / p95 / p99 | 33.273 / 39.886 / 47.868 ms | 33.283 / 39.334 / 47.440 ms |
| GPU busy p50 / p95 / p99 | 32.183 / 42.229 / 57.374 ms | 32.158 / 42.702 / 58.561 ms |
| Frames over 50 ms | 15 | 13 |

At the cap, frame delivery was the same in both modes. GPU busy moved in both directions, and one run per mode cannot separate these differences from run-to-run variation. Because the game was capped, these runs do not show its throughput above 30 FPS.

With the gather off and on, the white panel between the outboard motors shows a stepped, blocky patch in the straight-on view. After the camera orbits and returns, the patch looks different, but lighting, waves and character pose also changed, so camera angle is not isolated. The cause has not been identified.


## Wave64 programs on 32-lane hosts

We tested shader commit `da9e412` from [PR #1504](https://github.com/trustno1-coder/VIctory-NVIDIA/pull/1504) on the ten programs in [issue #1435](https://github.com/trustno1-coder/VIctory-NVIDIA/issues/1435). On a 32-lane host setting, 9 of 10 passed the Windows SDK DXIL validator with folding enabled. One passed with folding disabled. `CS_CollectTriangles_Meshlets` requested 32,772 bytes of shared memory, four bytes over the limit.

For `CS_VarianceFilterAlpha`, the folded shader and the 64-lane reference translation matched on all 524 RGBA output texels across five synthetic dispatches in a CPU interpreter. All 3,200 shared-memory comparisons matched. Flipping one metadata bit changed 64 of 128 interior outputs. These tests establish translation and arithmetic on the supplied inputs. Visual fidelity and native frame timing require separate gameplay measurements. [Upstream results and reproduction settings](https://github.com/trustno1-coder/VIctory-NVIDIA/pull/1504#issuecomment-7245979493)
