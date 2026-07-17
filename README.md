# 小周 AI 库（XIAOZHOU_AI）

一个仿 DeepSeek 风格的 AI 对话应用，基于 **Google Gemini API**，支持多模型切换、联网搜索、Markdown 渲染与思维链展示。

## 功能亮点

- 🤖 **多模型切换**：支持 Gemini 系列多个模型，可配置推理预算
- 🌐 **联网搜索**：启用 Google Search grounding，获取实时信息
- 📝 **Markdown 渲染**：AI 回复支持富文本、表格、代码块展示
- 🧠 **思维链**：支持 Gemini Thinking 模式，展示模型推理过程
- 💬 **对话历史管理**：侧边栏保存/切换多轮对话

## 技术栈

- React 19 + TypeScript
- Vite 6 构建
- `@google/genai` SDK
- `react-markdown` + `remark-gfm`（Markdown 渲染）
- `framer-motion`（动画）
- `lucide-react`（图标）

## 快速开始

```bash
npm install
```

在 `.env.local` 中设置：
```
API_KEY=你的Gemini API密钥
```

```bash
npm run dev
```

## 项目结构

```
XIAOZHOU_AI/
├── components/
│   ├── Sidebar.tsx           # 对话历史侧边栏
│   ├── ModelSelector.tsx     # 模型选择器
│   ├── MessageList.tsx       # 消息列表
│   └── MarkdownRenderer.tsx  # Markdown 渲染
├── services/
│   └── geminiService.ts      # Gemini API 调用封装（流式+搜索+Thinking）
├── App.tsx                   # 应用主组件
└── types.ts                  # 类型定义
```

## 注意

- 需要有效的 Google Gemini API Key
- 中国大陆访问 Gemini API 可能需要科学上网
- 麦克风权限已预留但语音输入功能尚未实现