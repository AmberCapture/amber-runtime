# amber-runtime

Prebuilt runtime libraries that the [Amber](https://github.com/AmberCapture/amber)
Windows installer downloads at install time.

**There is no source code here.** This repository exists only so that release
assets are reachable without authentication — Amber's own repository is private,
and a private repository's release assets return 404 to an anonymous request,
which is what an installer running on someone else's machine makes.

## What the assets are

`amber-service.exe` hard-imports four shared ffmpeg libraries — `avcodec-62`,
`avdevice-62`, `avformat-62`, `avutil-60`. Without them the Windows loader fails
the process with `0xC0000135` before `main()` runs, so nothing in the
application can report it.

They total ~121 MB raw and 47.7 MB compressed, which is several times the size
of everything else Amber ships. Carrying them inside the setup file made the
installer mostly ffmpeg, so it fetches them from here instead.

## Integrity

Each release records the archive's SHA-256. The installer pins that digest when
it is **built** and verifies the download **before** extracting it, so an
installer can only ever accept the exact archive whoever built it intended. A
mismatch aborts the install and discards the download rather than loading
unverified code into Amber's process.

| Release | Contents | SHA-256 |
|---|---|---|
| `ffmpeg-8.1.2` | avcodec-62, avdevice-62, avformat-62, avutil-60 | `42f550e32f97bfca241bc4f902be3356f7065e4f1313c13dd0d0461f3710f3e5` |

## Provenance

ffmpeg 8.1.2-full_build from [gyan.dev](https://www.gyan.dev/ffmpeg/builds/),
obtained via `scoop install ffmpeg-shared`. FFmpeg is licensed under the LGPL
v2.1 or later; see <https://ffmpeg.org/legal.html>.
