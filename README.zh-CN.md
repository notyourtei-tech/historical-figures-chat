# 万古灵犀 · 历史人物对话

[English](README.md)  ·  [日本語](README.ja.md)  ·  **简体中文**

先问孔子「学一门很难的学科，应该从哪里开始？」再把同一问题交给一位科学家。每位人物的回答都会参考其思想、著作和性格档案。对话属于创作，引用人物原话时请查阅原始史料。

**[在线体验](https://historical-figures-chat-pi.vercel.app)**　·　Next.js 16 · TypeScript · Supabase · Jest · Playwright

## 同一个问题，回答为什么不同

- **人物设定。**[人物档案](src/data/celebrities.ts)为[对话引擎](src/lib/persona-dialogue.ts)提供思想和性格特征。默认模式使用内置回复模板，无需外部模型密钥。
- **回复节奏。**[聊天接口](src/app/api/chat/route.ts)通过服务器发送事件（SSE）逐段返回消息。在线模式下，[会话模块](src/lib/ancient-chat.ts)会先裁剪历史上下文，再请求 OpenRouter。
- **用户同意与记录。** 界面在发送消息前检查用户授权。历史对话保存在浏览器中，配置 Supabase 账号后可跨设备同步、导出和删除。

界面支持简体中文、英语、日语、越南语和缅甸语。内置对话以简体中文的表现最丰富。默认模式仍在应用服务器上处理对话，消息会发往该服务器。

## 不接外部服务也能运行

使用 Node.js 20.19 或更高版本及 npm。启动后打开 [localhost:3001](http://localhost:3001)，选择人物，允许处理消息后即可提问。

```sh
git clone https://github.com/notyourtei-tech/historical-figures-chat.git
cd historical-figures-chat
npm ci
npm run dev
```

如需模型回复，将 [.env.example](.env.example) 复制为 `.env.local`，在服务端设置 `HISTORICAL_CHAT_MODE=online` 和 `OPENROUTER_API_KEY`，再重启应用。账号同步和监控请参考[生产配置清单](docs/production-setup.md)。

## 验证移动端体验

[Playwright 测试](e2e/critical.spec.ts)覆盖 320 像素窄屏下的长消息、历史抽屉的键盘焦点、隐私同意和限流后的重试，还包含自动化无障碍检查。

Jest 需要 `ts-node` 读取 [TypeScript 配置](jest.config.ts)。当前依赖清单未包含它，以下命令会在本地临时安装，保持项目依赖清单不变。

```sh
npm run lint
npm run typecheck
npm install --no-save --package-lock=false ts-node
npm test -- --runInBand
npm run build
npm run test:e2e:install
npm run test:e2e
```

[架构说明](docs/architecture.md) · [真机测试](docs/real-device-e2e.md) · [运行手册](docs/operations.md) · [指标计划](docs/measurement-plan.md) · [贡献指南](CONTRIBUTING.md) · [安全政策](SECURITY.md)

仓库尚未发布开源许可。除法律允许的情况外，复用代码、素材或人物档案前请先取得维护者许可。
