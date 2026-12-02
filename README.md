# LLM講座2 2026 最終課題（Wikipedia RAG）提出コード

最終提出（リーダーボード 0.7658）に使った検索・推論のコードと、モデルの学習に使ったコードです。すべて Google Colab で実行するノートブックです。

## 構成

| ファイル | 内容 |
| --- | --- |
| `rag_baseline.ipynb` | **提出時に使った検索・推論のコード**。配布のベースラインに、抽出役による 2 段目の検索（`[step5.2 bridge]`）を加え、回答役を学習済みモデルに替えたもの。T4 で約 42 分 |
| `lora_data.ipynb` | 学習データの作成。公開 QA データセットを本番と同じ検索にかけて規則で絞り込み、回答役・抽出役の学習データと、規則で連結した合成 2 ホップの問題を作る |
| `lora_train.ipynb` | LoRA SFT の学習（`[train*]`）、マージと Hugging Face へのアップロード、重みの平均（`[avg1.1]`）。DPO（`[dpo*]`）は試したが最終のモデルには使っていない |
| `rag_eval.ipynb` | 手元評価（JEMHopQA）。検索と生成の設定の比較に使った |

## 最終提出で使ったモデル

| 役割 | モデル | revision |
| --- | --- | --- |
| 回答役 | [MorishitaMizuki/qwen3.5-0.8b-rag-lines002](https://huggingface.co/MorishitaMizuki/qwen3.5-0.8b-rag-lines002) | `355cdbae9a107c96b2c1e4c0b343cee43d5ffaaa` |
| 抽出役（2 段目の検索） | [MorishitaMizuki/qwen3.5-0.8b-rag-extm004](https://huggingface.co/MorishitaMizuki/qwen3.5-0.8b-rag-extm004) | `5f46ae125a90042796a580aa37ce106ca9b7e663` |

どちらも Qwen/Qwen3.5-0.8B から LoRA で学習してマージしたモデルの、重みの平均です。

- 回答役 lines002: lora006〜lora012 の 7 つを均等に平均し、層ごとに変化を 0.85 + 0.15·ℓ/23 倍にしたもの（LiNeS）
- 抽出役 extm004: ext003 × 2/3 + ext004c × 1/3

## 実行の順番

1. `lora_data.ipynb` で学習データを作る
2. `lora_train.ipynb` で各 LoRA を学習・マージしてアップロードし、`[avg1.1]` で重みを平均する
3. `rag_baseline.ipynb` を上から実行して `submission.json` を作る（質問ファイルは各自の Drive に置く）

Hugging Face のトークンは Colab のシークレット（`HF_READ_TOKEN`、アップロードには `HF_WRITE_TOKEN`）から読みます。
