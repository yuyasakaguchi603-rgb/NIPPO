# NIPPO

## 標準仕様・性能ガイド(リベラルホーム)

- `standard-spec-guide.html` — ドキュメントのソース(A4・4ページ)
- `standard-spec-guide.pdf` — 生成済みPDF

### デザイン

[liberalhome.co.jp](https://liberalhome.co.jp/) のブランドに準拠:

- 配色: チャコール `#2A2A28` × 真鍮 `#A68B5B` × ベージュ系ニュートラル
- フォント: 見出し=Shippori Mincho B1 / 本文=Zen Maru Gothic / 欧文=Cormorant Garamond(いずれもGoogle Fonts)
- ロゴ(logo-white.png)はdata URIとしてHTMLに埋め込み済み

構成: ①考え方+性能ピラミッド ②耐震等級・UA値・C値の比較表 ③標準仕様一覧 ④なぜこの仕様なのか

### PDFの再生成

Google Fontsから上記3書体をインストールした環境で:

```sh
chrome --headless --no-sandbox --print-to-pdf=standard-spec-guide.pdf \
  --no-pdf-header-footer standard-spec-guide.html
```
