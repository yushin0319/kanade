# kanade

Gemini Live API を使ったリアルタイム音声チャット Tauri デスクトップアプリ。「奏」と書いて kanade。Cargo.toml description: "Kanade - Real-time voice chat with Gemini"。

## スタック

- Frontend: React / TypeScript / Vite / Zod / Biome / vitest + @testing-library/react
- Desktop: Tauri 2（Rust、WebView2）/ tauri-plugin-store / システムトレイ
- AI: Gemini Live API（WebSocket 直接接続）で音声対話、`@google/genai` の `generateContent` で会話サマリー
- 状態管理: React hooks + Tauri store（`settings.json`）
- パッケージマネージャ: Bun（`bun.lock`）

## 機能

- ストリーミング音声対話とリアルタイム字起こし。接続中はテキストでも送れる
- 接続時に `~/.claude/voice-chat/briefing.json` と `system-prompt.md` を読んで System Instructions にする（無くても接続は続行）
- 「CCに送信」: 会話を要約してプレビュー → 確認で `~/.claude/voice-chat/summary.md` と `conversation.md` に書き出し、BurntToast で通知。pyautogui 注入を有効にしていれば `~/.claude/scripts/kanade-send-to-cc.py`（このリポの外）で Claude Code に貼り付ける
- 設定パネル: API キー・モデル・音声・pyautogui 注入の有効化
- ウィンドウを閉じても終了せずトレイに残る（終了はトレイの「終了」）

## 開発

前提: Bun、Node.js、Rust、Windows では VS2022「Desktop development with C++」（詳細は [CLAUDE.md](CLAUDE.md)）

```bash
bun install          # prepare で Husky を有効化（pre-commit で lint-staged → Biome）
bun run dev          # Vite 開発サーバー（:5173）
bun run build        # tsc -b && vite build
bun run lint         # Biome
bun run test         # vitest run
bun run test:watch   # vitest（watch）
bun run tauri dev    # Tauri デスクトップ起動
bun run tauri build  # 実行中の OS 向けのインストーラを生成
```

CI は `.github/workflows/`（`ci.yml`: test / lint / rust-check、`pr-review.yml`: Gemini の PR レビュー）。

## 運用ルール

- Gemini API キーは初回起動時の入力画面（または設定パネル）で入れる。tauri-plugin-store の `settings.json`（キー `apiKey`、平文の JSON）に保存され、Windows では `%APPDATA%\com.yushin.kanade\settings.json`。環境変数やリポ内のファイルからは読まない
- pyautogui 注入は Windows 環境での Claude Code 連携用（オプション機能、既定は無効）
- main 直 commit 禁止、PR 経由でマージ

詳細・Claude Code 連携詳細は [CLAUDE.md](CLAUDE.md) を参照。
