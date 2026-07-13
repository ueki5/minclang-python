# simplang-python

算術式を受け取ってネイティブバイナリにコンパイルする、教育目的のミニマルコンパイラです。

アプリケーション仕様は [docs/step000.md](docs/step000.md) を参照してください。

## 開発環境

- Python 3.12（`uv` で管理）
- 依存ライブラリなし（devのみ `pytest>=8.0`）
- テスト実行はアセンブル・リンクにgccが必要

## よく使うコマンド

```bash
# テスト実行
uv run pytest

# コンパイル（算術式をファイルに書いて渡す）
echo "1 + 2 * (3 - 4)" > expr.txt
uv run python main.py expr.txt -o out

# アセンブリを確認しながらコンパイル
uv run python main.py expr.txt -o out -S out.s
```
