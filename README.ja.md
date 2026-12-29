# 万古灵犀｜歴史上の人物と対話する

[English](README.md)  ·  **日本語**  ·  [简体中文](README.zh-CN.md)

「難しい分野を学ぶとき、何から始めればいいですか」。孔子に聞いたあと、科学者にも同じ問いを投げかけてみてください。思想や著作、性格をまとめた人物データが応答に反映されます。会話は創作です。発言を引用する際は史料を確認してください。

**[アプリを開く](https://historical-figures-chat-pi.vercel.app)**　·　Next.js 16 · TypeScript · Supabase · Jest · Playwright

## 人物ごとの対話をどう作るか

- **人物像。** [人物データ](src/data/celebrities.ts) の思想や性格を [対話エンジン](src/lib/persona-dialogue.ts) が参照します。標準モードは用意した応答パターンを使い、外部モデルの API キーなしで動きます。
- **返信の表示。** [チャット API](src/app/api/chat/route.ts) は Server-Sent Events で返信を順次届けます。オンラインモードでは [会話処理](src/lib/ancient-chat.ts) が過去の履歴を絞り込んで OpenRouter に送ります。
- **同意と履歴。** 送信前に画面でメッセージ処理への同意を確認します。履歴はブラウザに保存し、Supabase を設定するとアカウントでの端末間同期、書き出し、削除も利用できます。

画面は日本語・英語・簡体字中国語・ベトナム語・ミャンマー語に対応します。内蔵の応答パターンは簡体字中国語が最も豊富です。標準モードでも対話処理はアプリのサーバー上で行い、メッセージはそこに送信されます。

## 外部サービスなしで試す

Node.js 20.19 以上と npm を使います。起動後に [localhost:3001](http://localhost:3001) を開き、人物を選んでメッセージ処理を許可すると質問できます。

```sh
git clone https://github.com/notyourtei-tech/historical-figures-chat.git
cd historical-figures-chat
npm ci
npm run dev
```

外部モデルを使う場合は [.env.example](.env.example) を `.env.local` にコピーし、サーバー側で `HISTORICAL_CHAT_MODE=online` と `OPENROUTER_API_KEY` を設定して再起動します。アカウント同期と監視の設定は [本番環境の手順](docs/production-setup.md) にまとめています。

## モバイルでの使いやすさを検証する

[Playwright テスト](e2e/critical.spec.ts) で、幅 320 px での長文表示、履歴パネルのキーボードフォーカス、同意の有無、利用制限後の再試行を確認します。アクセシビリティの自動検査も含みます。

Jest が [TypeScript の設定ファイル](jest.config.ts) を読み込むには `ts-node` が必要です。現在の依存関係には含まれていないため、以下の手順ではプロジェクトの設定に追加せずローカルにインストールします。

```sh
npm run lint
npm run typecheck
npm install --no-save --package-lock=false ts-node
npm test -- --runInBand
npm run build
npm run test:e2e:install
npm run test:e2e
```

[構成](docs/architecture.md) · [実機テスト](docs/real-device-e2e.md) · [運用](docs/operations.md) · [利用状況の計測](docs/measurement-plan.md) · [開発への参加](CONTRIBUTING.md) · [セキュリティ](SECURITY.md)

オープンソースライセンスは設定されていません。法令で認められる場合を除き、コード・素材・人物データを再利用する前に許可を得てください。
