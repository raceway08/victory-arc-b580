# VIctory on Intel Arc — a build that holds

A ready-to-run build of [VIctory](https://github.com/trustno1-coder/VIctory-NVIDIA)
for **Intel Arc** graphics cards. No compiling, no patching: download one file, put
it beside your own game, double-click a `.bat`.

You need your own copy of the game. Nothing here contains or downloads it.

**What v2.2 changed: the compiler is out of the frame.** Until now every launch of this
game recompiled 1 300–1 800 pipelines while the world was already running, and the frame waited
on the compiler for it. (The layer skipped `ID3D12PipelineLibrary1` for any pipeline carrying
static samplers — nearly all of them — because a library load cannot be trusted with them; the
`0x80070057` it also answers `StorePipeline` with is a separate observation.) This build keeps
Intel's own compiled blob per pipeline and replays it, so a launch now makes **12–13** fresh
pipelines instead of thousands, and the layer reports **one** pipeline still being made while a
frame waits. Measured on one B580, driver 32.0.101.9175, the `PLAY-FAST` profile: the median over
world frames only (frames with 800+ draws, menus and loading excluded) went from **1.5–1.7 to
5.1–6.3 fps**.

**What it also changed: the collector.** Device-removed data named a page fault 319 ms after our
own sweep freed a 4 MiB window of the game's memory, which is why the sweep looked like the
cause. It is off by default now, and the measured session went from **4.8 to 40.5 minutes** — but
that session still ended in a page fault of the same class, and the fault codes differed
(`0x887A0005` with the collector on, `0x887A0006` with it off). So the collector multiplies the
session, and is not the cure.

**What is still wrong:** the card can still read an address we have not mapped. DRED names the
address on the runs we have seen (`page fault at 0x8000…; no title memory copy below it`) — that
is where the next investigation starts, and it is not a fix. This build does not pretend
otherwise.

## Download

From the [v2.2 release](https://github.com/dengarIicdk/victory-arc-b580/releases/tag/arc-b580-v2.2):

| file | size | needed |
|---|---|---|
| `victory.exe` | 77 MB | always |
| `PLAY-FAST.bat` | 1 KB | always — pick one of the two |
| `PLAY-SHARP.bat` | 1 KB | always — pick one of the two |
| `xess-libs.zip` | 70 MB | only for SHARP |
| `START-HERE.txt` | 2 KB | the same three steps, in a file |

Nothing else in the release is required; the patch and the screenshots are for
people who want to check the work.

## Which file to start

Two profiles, one `victory.exe`. Start with **Fast**; switch to **Sharp** if you
would rather have a sharper picture than a smoother one.

| | **Fast** — `PLAY-FAST.bat` | **Sharp** — `PLAY-SHARP.bat` |
|---|---|---|
| render size | 960×540, scaled by the game's own FSR | 1280×720, scaled by **Intel XeSS** |
| sharpness | softer, more stair-steps | clearly sharper, more fine detail |
| speed measured here | **17.5 fps** median outdoors, best frame 24 | **8.7 fps** median in the dense city, 15.7–18.5 by scene outdoors |
| needs `xess-libs.zip` | no | **yes** — unpack it into `xess\` |
| extra effects | — | a tonemap shoulder that removes blown-out highlights |
| choose it when | you want the game to feel smoother | you want it to look closer to the real thing |

Both use the same binary, so you can try one, close it, and run the other. They
share the shader cache, so the second one starts faster.

If your card is not an Arc, this build still works, but the numbers above are from a
**B580 / 12 GB / driver 32.0.101.9175**.

## Three steps

1. Put `victory.exe` and the `.bat` files **in the folder that holds your
   `game_scarlett_master.exe`** — not a subfolder.
2. For Sharp, unpack `xess-libs.zip` there too, so you have
   `xess\libxess.dll`, `xess\libxell.dll`, `xess\libxess_fg.dll`.
3. Double-click `PLAY-FAST.bat` or `PLAY-SHARP.bat`.

Windows will warn about `victory.exe` (SmartScreen — the file is new and unsigned):
**More info → Run anyway**. Some antivirus tools quarantine it; that is why the file
may vanish after unpacking.

The full step-by-step, with the folder layout and the log path, is in
**[INSTALL.md](INSTALL.md)**.

### Before the first launch: preload

The layer has to compile about 1 500 pipelines before the game runs smoothly, and it
does that **inside the game** if you let it: that is the "minutes of black window, then
1.5 fps" everyone sees. It can be done beforehand instead:

```
PRELOAD.bat          (in the release, beside victory.exe)
```

Long — tens of minutes — and **safe to stop**: run it again and it continues where it
stopped. When it prints `Done`, start the game. Expect the first minutes in-game to be
slow anyway; the frame rate settles after the pipeline queue empties.

If you skip this, the game still works, but the first few minutes of **every** launch
are spent compiling, and a launch that compiles a lot is also the one most likely to
end in a device removal.

### If the device goes away

`0x887A0005` / `0x887A0006` in the log means Windows took the card away, not that the
game crashed. The default watchdog waits 2 seconds for a frame and then removes the
device; with frames near a second plus a compile burst, that is reachable. To raise it
(administrator, then reboot):

```
reg add "HKLM\SYSTEM\CurrentControlSet\Control\GraphicsDrivers" /v TdrDelay /t REG_DWORD /d 60 /f
reg add "HKLM\SYSTEM\CurrentControlSet\Control\GraphicsDrivers" /v TdrDdiDelay /t REG_DWORD /d 60 /f
```

Delete both values to go back to the default. This does not make the game faster; it
only stops Windows from removing a card that is merely slow.

## Two settings worth changing in the game

- **Brightness slider → minimum.** The game clips its own highlights before the
  layer ever sees the frame, so this is the only control that acts early enough.
- The game's **High Contrast Shaders** (menu page 16/17) flatten the world to grey
  with outlines. It hides the blown-out look but removes the colour — use it if the
  brightness is unbearable, leave it off if it is not.

## What it looks like

Full set in **[screenshots/](https://github.com/dengarIicdk/victory-arc-b580/tree/main/screenshots)** — each frame with its measured numbers.

### v2.3, the D3D12 on Vulkan — 27 minutes, no crash

| | | |
|---|---|---|
| ![day ](https://raw.githubusercontent.com/dengarIicdk/victory-arc-b580/main/screenshots/v23-02.png) | ![deck ](https://raw.githubusercontent.com/dengarIicdk/victory-arc-b580/main/screenshots/v23-03.png) | ![menu ](https://raw.githubusercontent.com/dengarIicdk/victory-arc-b580/main/screenshots/v23-07.png) |
| day, 7.5 fps on the HUD — `clip 0.0%`, no glare | the character, and the black shards at `clip 0.0%` | the F1 menu as it was measured |

Four more frames of that session: [v23-01](https://raw.githubusercontent.com/dengarIicdk/victory-arc-b580/main/screenshots/v23-01.png) (night, the sound pass, outlines only),
[v23-04](https://raw.githubusercontent.com/dengarIicdk/victory-arc-b580/main/screenshots/v23-04.png),
[v23-05](https://raw.githubusercontent.com/dengarIicdk/victory-arc-b580/main/screenshots/v23-05.png),
[v23-06](https://raw.githubusercontent.com/dengarIicdk/victory-arc-b580/main/screenshots/v23-06.png).

What the numbers say: `clip` stays at 0.0–0.3% and the day frames use 74–85% of the brightness range —
that is what the missing white glare looks like when measured. The black triangular shards on the
character are the open symptom of this release. The investigation and source-integration status are documented in [docs/arc-b580-triangle-shards.md](docs/arc-b580-triangle-shards.md).

### v2.1, the D3D12-only build, from its 77-minute session

| | | |
|---|---|---|
| ![street ](https://raw.githubusercontent.com/dengarIicdk/victory-arc-b580/main/screenshots/05-vice-city-street.png) | ![night ](https://raw.githubusercontent.com/dengarIicdk/victory-arc-b580/main/screenshots/06-vice-city-night.png) | ![interior ](https://raw.githubusercontent.com/dengarIicdk/victory-arc-b580/main/screenshots/07-vice-city-interior.png) |
| Vice City, from the 77-minute session | night — the darkest end is the weak spot | interior, `clip 0.0%` |

## If it crashes

The log is the only thing that answers questions. It is here:

```
%LOCALAPPDATA%\victory\logs\victory-nvidia-play-<date>-<pid>.log
```

Attach it with one sentence about what you were doing. Two lines are worth quoting
yourself: the `host GPU device removed` / `0x887A…` line, and the `# console=` line
at the top, which lists every switch that run used.

**16 GB of RAM?** Set the pagefile to a fixed 16 GB first (System → Advanced →
Performance → Advanced → Virtual memory). A run that runs out of *commit* dies with
a title crash that looks like a graphics fault and is not.

## What is still wrong, plainly

- **The whiteout is still there.** Sunlit surfaces glare exactly as in v2.1 to the eye; two
  frames from the long session measure `mean 81.0 / clip 0.3% / crush 14.2%` and `mean 134.8 / clip 0.3% / crush
  3.5%`. Nothing in this build addresses it.
- **Indirect mesh dispatches are dropped.** The title's GPU-driven geometry asks for group
  counts that live in GPU memory, and we return early for those, so that geometry draws
  nothing. Expect missing detail in the world. Fixing it means `ExecuteIndirect` with a
  `DISPATCH_MESH` signature; not in this build.
- **The collector is off, not fixed.** Memory grows while it is off; how fast has not been
  measured, so how long a session survives on 32 GB is unknown past the 40 minutes we ran. It
  will come back with a per-copy last-submission criterion, which is real work.
- **A page fault can still arrive**, at a different address each time. `PLAY-DIAG.bat` records
  it; send that log and it is worth more than any guess.
- **`StorePipeline` is still refused** by this driver (`0x80070057`). The blob cache works
  around it rather than fixing it.
- **Two tests in the tree fail** (`indirect::tests::host_list_budget_starts_empty_at_each_submission`,
  `indirect::tests::warp_batch_charges_every_execution`). Both come from upstream PR #546, in a
  file this build does not touch. 442 other tests pass.

## Checksums

`SHA256SUMS.txt` in the release. Verified after publishing.

## For developers

Source patch, base commit, build command, every environment switch and the measured
results are in **[DEVELOPERS.md](DEVELOPERS.md)**.

## Licence

Same as upstream VIctory. The build contains no game data.
