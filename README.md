# Caibao — AI 视觉对话助手

打开摄像头与麦克风，AI 实时看到你、听到你，并给予恰当的语音回应。

基于[阶跃星辰](https://platform.stepfun.com)多模态 API，纯 JavaScript 全栈实现，浏览器打开即用。

## 快速启动

```bash
npm install
cp .env.example .env   # 编辑 .env，填入 STEPFUN_API_KEY
npm start              # http://localhost:8000
```

- 有 API Key → AI 实时语音对话
- 无 API Key → 演示模式（mock 回复）

## 技术栈

| 层 | 技术 |
|---|------|
| 运行时 | Node.js 18+ |
| HTTP | Express 4.x |
| WebSocket | ws 8.x |
| AI SDK | openai 4.x（兼容阶跃星辰） |
| 实时语音 | stepfun-realtime-api 0.1 |
| 图片处理 | sharp 0.33 |
| 环境变量 | dotenv 16.x |
| 前端 | 原生 HTML/CSS/JS |

## 阶跃星辰模型

| 功能 | 模型 |
|------|------|
| 视觉理解 | `step-3.7-flash` |
| 实时语音 | `step-1o-audio`（VAD + ASR + LLM + TTS） |
| 文字对话 | `step-3.7-flash` |

## 架构

```
浏览器 ──WebSocket──→ Node.js ──→ 阶跃星辰 API
  │                    │
  ├─ 摄像头截帧(1fps)   ├─ /api/health
  ├─ 麦克风 PCM 24kHz   ├─ /admin (管理端)
  └─ 文字输入           └─ / (Web 客户端)
```

## 目录结构

```
caibao/
├── server.js              # 入口：Express + WebSocketServer
├── realtime_handler.js    # 阶跃星辰实时语音 WS 客户端
├── vision_processor.js    # 帧 → step-3.7-flash 视觉分析
├── audio_processor.js     # HTTP ASR + TTS（备用）
├── agent_orchestrator.js  # 文字对话编排
├── cost_controller.js     # 帧率 / 静音 / Token 控制
├── websocket_handler.js   # WS 会话管理 & 消息路由
├── event_bus.js           # 事件总线
├── .env.example           # 环境变量模板
├── package.json
└── public/
    ├── index.html         # Web 客户端
    ├── app.js             # 前端逻辑（摄像头/麦克风/WS）
    ├── style.css          # 暗色主题样式
    └── admin.html         # 管理端监控
```

## 配置项

| 环境变量 | 默认值 | 说明 |
|---------|--------|------|
| `STEPFUN_API_KEY` | - | 阶跃星辰 API Key |
| `STEPFUN_BASE_URL` | `https://api.stepfun.com/v1` | API 地址 |
| `VISION_MODEL` | `step-3.7-flash` | 视觉模型 |
| `CHAT_MODEL` | `step-3.7-flash` | 对话模型 |
| `PORT` | `8000` | 服务端口 |
| `FRAME_RESIZE` | `512` | 画面压缩边长 |
| `MAX_TOKENS` | `4096` | 对话 Token 预算 |

## License

MIT
