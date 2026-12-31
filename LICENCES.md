# Open-source software in Airwave

Airwave contains the software below, for Windows, Mac and TV. Thank you to everyone who made it.

## Airwave for Windows

| Software | Licence |
| --- | --- |
| mpv 0.42.0, with FFmpeg, libplacebo and other libraries | GPL-2.0 or later, and GPL-3.0 |
| wireproxy 1.1.3 | ISC |
| Electron 45.8.2 and Chromium | MIT and others, in `LICENSE` and `LICENSES.chromium.html` in the Airwave folder |
| react and react-dom 19 | MIT, the same text as under TV |
| flag-icons 7.10.0, the flags of countries | MIT, [its licence](licences/flag-icons.txt) |
| Installer made with NSIS 3 | zlib |

mpv is a separate program that Airwave starts to show the picture. It is the unchanged official build of the mpv project, and you may share and change it under the terms of the GPL. The licence texts are in the [licences](licences) folder. Its source code:

- mpv 0.42.0, with the files its build uses: <https://github.com/mpv-player/mpv/tree/v0.42.0>
- FFmpeg, version 7cb5051: <https://gitlab.freedesktop.org/gstreamer/meson-ports/ffmpeg/-/commit/7cb5051>
- libplacebo 7.387.0: <https://code.videolan.org/videolan/libplacebo>
- The script that made the build, with the address of every other library in it: <https://github.com/mpv-player/mpv/blob/v0.42.0/ci/build-win32.ps1>
- The build that is included: <https://github.com/mpv-player/mpv/releases/tag/v0.42.0>

wireproxy's source is at <https://github.com/windtf/wireproxy/tree/v1.1.3>, and its licence is [here](licences/wireproxy.txt).

## Airwave for Mac

| Software | Licence |
| --- | --- |
| mpv 0.42.0, built without its GPL parts | LGPL-2.1 or later |
| FFmpeg 9.1, built without its GPL parts | LGPL-3.0 or later |
| libplacebo 7.387.0, FriBidi, libbluray 1.4.0, GnuTLS 3.8.11 | LGPL-2.1 or later |
| GMP, Nettle and Hogweed | LGPL-3.0 or later |
| uchardet 0.0.8 | MPL-1.1, or LGPL-2.1 or later |
| OpenSSL 3.3.5, MoltenVK 1.4.2, shaderc 2025.5 | Apache-2.0 |
| libass 0.17.5 | ISC |
| FreeType | FreeType Licence |
| HarfBuzz, Little CMS 2.17, libdovi 3.3.2, LuaJIT 2.1 | MIT |
| libunibreak | zlib |
| flag-icons 7.10.0, the flags of countries | MIT, [its licence](licences/flag-icons.txt) |
| dav1d 1.5.3 | BSD-2-Clause |
| uavs3d 1.2.1 | BSD-3-Clause |
| wireproxy 1.1.3 | ISC |
| Electron 45.8.2 and Chromium | MIT and others |
| react and react-dom 19 | MIT, the same text as under TV |

mpv and the libraries it uses come from MPVKit 1.1.1, and are together in one file of their own: `Airwave.app/Contents/Resources/app/desktop-test/vendor/mpv/libmpv.dylib`. You may change them, and put your own build of that file in its place. Sign the app again after that, with `codesign -f --deep -s - Airwave.app`. The licence texts are in the [licences](licences) folder. The source code:

- MPVKit 1.1.1, with the changes to mpv and the scripts that build everything: <https://github.com/mpvkit/MPVKit/tree/1.1.1>
- mpv 0.42.0: <https://github.com/mpv-player/mpv/tree/v0.42.0>
- FFmpeg 9.1: <https://github.com/FFmpeg/FFmpeg/tree/n9.1>
- The other libraries, each with its script and the address of its source: <https://github.com/mpvkit>

Portions of this software are copyright (c) The FreeType Project (www.freetype.org). All rights reserved.

## Airwave for TV

| Software | Licence |
| --- | --- |
| react 19.2.0 | MIT |
| react-native-tvos 0.83.10-1 | MIT |
| react-native-svg 15.16.2 | MIT |
| scheduler 0.27.0 | MIT |
| Hermes | MIT |
| AndroidX and Media3 1.8.0, with MediaRouter 1.8.0 | Apache-2.0 |
| Google Cast framework 22.3.1 and Google Play services, for casting from a phone or tablet | Google's own, the [Android Software Development Kit License](https://developer.android.com/studio/terms.html). Not open source |
| Google DataTransport and Firebase encoders, which come with it | Apache-2.0 |
| Kotlin standard library | Apache-2.0 |
| OkHttp and Okio | Apache-2.0 |
| Fresco, SoLoader and Yoga | MIT |
| WireGuard tunnel library for Android 1.0.20260102 | Apache-2.0 |
| wireguard-go, inside of that library | MIT |
| Go and its network libraries, inside of that library | BSD-3-Clause |
| desugar_jdk_libs 2.1.5 | GPL-2.0 with the Classpath Exception |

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

## wireguard-go

Copyright (C) 2017-2025 WireGuard LLC. All Rights Reserved. Under the same MIT terms as React above. Source: <https://git.zx2c4.com/wireguard-go>

## Go

```text
Copyright 2009 The Go Authors.

Redistribution and use in source and binary forms, with or without
modification, are permitted provided that the following conditions are
met:

   * Redistributions of source code must retain the above copyright
notice, this list of conditions and the following disclaimer.
   * Redistributions in binary form must reproduce the above
copyright notice, this list of conditions and the following disclaimer
in the documentation and/or other materials provided with the
distribution.
   * Neither the name of Google LLC nor the names of its
contributors may be used to endorse or promote products derived from
this software without specific prior written permission.

THIS SOFTWARE IS PROVIDED BY THE COPYRIGHT HOLDERS AND CONTRIBUTORS
"AS IS" AND ANY EXPRESS OR IMPLIED WARRANTIES, INCLUDING, BUT NOT
LIMITED TO, THE IMPLIED WARRANTIES OF MERCHANTABILITY AND FITNESS FOR
A PARTICULAR PURPOSE ARE DISCLAIMED. IN NO EVENT SHALL THE COPYRIGHT
OWNER OR CONTRIBUTORS BE LIABLE FOR ANY DIRECT, INDIRECT, INCIDENTAL,
SPECIAL, EXEMPLARY, OR CONSEQUENTIAL DAMAGES (INCLUDING, BUT NOT
LIMITED TO, PROCUREMENT OF SUBSTITUTE GOODS OR SERVICES; LOSS OF USE,
DATA, OR PROFITS; OR BUSINESS INTERRUPTION) HOWEVER CAUSED AND ON ANY
THEORY OF LIABILITY, WHETHER IN CONTRACT, STRICT LIABILITY, OR TORT
(INCLUDING NEGLIGENCE OR OTHERWISE) ARISING IN ANY WAY OUT OF THE USE
OF THIS SOFTWARE, EVEN IF ADVISED OF THE POSSIBILITY OF SUCH DAMAGE.
```

desugar_jdk_libs' source is at <https://github.com/google/desugar_jdk_libs>, and its licence is [here](licences/GPL-2.txt), with the exception that programs may be linked with it under terms of their own.
