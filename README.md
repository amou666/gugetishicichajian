# Prompt Extractor - Chrome 浏览器插件

> 快速提取图片中的提示词（Prompt），支持 **OCR 文字识别** + **AI 智能分析**

![Chrome Extension](https://img.shields.io/badge/Chrome-Extension-green?logo=googlechrome)
![Manifest V3](https://img.shields.io/badge/Manifest-V3-blue)
![TypeScript](https://img.shields.io/badge/TypeScript-5.5-3178c6)

## 功能特性

| 功能 | 描述 |
|------|------|
| **OCR 提取** | Tesseract.js 纯前端识别图片中的文字，支持中英文混合 |
| **AI 分析** | 调用 OpenAI 兼容接口智能分析图片，生成高质量提示词 |
| **右键菜单** | 在任意网页图片上右键，一键触发提取 |
| **侧边栏面板** | Glassmorphism 暗色风格 UI，功能丰富的操作界面 |
| **编辑复制** | 支持二次编辑、一键复制到剪贴板 |
| **历史记录** | 自动保存所有提取记录，支持搜索和复用 |
| **自定义配置** | 可自定义 AI 接口、模型、OCR 语言等参数 |

## 使用方式

### 方式一：右键菜单（推荐）
1. 浏览网页时在目标图片上**右键**
2. 选择「**提取图片提示词**」
3. 侧边栏自动打开并显示结果

### 方式二：点击图标
1. 点击浏览器工具栏的 **Prompt Extractor** 图标
2. 点击「**提取当前图片**」或「**打开完整面板**」

## 安装步骤

### 1. 构建项目

```bash
# 克隆或下载项目后进入目录
cd 浏览器插件

# 安装依赖
npm install

# 开发模式构建（带 source map 和热更新）
npm run dev

# 生产构建
npm run build
```

### 2. 加载到 Chrome

1. 打开 Chrome 浏览器，访问 `chrome://extensions/`
2. 开启右上角 **开发者模式**
3. 点击 **加载已解压的扩展程序**
4. 选择项目的 `dist` 目录
5. 插件图标将出现在工具栏中 ✅

### 3. 配置 AI 接口（可选）

1. 右键点击工具栏图标 → 选择「选项」
2. 或点击侧边栏右上角的 ⚙ 齿轮图标
3. 填写 AI 接口信息：
   - **API Endpoint**：`https://api.apiyi.com/v1/chat/completions`
   - **API Key**：你的 API 密钥
   - **Model**：模型名称（如 `nano-banana-2`）
4. 点击「**测试连接**」验证配置

## AI 接口格式

插件支持 **OpenAI Chat Completions 兼容格式**：

```json
POST /v1/chat/completions
Authorization: Bearer <YOUR_API_KEY>
Content-Type: application/json

{
  "model": "nano-banana-2",
  "stream": false,
  "messages": [
    { "role": "system", "content": "你是专业的图片提示词提取助手..." },
    { "role": "user", "content": [
      { "type": "text", "text": "提取这张图片的提示词" },
      { "type": "image_url", "image_url": { "url": "data:image/png;base64,...", "detail": "high" } }
    ]}
  ]
}
```

支持的兼容接口包括：
- apiyi.com
- OpenAI (GPT-4o, GPT-4 Vision)
- Claude (Anthropic)
- 其他所有 OpenAI 兼容服务

## 项目结构

```
浏览器插件/
├── public/
│   ├── manifest.json          # Chrome Extension 配置
│   ├── sidepanel.html         # 侧边栏页面
│   ├── popup.html             # 弹窗页面
│   └── options.html           # 设置页面
├── src/
│   ├── background/            # 后台 Service Worker
│   │   ├── service-worker.ts  # 主入口、消息中枢
│   │   ├── ocr-service.ts     # Tesseract.js OCR 封装
│   │   └── ai-service.ts      # AI 接口调用封装
│   ├── content/               # Content Script
│   │   └── content-script.ts  # 图片捕获、数据传输
│   ├── sidepanel/             # 侧边栏面板
│   │   ├── app.ts             # 主应用逻辑
│   │   ├── styles.css         # Glassmorphism 暗色样式
│   │   └── utils/storage.ts   # 存储工具
│   ├── popup/                 # Popup 弹窗
│   ├── options/               # Options 设置页
│   └── types/index.ts         # TypeScript 类型定义
├── webpack.config.js          # Webpack 构建配置
├── tsconfig.json              # TypeScript 配置
└── package.json               # 项目依赖
```

## 技术栈

| 技术 | 说明 |
|------|------|
| **Manifest V3** | 最新 Chrome 扩展规范 |
| **TypeScript** | 类型安全的 JavaScript |
| **Webpack 5** | 模块打包与代码拆分 |
| **Tesseract.js v5** | 纯浏览器端 OCR 引擎（WASM） |
| **Tailwind CSS** | 原子化 CSS 框架 |
| **Glassmorphism UI** | 玻璃拟态暗色主题设计 |

## 常见问题

### Q: OCR 识别不准确？
A: 可在设置中调整语言为「简体中文」或「English」，或提高置信度阈值。

### Q: AI 分析报错？
A: 请确认 API Key 正确、Endpoint 可访问。点击设置页的「测试连接」排查。

### Q: 首次加载 OCR 较慢？
A: Tesseract.js 首次需要下载 WASM 模型和语言包（约 10-15MB），后续会缓存。

## License

MIT License
