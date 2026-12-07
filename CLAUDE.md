# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a **Scytale Cipher Visualizer** - an educational web application that demonstrates the ancient Spartan transposition cipher through interactive visualization. Day010の静的Webツールです。外部依存やビルド処理はありません。

## Development Commands

This is a static web application that requires no build process. To run locally:

```bash
# Node 22以上でテスト（依存なし）
npm test
# ローカルHTTP配信
python -m http.server 8000

# Then open http://localhost:8000 in browser
```

`index.html`をfile://で直接開いても全機能が動きます。古典スクリプトを使い、ES moduleにはしません。

## Code Architecture

### File Structure
```
scytale-cipher-visualizer/
├── index.html          # Main HTML page with UI components
├── css/style.css       # Complete styling with animations and matrix visualization
├── js/theme-init.js    # 最初の描画の前にテーマを決める（<head>で同期読み込み）
├── js/i18n.js          # 日本語・英語の辞書と切り替え（他のスクリプトより先に読む）
├── js/scytale-logic.js # DOMに依存しない暗号ロジック
├── js/script.js        # DOM処理とアニメーション
├── assets/             # faviconとスクリーンショット
├── test/               # 8ファイルのnode:test
├── .github/workflows/test.yml # pushとpull_requestでNode 22のテスト
├── package.json        # npm test（依存なし）
├── README.en.md        # 英語版README
└── LICENSE             # MITライセンス（旧名LISENCE）
```

### Core Components

**Cipher Logic (js/scytale-logic.js):**

- `sanitize` / `validate` — 制御文字除去と整数行数2〜10の検査。平文は10000コードポイント、復号・総当たりの暗号文は埋字を含め10008コードポイントまで。`validate(text, rows, mode)`のmodeは既定が`encrypt`で、`decrypt`なら行数にかかわらず暗号文上限を使う。`validate`は文言でなく`{ key, params }`を返し、`RangeError`のメッセージも辞書のキー
- `encrypt` / `decrypt` — 行方向配置・列方向読み取りと厳密な逆写像
- `buildEncryptMatrix` / `buildDecryptMatrix` — 空セルを空文字で保持した二次元配列
- `isIdentity` / `usedRows` / `colLengths` — 恒等・使用行数・列ごとの文字数
- `bruteForce` — 行数2〜10のresults、同じplaintextをまとめたgroups、uniqueCount
- `randomPadChars` — crypto.getRandomValuesと234以上の棄却によるA〜Zの埋字

**Visualization System (js/script.js):**

- `displayMatrix` — 先頭60列の行色・埋字・空セルを描画
- `animateScytale` / `stopScytaleAnimation` — 円柱の回転と帯の巻き取り／ほどき
- `updateScytaleSize` — 行数による円柱の太さと列数の表示

**User Interface (js/script.js):**

- `processText` — 入力を固定して実行し、処理中の多重実行を抑止
- `copyResult` — spanのtextContentでコピー通知を更新。フォールバックも保持
- `showBruteForce` / `syncCipherText` — 9候補の表示と暗号化時の行数を含む同期
- `initializeTheme` / `applyTheme` — テーマボタンの同期と切り替え。保存値・OS設定からの初回の判定は`js/theme-init.js`が`<head>`で行う

**Internationalization (js/i18n.js):**

- `t` / `apply` / `init` / `setLanguage` / `has` — 辞書の引き当て、`data-i18n`の適用、`?lang=`・保存値・`navigator.language`からの決定
- 画面側は文言を持たず、表示中の内容を「辞書のキーと差し込み値」で覚え、`languagechange`で`render*()`を呼び直す
- 状態で変わる属性（テーマボタンの`aria-label`）は`data-i18n-aria-label`に任せず、`renderThemeButton`が状態から組み立てる
- コピー通知の復帰は定数でなく`copyBtn.dataset.copyState`の印から組み立てる
- 言語の保存は`i18n.js`だけが持つ（`localStorage`のキーは`scytale-cipher-visualizer-language`）

### Key Features

**Matrix Visualization:** 8-color row coding system with column hover highlighting for understanding cipher mechanics

**Scytale Animation:** Dynamic visual representation where rod thickness changes based on cipher key (row count)

**Educational Focus:** Real-time matrix display showing character placement and reading direction for both encryption/decryption

### CSS Architecture (style.css)

- Grid-based responsive layout using CSS Grid and Flexbox
- CSS animations for scytale rod processing states
- Color-coded matrix cells (`.row-0` through `.row-7` classes)
- Mobile-responsive design with proper viewport handling

### Event Handling

- タブのARIA状態と矢印キー操作を同期
- Real-time scytale size updates when key (row count) changes
- Auto-execution on page load with default "HELLO_WORLD" example

## Technical Notes

- Pure vanilla JavaScript - no frameworks or build tools
- Uses modern Web APIs (Clipboard API with document.execCommand fallback)
- Responsive design supports mobile and desktop
- 日本語・英語のUI。既定は`?lang=` → 保存値 → `navigator.language`の順で決まる
- 前後の空白を保持し、1文字を1コードポイントで処理。ZWJシーケンスは分割されうる

## Safety and Verification

- 入力を外部送信せず、localStorageに保存するのはテーマと言語の選択だけ
- 依存パッケージ・CDN・fetchを追加しない
- 描画はtextContent／createElementを使い、innerHTMLとインラインstyle属性は使わない
- CSPのmetaにframe-ancestorsを追加しない（metaでは無効）
- 円柱アニメーションは削除せず、reduced-motionでのみ停止し、待機も1500msから0msに変更
- 埋字は復号後も保持。除去は利用者の判断
- 既存のscreenshot.pngとassets/screenshot.pngは変更しない
- ロジック変更時はnpm testとHTTP／file://の実ブラウザー確認を実行
- 期待値は実装に合わせて書き換えない。READMEの表と既知解答13例も検証
- 文言を足すときは`js/i18n.js`の日英両方に入れ、画面側には直書きしない
- 表示を書き換える処理を足したら、`languagechange`のハンドラーにも`render*()`を足す
