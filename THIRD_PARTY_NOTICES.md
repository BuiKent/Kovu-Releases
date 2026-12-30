# Third-party components in Favi

Favi is free software under the GNU General Public License, version 3 (see LICENSE).
Source code: https://github.com/BuiKent/Kovu. The source of each release is the tag with the same version number.

The Android app also contains the components below. Each stays under its own licence.

| Component | Licence | Source |
| --- | --- | --- |
| youtubedl-android 0.18.1 (library, ffmpeg) | GPL-3.0 | https://github.com/JunkFood02/youtubedl-android |
| FFmpeg and the codecs it is built with, from the Termux packages | GPL-3.0 | https://ffmpeg.org, https://github.com/termux/termux-packages |
| yt-dlp (version in android/app/src/main/kotlin/vn/khovideo/kho_video/Engine.kt) | Unlicense (public domain) | https://github.com/yt-dlp/yt-dlp |
| Python and its libraries, from the Termux packages | PSF License and others | https://www.python.org, https://github.com/termux/termux-packages |
| AndroidX, Media3 (ExoPlayer), CameraX | Apache-2.0 | https://github.com/androidx |
| ZXing core | Apache-2.0 | https://github.com/zxing/zxing |
| Flutter and Dart packages | BSD-3-Clause, MIT, Apache-2.0 and others | Full texts: Settings > Third-party licences in the app |

How the native parts are built: https://github.com/JunkFood02/youtubedl-android/blob/master/BUILD_FFMPEG.md and BUILD_PYTHON.md in the same repository.
