# 小周 AI

一个基于 Gemini API 的 React 对话应用，以统一界面提供多种模型风格、流式回复、会话历史、Markdown 渲染和可选联网搜索。

## 功能

- 流式生成并逐步展示 AI 回复。
- 管理多会话历史和当前模型配置。
- 渲染 Markdown 与 GitHub Flavored Markdown。
- 展示联网搜索的引用来源。
- 提供模拟 DeepSeek、Kimi、通义等交互风格的配置。
- 支持思考模式和错误诊断提示。

> 模拟模型配置仍由 Gemini 模型提供底层能力，并不直接调用对应厂商的模型服务。

## 技术栈

- React 19、TypeScript 5.8、Vite 6
- Google Gen AI SDK
- React Markdown、Remark GFM
- Framer Motion、Lucide React

## 本地运行

要求 Node.js 18 或更高版本，并准备可用的 Gemini API Key。

```powershell
npm install
Set-Content .env.local 'GEMINI_API_KEY=your_api_key_here'
npm run dev
```

生产构建：

```powershell
npm run build
npm run preview
```

## 目录结构

```text
XIAOZHOU_AI/
|-- App.tsx                    # 应用状态与主界面
|-- components/               # 消息、侧栏和模型选择组件
|-- services/geminiService.ts # Gemini 流式请求封装
|-- types.ts                  # 会话、消息和模型类型
`-- vite.config.ts            # 构建与环境变量配置
```

## 安全要求

- 不要在源代码中硬编码 API Key，也不要提交 `.env.local`。
- 浏览器端密钥可被终端用户读取；公开部署时应通过受控后端代理调用模型服务。
- 若密钥曾提交到 Git 历史，应立即在提供方控制台撤销并重新生成，仅删除当前代码中的字符串并不足以完成处置。

## 状态

实验性 AI 对话前端。上线前应完成密钥治理、服务端代理、配额控制、内容安全和错误监控。
