# Open-source software in Airwave

Airwave contains the software below, first for Windows and then for TV. Thank you to everyone who made it.

## Airwave for Windows

| Software | Licence |
| --- | --- |
| mpv 0.42.0, with FFmpeg, libplacebo and other libraries | GPL-2.0 or later, and GPL-3.0 |
| wireproxy 1.1.3 | ISC |
| Electron 45.8.2 and Chromium | MIT and others, in `LICENSE` and `LICENSES.chromium.html` in the Airwave folder |
| react and react-dom 19 | MIT, the same text as under TV |
| Installer made with NSIS 3 | zlib |

mpv is a separate program that Airwave starts to show the picture. It is the unchanged official build of the mpv project, and you may share and change it under the terms of the GPL. The licence texts are in the [licences](licences) folder. Its source code:

- mpv 0.42.0, with the files its build uses: <https://github.com/mpv-player/mpv/tree/v0.42.0>
- FFmpeg, version 7cb5051: <https://gitlab.freedesktop.org/gstreamer/meson-ports/ffmpeg/-/commit/7cb5051>
- libplacebo 7.387.0: <https://code.videolan.org/videolan/libplacebo>
- The script that made the build, with the address of every other library in it: <https://github.com/mpv-player/mpv/blob/v0.42.0/ci/build-win32.ps1>
- The build that is included: <https://github.com/mpv-player/mpv/releases/tag/v0.42.0>

wireproxy's source is at <https://github.com/windtf/wireproxy/tree/v1.1.3>, and its licence is [here](licences/wireproxy.txt).

## Airwave for TV

| Software | Licence |
| --- | --- |
| react 19.2.0 | MIT |
| react-native-tvos 0.83.10-1 | MIT |
| react-native-svg 15.16.2 | MIT |
| scheduler 0.27.0 | MIT |
| Hermes | MIT |
| AndroidX and Media3 1.8.0 | Apache-2.0 |
| Kotlin standard library | Apache-2.0 |
| OkHttp and Okio | Apache-2.0 |
| Fresco, SoLoader and Yoga | MIT |

The Apache Licence 2.0 is at <https://www.apache.org/licenses/LICENSE-2.0>. Hermes, Fresco, SoLoader and Yoga are copyright (c) Meta Platforms, Inc. and affiliates, under the same MIT terms as React below.

## react

```text
MIT License

Copyright (c) Meta Platforms, Inc. and affiliates.

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

## react-native-tvos

```text
MIT License

Copyright (c) Meta Platforms, Inc. and affiliates.

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

## react-native-svg

```text
The MIT License (MIT)

Copyright (c) [2015-2016] [Horcrux]

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

## scheduler

```text
MIT License

Copyright (c) Meta Platforms, Inc. and affiliates.

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```
