# NIPPO

## 標準仕様・性能ガイド

- `standard-spec-guide.html` — ドキュメントのソース(A4・3ページ)
- `standard-spec-guide.pdf` — 生成済みPDF

フォントはヒラギノ角ゴ(`Hiragino Kaku Gothic ProN`)を最優先で指定しています。ヒラギノはmacOS専用フォントのため、Macのブラウザで開いて印刷(PDF保存)するとヒラギノで出力されます。Mac以外の環境では Noto Sans CJK JP にフォールバックします。

アクセントカラーは `standard-spec-guide.html` 冒頭のCSS変数で変更できます:

```css
--accent-main: #B08A2E; /* ヘッダー帯・見出し文字・強調数値 */
--accent-line: #1E3A5F; /* 罫線・セクションマーカー・ビュレット */
```

### PDFの再生成(ヘッドレスChrome)

```sh
chrome --headless --no-sandbox --print-to-pdf=standard-spec-guide.pdf \
  --no-pdf-header-footer standard-spec-guide.html
```
