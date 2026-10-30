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
