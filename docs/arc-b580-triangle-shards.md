# Arc B580 triangle-shard investigation

**Status: research recorded; no runtime fix applied.**

This note evaluates the proposed `RX_VK_SPLIT_BEFORE_DRAW` change against the current `victory-arc-b580` repository and the upstream evidence it cites.

## Finding from Longshot

Longshot merged [PR #443](https://git.magicbean.dev/MagicBeanDev/Longshot/pulls/443) on 15 November 2026. It documents a reproducible Intel Arc B580 rendering fault: when a split command-buffer part begins with mesh draws (or the cut lands on a culling dispatch before them), later plain draws in that part can appear as exploded white triangles.

The merged implementation does **not** simply call `end_pass()` when `maybe_split()` sees a plain draw. It separates the decision from the split:

1. `maybe_split()` records that a part end is wanted when the work threshold is reached.
2. `replay()` carries that request forward through mesh draws and dispatches.
3. The replay loop performs `split_part()` immediately before the next plain draw that will be recorded.

That placement prevents the next part from beginning with a mesh draw or dispatch. Longshot exposes the behavior through `RX_VK_SPLIT_BEFORE_DRAW`; it defaults on for Intel GPUs and can be overridden with `0` or `1`.

### Reported B580 measurements

The PR reports Windows 11, an Arc B580 12 GB, and driver 32.0.101.9154. In an A/B comparison on the same build, the switch-off path produced shards in 40 of 1,121 captured frames; the switch-on path produced 0 of 1,101. The reported FPS was similar in both cases. The PR explicitly limits the result to the tested B580 setup; other vendors and several Intel configurations were not tested.

## Why the supplied snippet is not being pasted into VIctory

The proposed snippet is a useful description of the idea, but it is not the tested Longshot implementation. In particular:

- The snippet calls `end_pass(cmd)` directly from `maybe_split()`; the merged change keeps a pending split request and lets `replay()` split at the safe operation boundary.
- Its helper defaults to enabled on every GPU. Longshot's documented default is Intel-only, with an environment override.
- Names such as `NOP_DRAW`, `NOP_DRAW_IDX`, `end_pass()`, `rec_cur`, and `part_work` are implementation-specific and must be verified against the actual replay code.
- The current `raceway08/victory-arc-b580` repository is a release/documentation repository. Its tracked tree contains `README.md`, `DEVELOPERS.md`, and the `logs/` and `screenshots/` readmes; it does not contain `gpu/vk/vk_replay.cpp` or a VIctory source checkout.
- I also inspected the supplied `victory-arc-b580-arc-b580-v2.3.zip` release archive (55 entries). It contains release documentation, logs, screenshots, and `tools/queue-stats.py`, but no source checkout, `gpu/vk/vk_replay.cpp`, or `arc-fixes-v2.1.patch`.
- The archive's `DEVELOPERS.md` says the build was based on `trustno1-coder/VIctory-NVIDIA` at `64d4931`, then `arc-fixes-v2.1.patch` was applied before the Cargo build. Those inputs are not part of the supplied archive. The note's build recipe therefore identifies what source provenance must be recovered, not a source tree that can be edited from this ZIP.
- The documented VIctory build is a Rust/Cargo project built from `trustno1-coder/VIctory-NVIDIA` at base commit `64d4931`, with the local `arc-fixes-v2.1.patch`. The current fork does not contain that patch or the source files. The path and replay logic cited by Longshot therefore cannot be assumed to exist in this VIctory build.

Adding the environment variable to a launcher without the corresponding code would be a no-op. Copying the C++ helper into this repository would also not change the shipped executable.

## Correct next integration step

The fix needs to be ported only after the source that actually records and splits VIctory's Vulkan work is available. The port should:

- Find the real submission/command-buffer split threshold and the operation loop in the exact VIctory source revision used for the build.
- Preserve a pending split request once the threshold is reached; do not lose the request when mesh draws or dispatches follow.
- Perform the split immediately before a plain vertex draw, using that renderer's actual operation types and recording lifecycle.
- Default the behavior on only for the tested vendor/device scope, while retaining an explicit override.
- Add a regression test for the pending-request and split placement, then A/B the same B580 scene with the switch on and off. Record the GPU driver version and frame counts.

Until the matching source tree is added or supplied, the safe result is to keep the finding documented and leave the runtime unchanged. The Longshot result is strong evidence for that renderer, but it is not proof that VIctory's black shards have the same cause.
