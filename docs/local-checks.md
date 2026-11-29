# Local checks

There are no automated tests of the game, so a change is checked by building it and playing it with real game data. This page collects ways to do that on a Linux or WSL machine without root, in a headless session, and against Windows builds and the original EXEs. The commands themselves are in `AGENTS.md`; headless runs go through `tools/run-headless.sh`, and the original Full Tilt! EXEs through `tools/wine-reference.sh` ([wine-reference.md](wine-reference.md)). Screenshots, recordings of game art and anything exported from the DAT files are Microsoft's: keep them outside the repository.

## Building without root

- **System SDL3 from unpacked packages:** `apt-get download libsdl3-dev libsdl3-0` (Ubuntu 26.04) and Debian sid's `libsdl3-mixer0` and `libsdl3-mixer-dev`, unpack each with `dpkg-deb -x <deb> <root>`, then configure the `linux` preset with `-DCMAKE_PREFIX_PATH=<root>/usr` and run the game with `LD_LIBRARY_PATH=<root>/usr/lib/x86_64-linux-gnu`.
- **The pre-push hook in a fresh worktree** configures `build/pre-push/` from scratch, so with SDL3 unpacked like this, push with both variables set: `CMAKE_PREFIX_PATH=<root>/usr LD_LIBRARY_PATH=<root>/usr/lib/x86_64-linux-gnu git push ...`.
- **MinGW from unpacked packages:** `apt-get download` the mingw-w64 `posix` packages (the C and C++ compilers, binutils, headers and runtime), unpack them the same way, link `x86_64-w64-mingw32-gcc` and `-g++` to their `-posix` variants, put the folder's `usr/bin` on `PATH` and run `cmake --preset mingw`. Ubuntu's MinGW is GCC 13, as in CI's `mingw` job.
- **The web preset with `-DSCP_WARNINGS=ON` before pushing,** as CI builds it: code used only on the desktop, whose callers sit in `#ifndef __EMSCRIPTEN__`, trips `-Wunused-function` there. The page's stdout goes to the browser console.
- **`TMPDIR` on a disk:** where `/tmp` is a tmpfs shared with other sessions, a full one breaks the compiler and kills Xvfb; point `TMPDIR` at a folder on disk for builds.
- **Which binary is in `bin/`:** every preset writes `bin/SpaceCadetPinball`, and so does the `build/lint` tree, which has no build type, so its asserts are on. After a lint build, build the `linux` preset again before playing; ninja won't relink a binary whose inputs didn't change, so touch a source first. To check replays with `linux-sanitize`, copy its binary aside, pass it as `tools/check-replays.sh`'s third argument and build `linux` again.

## Running a check

- **Xvfb, not the WSLg desktop, for scripted input.** On WSLg the game's window loses the focus about a second after it starts, so keys and clicks get lost. Xvfb has no window manager, so full screen is tested on WSLg instead. Under Xvfb the window can take 30 to 80 s to appear; wait for it before sending input.
- **A throwaway `XDG_DATA_HOME`** (`tools/run-headless.sh` makes one): a `-noaudio` run otherwise saves `Sounds=0` into the real `~/.local/share/SpaceCadetPinball/imgui_pb.ini`. Its settings section is `[Pinball][Settings]`; some keys have spaces (`Edition Hint Shown`, `UI Scale`), others not (`Edition`, `Language`, `FontFileName`), and a misspelt key is ignored without a word.
- **Sound without a sound device:** `SDL_AUDIO_DRIVER=disk SDL_AUDIO_DISK_OUTPUT_FILE=<file>.raw` writes the output as raw 16-bit stereo at 44.1 kHz; its loudness per time window shows whether a sound or the music played.
- **Debug prints:** stdout is block-buffered when redirected, so `fflush` after a debug print, or the lines show only at exit.
- **Finding the window:** its title is translated, and Full Tilt!'s lacks "Pinball", so match the X window class, which comes from the executable's name (`scp-headless-<n>` for a `run-headless.sh` copy). A temporary build keeps the name `SpaceCadetPinball`, or a name with "Pinball" in it, for the same reason.
- **`tools/xtest-drive.py` reads the window's size once.** A table switch resizes the window (600×435 for 3D Pinball, 960×685 for Full Tilt!), so screenshots after one crop the old box; drive each table in a run of its own.
- **Lavapipe** (software Vulkan) lets SDL's GPU renderer, and so Space Cadet 2026's compositor, run under Xvfb.
- **Touch and gamepads have no X input.** XTest can't send touches, and `SDL_HINT_MOUSE_TOUCH_EVENTS` works only when it is set after `SDL_Init`, in a temporary test build. A virtual gamepad (`SDL_AttachVirtualJoystick` with the gamepad type) in a temporary test hook works under Xvfb.
- **The workspace's replay folders are shared by every worktree.** After a re-recording on `main`, a branch from before it fails those replays until it is rebased. The pre-push hook plays only `../replays`.

## Things a scripted game runs into

