# hatofusion-assets

動画編集アプリ HatoFusion が、使うときに初めてダウンロードするファイル(AI のモデルなど)の置き場です。ファイルは「Releases」に、種類ごとに分けて置いています。

Files that the video editor HatoFusion downloads on first use (AI models, etc.). The files are attached to the Releases, one release per kind and version.

## models-demucs-v1

| ファイル / File | 中身 / Contents | 許諾 / License |
|---|---|---|
| `htdemucs_ft_vocals_w16.onnx` | Demucs の `htdemucs_ft` のうち声(vocals)の 1 本を ONNX に変換し、重みを半分の精度(float16)で持たせたもの。HatoFusion の「声と BGM に分ける」で使う / The vocals model of Demucs `htdemucs_ft`, converted to ONNX with weights stored in float16. Used by HatoFusion's "Split voice and BGM". | MIT(Demucs: Meta Platforms, Inc. / 変換の道具 conversion tool demucs-onnx: StemSplit)= `LICENSES/` |

- 元のモデル / Original model: https://github.com/facebookresearch/demucs
- 変換の道具 / Conversion tool: https://github.com/StemSplit/demucs-onnx
- SHA-256: `fa4993806e53c375ce02cd231f2dfa216d658566f0a9774121af3dac6b5d484a`

## ffmpeg-mac-8.1.3-hf3

| ファイル / File | 中身 / Contents | 許諾 / License |
|---|---|---|
| `ffmpeg-8.1.3-hf3-macos-arm64-lgpl-shared.tar.xz` | macOS(Apple シリコン・14.2 以上)用の FFmpeg 8.1.3 の共有ライブラリ(dylib)と `ffmpeg`・`ffprobe`。HatoFusion の Mac 版が読み込みと書き出しに使う / FFmpeg 8.1.3 shared libraries (dylib) plus `ffmpeg` and `ffprobe` for macOS (Apple silicon, 14.2 or later), used by the Mac version of HatoFusion for decoding and encoding. | LGPL v3(GPL・nonfree の部品は入れていない / built without GPL or nonfree components)。中の `LICENSE.txt`・`GPL-3.0.txt`・`licenses/` / see `LICENSE.txt`, `GPL-3.0.txt` and `licenses/` inside |
| `*.tar.xz`・`*.tar.gz`(12 個 / 12 files) | 上の包みを組んだ源の一式(FFmpeg と、中に入れた 11 個のライブラリ)/ The complete corresponding source: FFmpeg and the 11 libraries built into it | 各々の許諾 / each under its own license |
| `*.patch`(2 本 / 2 files) | 当てた本家の直し(包みの `patches/` にも入っている)/ The upstream FFmpeg fixes applied (also in `patches/` inside the package) | LGPL v2.1 以降 / LGPL v2.1 or later |
| `build-ffmpeg.sh`・`ffmpeg-verify.sh` | 上の源と当て布から同じ包みを組む台本と、組んだ物の確かめ / The scripts that build the package from these sources and patches and verify the result | — |

- 中に入れたライブラリ / Libraries built in: openh264 2.6.0・libass 0.17.5・freetype 2.14.3・fribidi 1.0.16・harfbuzz 14.5.1・libunibreak 6.1・LAME 4.0・Opus 1.6.1・dav1d 1.5.4・SVT-AV1 4.2.0・libvpx 1.17.0
- 差し替え / Replacing: dylib は差し替えられます(LGPL)。台本で源から組み直せます / The dylibs can be replaced (LGPL); the scripts rebuild them from the sources.
- SHA-256(包み / package): `69c724b0fdf47fae4ed884cce5ddace84dbaed08fa7f1d2cd381fb48a1c4d67d`
