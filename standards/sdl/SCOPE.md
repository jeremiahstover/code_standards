# SDL: the chosen core

SDL 3 is about 700,000 lines of C (plus Objective-C and C++ for other platforms), most of it
platform backends and large subsystems. This set covers a deliberately small core: the part of
SDL that every program uses and that shows how the library is built, on one platform (Linux).

Source: [SDL](https://github.com/libsdl-org/SDL) 3.5.2 (development), commit `40c03e4a9` (2026-12-18).

## What is in

About 63,000 lines of source (roughly 50,000 written by hand, the rest generated tables and
imported code), plus about 27,000 lines of public headers, which carry most of the documentation.

| Area | What | Files |
|---|---|---|
| A foundation | Library start-up and shut-down, errors, hints, properties, logging, assertions, the hash table, and the dynamic API (the jump table that lets a newer SDL replace an older one) | `src/*.c`, `src/*.h`, `src/dynapi/` |
| B public API | The public headers for the subsystems in scope, and the documentation rules | `include/SDL3/` (init, error, hints, properties, log, assert, stdinc, atomic, thread, mutex, timer, time, cpuinfo, loadso, events, keyboard, mouse, iostream, filesystem, audio, platform and begin-code headers), `docs/README-documentation-rules.md`, `docs/README-contributing.md`, `docs/README-strings.md`, `docs/README-dynapi.md` |
| C stdlib and primitives | SDL's own C library layer, atomics and CPU detection | `src/stdlib/` (not `SDL_malloc.c`, which is imported dlmalloc, or `SDL_qsort.c`), `src/atomic/`, `src/cpuinfo/` |
| D threads and time | Threads, mutexes and condition variables (generic layer plus pthread), timers, wall-clock time, shared-object loading | `src/thread/` and `src/thread/pthread/`, `src/timer/` and `src/timer/unix/`, `src/time/` and `src/time/unix/`, `src/loadso/dlopen/`, `src/core/unix/SDL_poll.c` |
| E events | The event queue, event watchers, quit handling, keyboard and mouse state | `src/events/` (sampled for touch, pen and the generated scancode tables) |
| F I/O and audio | I/O streams, the filesystem layer, and the audio subsystem as the example of SDL's driver model (core plus the dummy and PipeWire backends) | `src/io/` and `src/io/generic/`, `src/filesystem/` with `posix/` and `unix/`, `src/audio/*.c|h`, `src/audio/dummy/`, `src/audio/pipewire/` |
| G build and tests | The CMake build, CI, the in-tree test framework and the automated tests for the subsystems above | `CMakeLists.txt`, `cmake/` (sampled), `.github/workflows/`, `build-scripts/` (sampled), `src/test/`, `test/testautomation_*.c` for in-scope subsystems |

## What is out, and why

| Left out | Size | Why |
|---|---|---|
| Video (windows, displays, X11, Wayland, KMS/DRM, and every other platform) | ~285,000 lines | The largest subsystem by far, and almost all platform code |
| Rendering (`src/render/`) and the GPU API (`src/gpu/`) | ~150,000 lines | Each is a large subsystem with many backends; a set of its own if wanted |
| Joystick, gamepad, haptic, HIDAPI, sensor, camera | ~95,000 lines | Device subsystems built on the same driver model that audio already shows |
| Platform glue (`src/core/` other than the Unix poll helper) | ~27,000 lines | Per-platform integration, mostly Linux desktop services |
| Dialog, tray, notification, process, storage, power, locale, main, misc | ~22,000 lines | Small optional subsystems |
| Imported code: `src/libm/`, `SDL_malloc.c`, `SDL_qsort.c`, `src/hidapi/` | ~25,000 lines | Not SDL's own style |
| All other platforms' backends, and the other Linux audio backends | — | One platform, one example backend |
| Example programs and interactive tests (`examples/`, `test/test*.c` other than `testautomation_*`) | — | Not library code |

Where in-scope code calls into a left-out part (for example events posting window events, or
the audio core calling a backend), the rules describe the hook, not the left-out code.