- **Space activates the focused ImGui row,** so a plunger loop that keeps pressing Space starts a new game from Space Cadet 2026's title once the game ends. Stop pressing when it ends, for example on a debug line.
- **The high scores come a few seconds after the last ball.** `pb::game_mode` turns `GameOver` at once, but `pb::end_game`, which checks the high scores, runs from the table's EndGame timer. Starting a game or the demo before then skips them.
- **A ball sits on the plunger before F2,** and the game is already in play, not in demo mode, so a counter keyed on the game mode or `MultiballCount` starts at launch and F2's reset hides it. Trigger test code from a key instead, such as the table rules' cheat hook.
- **A replay can be made by hand** for a check without a window: copy a recording's header and frames, insert a command (for example `b` to launch the ball), add `f <dt> ?` frames, and play it back repeatedly, each time writing the `Actual:` state of the first `?` frame into the file. The result is a valid reference replay for that build. Pass absolute paths, because `-replay` runs in the game data folder.
- **Screenshots for a pull request without table art:** Space Cadet 2026's panels are 96 % opaque, so the table and the backdrop made from it show through. A temporary build that skips the board's `SDL_RenderTexture` in `render::DrawSplit` and `DrawBackdrop` under an environment variable shows the panels alone.

## Windows builds from WSL

`tools/make-test-build.sh windows --msvc` builds with the Windows host's Visual Studio ([deployment.md](deployment.md#test-builds)). For a build of your own, copy the source with `git archive` to a Windows folder such as `%TEMP%`, and configure and build from a `.cmd` file run with `cmd.exe /c`, since quoting through `cmd.exe` breaks otherwise. The compiler's real flags are in the build tree's `CL.command.1.tlog`, in UTF-16.

- **Starting the game:** `powershell.exe -Command "Start-Process -FilePath <exe> -WorkingDirectory <folder>"`, with stdin from `/dev/null`; `cmd.exe /c start` launches it but never returns, because the game keeps its pipes. A Windows executable run straight from WSL, with `wslpath -w` paths, prints through a pipe even when it is the GUI-subsystem build.
- **Stopping it:** `taskkill.exe /IM <name>` without `/F`, so it quits and flushes its stdout.
- **Settings:** a build shares `%APPDATA%\SpaceCadetPinball` with the player's own settings. Back up `imgui_pb.ini` and restore it afterwards; tables switch with its `Table=` and `Prefer 3DPB Game Data=` lines. `SDL_GetPrefPath` ignores the `APPDATA` variable, so for a first-start test move the folder aside and back.
- **Window captures:** PowerShell has to be DPI aware (`SetProcessDPIAware` before `GetWindowRect`, then `PrintWindow(hwnd, dc, 2)`), or a capture under 150 % scaling comes out cut at 100 % size.
- **Windows builds can't check the Linux replays.** MSVC and MinGW both drift from the GCC recordings around frame 720, in the C runtime's float maths, and MSVC's `%a` pads to 13 hex digits, so its state lines never match anyway. To compare two Windows builds, patch `replay.cpp` locally to print every frame's state without stopping at a difference, and diff the two outputs.
- **SDL's GPU renderer on Windows:** to see which pipeline fails, build against a private copy of SDL's source with `SDL_Log` lines in `D3D12_CreateGraphicsPipeline` (`-DFETCHCONTENT_SOURCE_DIR_SDL3=<copy>`), and tell the shaders apart by their DXIL size. The D3D12 debug layer needs Windows' Graphics Tools.
- **SDL's GPU debug mode** (`SDL_RENDER_GPU_DEBUG=1`, with `SDL_ASSERT=always_ignore`) reports "Viewport/Scissor size exceeds current render target dimensions" for one frame after every window resize, the game's hidden one at startup included. That is SDL 3.4's GPU renderer, not the game: it resizes its backbuffer only when it presents, one frame after the viewport follows the window. It doesn't happen on Linux.

## Wine

- **The Full Tilt! CD image** in the workspace's `assets/` is a raw `.img` of 2352-byte Mode 1 sectors. The 2048 bytes from offset 16 of each sector, put together, make an ISO, which `uvx --from pycdlib pycdlib-extract-files` reads.
- **Full Tilt!'s launcher `FULLTILT.EXE`** runs under `tools/wine-reference.sh` from a scratch folder with copies of `Cadet/`, `Dragon/` and `Pirate/`, after importing the registry keys its installer's `SETUP.INS` names with `wine regedit /S`: `HKCU\Software\Cinematronics\Pinball` with `Table0` to `Table2` and each table's `Table Exe`, `Table Bitmap` and `Table Name`. Its `Shell Exe` value comes out cut short, so a table's Ctrl+T says "Unable to find other tables" until it is set by hand with `wine reg add`.
- **winedbg:** attaching to a running WoW64 process crashes it, so start the EXE under it, inside the script's namespace: `tools/wine-reference.sh exec wine winedbg 'C:\scratch\<folder>\<EXE>'` from the scratch folder. Breakpoints, `x/4x $esp`, `p/x $eip` and `set $eip` or `$esp` work; casts such as `*(int*)` and writes to memory fail without a word, as there are no symbols.
- **Triggering a rule on demand:** a breakpoint on the rules' key hook (`PIRATES.EXE` 0x42a830, `DRAGON.EXE` 0x4282c0, both stdcall with one argument, returning to 0x412159) can jump to a rules function that takes the key as its argument, which releases a sink or opens a shop when wanted. Handlers with two arguments end in `ret 8`, so `esp` needs fixing after them.

## Table art from the DATs

- **The palette's alpha bytes are 0,** so colours taken straight from it are transparent; set alpha to 255.
- **The `background` group's first bitmap is only the score panel,** at 386,12 in the 600×416 frame.
