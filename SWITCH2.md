# Nintendo Switch 2 (kaiHEN) notes

This fork builds the Xbox recompilation of **Need for Speed: Underground 2** (PAL-EU) as a homebrew program for the **Nintendo Switch 2** under [kaiHEN](https://github.com/ouncebrew/kaihen), using [ounce-devkit](https://github.com/ouncebrew/ounce-devkit) (libounce, OunceVK).

It is [antoxa2584x/nfsu2-sw](https://github.com/antoxa2584x/nfsu2-sw) plus PR #26 (PAL-EU support, by BaZZtian) plus the small Switch 2 changes listed below.

> **No game data is included.** You need your own, **unmodified** dump of the PAL-EU disc. Do not share what you build: the lifted C code, the NROs and logs are all made from the game.

## Status

Tested on a Switch 2 in handheld mode with kaiHEN. Fill in: kaiHEN `<20261208.1>`(https://github.com/SeanHeuc/kaihen), firmware `<23.0.1>`.

| Item | State |
| --- | --- |
| OpenGL build (Zink on OunceVK) | Boots, movies, menus, a race. About 57-60 fps in menus and races, about 42 fps in the heaviest scenes seen |
| Vulkan build | Builds and runs. Only briefly tested |
| German | The Switch system language is passed to the game, the original language chooser stays |
| Docked mode, Career, long sessions | Untested |
| US (NTSC-U) build on Switch 2 | Untested |

Known limitations:

- The Xbox RAM mirrors (`0x80000000` and the 28 mirrors) are **not aliased**: the log shows `RAM mirror: 0/28 views mapped` and `tiled aperture at 0xF0000000 failed`. No visible effect in short tests, but it may matter in other scenes.
- Movies use the lifted VP6 decoder (no FFmpeg build for the Switch 2 yet).
- kaiHEN does not hand CPU exceptions to homebrew, so a crash leaves no report. Use the log (see below).

## What you need

- Switch 2 with kaiHEN, started with **title takeover** (hold **R** while launching any game). Applet mode leaves too little memory.
- A PC with Windows + WSL2 (Ubuntu) or Linux. Keep everything in the Linux home folder, not under `/mnt/c`.
- Your own PAL-EU disc dump, extracted (not the ISO): `default.xbe`, `NFSUNDER/`, ...
  - The tested `default.xbe` is 4,038,656 bytes, SHA-256 `34e2a0dbc722302d12b05b12fbaf8d7c3ddd024183f3e33b96fff09156b29604`. A patched or region-modified file has another hash and is rejected.
  - Keep the game folder **outside** the repository (this guide uses `~/nfs2/game`).

## Set up the tools

```bash
sudo apt install -y git rsync cmake ninja-build build-essential python3 python3-pip python3-capstone

# devkitPro
wget https://apt.devkitpro.org/install-devkitpro-pacman && chmod +x install-devkitpro-pacman
sudo ./install-devkitpro-pacman
sudo dkp-pacman -S switch-dev switch-sdl2 switch-mesa switch-libexpat

# Switch 2 devkit
git clone https://github.com/ouncebrew/ounce-devkit.git
cd ounce-devkit && sh install.sh && cd ..
```

Open a new terminal, then check `ls $DEVKITPRO/libounce $DEVKITPRO/switch2vars.sh`.

## Build (OpenGL)

```bash
# 1. Lift the executable to C (outside the repo)
mkdir -p ~/nfs2/gen-eu
python3 tools/regen.py --xbe ~/nfs2/game/default.xbe --region EU --gen-dir ~/nfs2/gen-eu

# 2. Build
source $DEVKITPRO/switch2vars.sh
NFSU2_REGION=EU \
NFSU2_GEN_DIR=$HOME/nfs2/gen-eu \
NFSU2_GAME_SRC=$HOME/nfs2/game \
BUILD_DIR=$HOME/nfs2/build-switch2-eu \
SD_ROOT=$HOME/nfs2/switch_sd \
bash switch/build2.sh
```

The output folder is `~/nfs2/switch_sd/switch/nfsu2x/` with `nfsu2x-eu.nro` (the script also copies the game files there, about 1.7 GB).

## Build (Vulkan)

The Vulkan renderer needs glslang built for the Switch 2 (once):

```bash
mkdir -p ~/nfs2/deps && cd ~/nfs2/deps
wget -q -O glslang-15.1.0.tar.gz https://codeload.github.com/KhronosGroup/glslang/tar.gz/refs/tags/15.1.0
mkdir glslang-src && tar -xzf glslang-15.1.0.tar.gz -C glslang-src --strip-components 1
source $DEVKITPRO/switch2vars.sh
cmake -S glslang-src -B glslang-build -G Ninja \
  -DCMAKE_TOOLCHAIN_FILE=$DEVKITPRO/libounce/cmake/Switch2.cmake \
  -DCMAKE_BUILD_TYPE=Release -DCMAKE_INSTALL_PREFIX=$HOME/nfs2/glslang-switch2 \
  -DBUILD_SHARED_LIBS=OFF -DBUILD_EXTERNAL=OFF -DENABLE_OPT=OFF \
  -DENABLE_GLSLANG_BINARIES=OFF -DGLSLANG_TESTS=OFF \
  -DENABLE_HLSL=ON -DENABLE_SPIRV=ON -DGLSLANG_ENABLE_INSTALL=ON
cmake --build glslang-build -j4 && cmake --install glslang-build
```

Then build with OunceVK in place of the Switch 1 NVK:

```bash
cd ~/nfsu2-Switch2   # this repository
source $DEVKITPRO/switch2vars.sh
VULKAN=1 NFSU2_REGION=EU \
NVK_SDK=$DEVKITPRO/portlibs/switch2 \
GLSLANG_DIR=$HOME/nfs2/glslang-switch2 \
NFSU2_GEN_DIR=$HOME/nfs2/gen-eu \
NFSU2_GAME_SRC=$HOME/nfs2/game \
BUILD_DIR=$HOME/nfs2/build-switch2-eu-vk \
SD_ROOT=$HOME/nfs2/switch_sd \
bash switch/build2.sh
```

This produces `nfsu2x-eu-vulkan.nro` next to the OpenGL one.

## On the SD card

```
sdmc:/switch/nfsu2x/
├── nfsu2x-eu.nro            (or nfsu2x-eu-vulkan.nro)
├── nfsu2x_env.txt
└── game/
    ├── default.xbe
    └── ...
```

`nfsu2x_env.txt` (settings used in all tests):

```
NFSU2_LOG_SYNC=1
RECOMP_VBLANK_VSYNC=0
RECOMP_GIL_EAGER=1
# OpenGL build only: render resolution multiple
# RECOMP_GL_SCALE=1.5
```

- `NFSU2_LOG_SYNC=1` writes every log line to the card at once. It is slow: remove it for normal play, keep it while hunting a crash. The log is `nfsu2x_log.txt` in the same folder.
- `RECOMP_VBLANK_VSYNC=0` takes the game's frame timing from the internal timer instead of the display's vsync event. Used in all tests; not checked whether it is needed on NFSU2.
- For German, set the **Switch system language** to German before starting. The log shows `Xbox EEPROM language=3`.

## What was changed, and why

| File | Change |
| --- | --- |
| `switch/build2.sh` | Copy of `switch/build.sh` that uses `$DEVKITPRO/libounce/cmake/Switch2.cmake` as the toolchain. |
| `xboxrecomp/src/platform/win32_compat.c` | kaiHEN grants no code-memory or shared-memory SVCs (the loader reports `CreateCodeMemory 0 ControlCodeMemory 0`), and calling a refused SVC ends the process. The guest's 4 GiB + 64 KiB window is now one block from the process heap (`memalign`), and "commit at an address" zeroes a slice of it. Second views of a mapping fail, so the RAM mirrors are not aliased. Only active when those SVCs are not hinted. |
| `src/switch_heap.c` | The PR's heap bootstrap caps the heap at 2 GiB and gives the rest back for Switch 1 shared memory. That memory does not exist under kaiHEN and the window would not fit. On kaiHEN the whole loader heap is kept and reported ready. |
| `src/switch_nx.c` | `clk_apply`, `switch_saltynx_start` and `loader_start` are disabled in `switch_boot` (Switch 1 clock and SaltyNX code; the first run crashed right after them). Not isolated further which of them was the cause. |
| `CMakeLists.txt` | For EU the movie decoder wrapper `src/regions/eu/eu_movie_vp6.c` is always compiled. The generated code renames `sub_00261E90` to `sub_00261E90_gen`, so linking failed without FFmpeg. |

The idea of carving the guest window from the heap follows the Switch 2 port in [Bryce4643/infamous2-port-NX](https://github.com/Bryce4643/infamous2-port-NX) (`switch2/horizon2`); the code here is written separately for this runtime.

## Troubleshooting

| Symptom | Cause / fix |
| --- | --- |
| Crash right after launch, empty log | Set `NFSU2_LOG_SYNC=1` and look at the last line |
| `guest window from the heap: FAILED` | Heap too small: start with title takeover (hold R), check `src/switch_heap.c` |
| `cannot find -lexpat` | `sudo dkp-pacman -S switch-libexpat` |
| `undefined reference to sub_00261E90` | The `CMakeLists.txt` change above is missing |
| `FAILED` on the SHA-256 check or startup rejects the disc | The dump is not the tested, unmodified EU `default.xbe` |
| Nothing happens, hbmenu does not open again | Power the console off and start kaiHEN again |

## Legal

This is a fan project for people who own the game. It is not affiliated with or endorsed by Electronic Arts, Microsoft or Nintendo. Need for Speed and Underground are trademarks of Electronic Arts. This repository contains no game assets. Do not upload builds (`.nro`), generated code, logs or game files.

kaiHEN allows full access to the system, including the NAND. Homebrew can brick the console. Use at your own risk.

## Credits

- [antoxa2584x/nfsu2-sw](https://github.com/antoxa2584x/nfsu2-sw): the Switch port and runtime this fork is based on.
- BaZZtian, PR #26: PAL-EU support.
- [sp00nznet/xboxrecomp](https://github.com/sp00nznet/xboxrecomp): the Xbox recompilation toolkit (MIT).
- [ouncebrew](https://github.com/ouncebrew): kaiHEN, ounce-devkit, libounce, OunceVK.
- [Bryce4643/infamous2-port-NX](https://github.com/Bryce4643/infamous2-port-NX): reference for the heap-carved guest window on kaiHEN.
