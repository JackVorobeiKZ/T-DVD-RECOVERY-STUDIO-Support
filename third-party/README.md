# Open source software in T-DVD RECOVERY STUDIO

The app starts an unchanged build of FFmpeg, licensed under the GNU LGPL version 3 or later, as separate programs (`ffmpeg.exe`, `ffprobe.exe` and their DLL files). You may replace these files with your own build.

- `NOTICE.txt`: what is included and under which licence
- `SOURCES.txt`: exact revisions of FFmpeg, of all its libraries and of the build scripts
- `licenses`: licence texts
- `sources`: copies of the source code of FFmpeg, of the build scripts and of the LGPL and MPL libraries, unchanged, with `SHA256SUMS.txt`

To make the build again, use the BtbN scripts in `sources`, variant `win64 lgpl-shared 8.1`.

FFmpeg is a trademark of Fabrice Bellard. The FFmpeg project does not endorse this app.
