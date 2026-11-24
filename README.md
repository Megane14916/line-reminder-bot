# Family LINE Bot

家族の LINE グループで提出物や持ち物を管理する Bot です。Bot にメンションして「12月20日までにレポート提出」のように送ると、タスクを登録できます。一覧表示や期限の変更、完了、通知の設定も LINE から行えます。

- 開発計画は [docs/PLAN.md](docs/PLAN.md) を参照してください。

## 使用技術

| 領域 | 技術 |
| --- | --- |
| Bot・API | LINE Messaging API、Hono、TypeScript |
| 実行環境・データベース | Cloudflare Workers、Cloudflare D1 |
| メッセージの解釈 | Cloudflare Workers AI、Gemini API（任意） |
| 定期処理 | Cloudflare Cron Triggers |
| テスト・CI | Vitest、GitHub Actions |
| デプロイ | Wrangler |

## システム構成

Worker は LINE から受け取ったメッセージを D1 に保存し、AI で依頼を解釈します。タスクと通知予定は D1 に保存し、毎分の Cron で予定時刻に達した通知を送信します。

```text
[LINE グループ] ⇄ [LINE Messaging API]
                          │ Webhook
                          ▼
[Cron Triggers] ──▶ [Cloudflare Workers / Hono]
                          ├─ タスク・通知予定の読み書き ──⇄ [Cloudflare D1]
                          ├─ メッセージの解釈 ──⇄ [Workers AI / Gemini API]
                          └─ 返信・リマインダー送信 ──▶ [LINE Messaging API]
```

## 開発環境構築

Node.js 24 LTS と npm を使用します。リポジトリ直下で実行してください（PowerShell）。

```powershell
Copy-Item .dev.vars.example .dev.vars
npm.cmd ci
npx.cmd wrangler d1 migrations apply DB --local
npm.cmd run dev
```

`http://localhost:8787/health` で起動を確認できます。LINE と連携する場合は、環境変数を設定し、テスト用の HTTPS URL に `/webhook/line` を付けて LINE Developers に登録します。Workers AI を使う場合は `npx.cmd wrangler login` でログインします。

## 環境変数

ローカルで LINE と連携するには、[`.dev.vars.example`](.dev.vars.example) をコピーした `.dev.vars` にテスト用チャネルの値を設定します。

| 変数 | 用途 |
| --- | --- |
| `LINE_CHANNEL_SECRET` | Webhook の署名を検証します |
| `LINE_CHANNEL_ACCESS_TOKEN` | LINE への返信と通知に使います |
| `GEMINI_API_KEY` | Gemini API を使う場合に設定します |

既定では `GEMINI_API_KEY` があれば Gemini を優先し、キーがなければ Workers AI を使います。

## テスト

```powershell
npm.cmd run typecheck
npm.cmd test
```

## デプロイ

`wrangler.jsonc` の `database_id` を本番用の D1 の ID に変更し、LINE のシークレットを `.env.production` に設定します。Gemini を使う場合は `GEMINI_API_KEY` も同じファイルに設定します。D1 のマイグレーションを適用してから Worker をデプロイします。

```powershell
npx.cmd wrangler d1 migrations apply DB --remote
npx.cmd wrangler deploy --secrets-file .env.production
```

LINE Developers にデプロイ先の HTTPS URL と `/webhook/line` を合わせた URL を登録し、Webhook と再送を有効にします。
