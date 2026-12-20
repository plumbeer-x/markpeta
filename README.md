# MarkPeta

<img src="icon-192.png" width="96" alt="MarkPeta icon">

**▶ [ブラウザで使う / Use it in your browser](https://plumbeer-x.github.io/markpeta/)**

**Markdownを覚えなくていい。付箋メモ付きで、ブラウザで開くだけ。**

**No need to memorise Markdown. Sticky notes included — just open it in your browser.**

Markdownの記法を覚えていなくても書ける、直感操作のMarkdownエディタです。左で書いて右でリアルタイムプレビュー。AIにMarkdownを書かせたあとに、調整やプレビューを見たいだけのときも便利です。単体HTMLファイルで動き、データはブラウザ内に保存されます（サーバー送信なし）。

An intuitive Markdown editor you can use without memorising Markdown syntax. Write on the left, live preview on the right. It's also handy when you just want to tweak or preview Markdown that an AI wrote for you. Runs as a single HTML file; your data stays in your browser (nothing is sent to a server).

## 特徴 / Features

- アイコン＋説明ツールチップのツールバー。文字を選択してワンクリックで装飾（見出し・太字・斜体・下線・取り消し線・ハイライト・リスト・チェックリスト・引用・表・リンク・画像・コード・折りたたみ等）
  Icon toolbar with explanatory tooltips. Select text and format with one click (headings, bold, italic, underline, strikethrough, highlight, lists, checklists, quotes, tables, links, images, code, collapsible sections, and more).
- 付箋メモ：ドラッグで動かせる番号付きメモを複数開きっぱなしにでき、コピペ用の一時置き場に使えます。小窓（常に手前）へのポップアウトも可能
  Sticky notes: multiple numbered, draggable notes that stay open — handy as a scratch space for copy-paste. Notes can pop out into an always-on-top mini window.
- テンプレート登録：よく使う文章を登録してワンクリック挿入
  Templates: register frequently used text and insert it with one click.
- 複数ドキュメントの自動保存、.md のダウンロード／読み込み、JSON書き出し／読み込み
  Multiple documents with autosave, .md download/open, JSON export/import.
- .md / .markdown / .txt ファイルを画面にドロップするだけで開けます（複数同時可、今のドキュメントは上書きされません）
  Drop .md / .markdown / .txt files anywhere on the page to open them (multiple files at once; your current document is not overwritten).
- 上書き保存：Edge・ChromeなどのChromium系ブラウザでは、ファイル選択やドロップで開いた元ファイルへ「上書き保存」ボタン／Ctrl+Sで直接書き戻せます。Firefox・Safariでは保存はダウンロードになります（詳しくはアプリ右上の「？」ヘルプ内「ブラウザによる違い」）
  Overwrite save: in Chromium browsers (Edge, Chrome), files opened via the picker or drag-and-drop can be written back to the original file with the overwrite button or Ctrl+S. In Firefox and Safari, saving downloads a copy instead (see "Browser differences" in the in-app "?" help).
- テーマ：ベース4種（ダーク／ライト／セピアダーク／セピアライト）×アクセント5色（黄／ピンク／緑／青／紫）、フォント・文字サイズ変更
  Themes: 4 bases (dark / light / sepia dark / sepia light) × 5 accent colours (yellow / pink / green / blue / purple), plus font and size settings.
- 日本語／英語切替（歯車のUI設定内）
  Japanese / English UI (in the gear-shaped UI settings).
- アンドゥ／リドゥ、検索・置換、文字数カウント、スクロール同期
  Undo/redo, find & replace, character count, scroll sync.

## 使い方 / How to use

1. `markpeta.html` をブラウザで開く（または上のリンクから使う）
   Open `markpeta.html` in your browser (or use the link above).
2. 左側に文章を書き、装飾したい部分を選択してツールバーのアイコンを押す
   Write on the left, select text, and click a toolbar icon to format it.
3. アイコンにカーソルを合わせると説明とMarkdown記法の例が出ます
   Hover an icon to see what it does and the Markdown it inserts.

データはブラウザの localStorage に保存されます。ブラウザのサイトデータを削除すると消えるので、大事な文書は .md ダウンロードやJSON書き出しでバックアップしてください。

Your data is stored in your browser's localStorage. Clearing site data will erase it, so back up important documents via .md download or JSON export.

## 利用条件 / Terms

- 自分の利用範囲での使用・カスタマイズ（改変）は自由です。
- 改変後を含め、再配布は禁止です（販売・無償配布・他サイトやリポジトリへの掲載など、第三者へ渡す行為は不可）。

- Free to use and customise for your own use.
- Redistribution is prohibited, including of modified versions (selling, free distribution, posting to other sites or repositories, or otherwise passing it to third parties).

## 作者 / Author

plumbeer-x
