# AIris — 面向视障用户的交互式视觉辅助物品抓取系统

> COMP5523 计算机视觉与图像处理 | 课程项目

---

## 项目简介

**AIris** 是一套基于计算机视觉的实时交互式物品抓取辅助系统，专为视障用户设计。用户通过语音说出目标物品名称（如「帮我拿水瓶」），系统即可通过摄像头实时识别物品位置、追踪用户手部，并以连续语音指令（向左移动…向前伸…停止）引导用户手部安全抵达目标物品。

### 核心功能

| 功能 | 说明 |
|------|------|
| **物体检测** | YOLOv8s 实时检测，覆盖80类日常物品，CPU推理 30~50ms |
| **手部追踪** | MediaPipe Hands 实时追踪21关键点骨架 |
| **空间引导** | 计算手部与物品的2D方向 + 伪3D深度，生成左/右/上/下/前/后指令 |
| **语音交互** | Whisper 离线语音识别 + gTTS 实时语音播报，全程免手动操作 |
| **自适应反馈** | 用户报告失败时自动调整阈值，重新引导 |

### 示例交互

```
用户（语音）："帮我拿水瓶。"

系统（语音）："检测到水瓶，在您左侧。
              请向左移动……向左……停止。
              向前伸手……再低一点……抓握。
              您的手已到达水瓶位置，请确认是否成功抓取？"
```

---

## 系统架构

```
摄像头输入（Webcam / ESP32-CAM）
        │
        ▼
┌─────────────────────────────────┐
│         后端服务（FastAPI）       │
│  ┌──────────┐  ┌─────────────┐  │
│  │ YOLOv8s  │  │  MediaPipe  │  │
│  │ 物体检测  │  │  手部追踪   │  │
│  └──────────┘  └─────────────┘  │
│       ↓               ↓         │
│  ┌──────────────────────────┐    │
│  │    空间关系引擎（NumPy）   │    │
│  │ 方向+深度估计+到达判定     │    │
│  └──────────────────────────┘    │
│       ↓                          │
│  ┌──────────┐  ┌─────────────┐   │
│  │  Whisper │  │    gTTS     │   │
│  │  语音识别 │  │  语音播报   │   │
│  └──────────┘  └─────────────┘   │
└─────────────────────────────────┘
        │
        ▼
前端界面（React + TypeScript）
```

---

## 快速开始

### 环境要求

- Python 3.10+
- Node.js 18+
- 摄像头（内置或外置均可）

### 第一步：部署后端

```bash
cd AIris-System/backend

# 创建虚拟环境
python3 -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate

# 安装依赖
pip install -r requirements.txt

# 如遇 mediapipe 版本冲突执行：
# pip install mediapipe==0.10.14 "numpy<2.0.0"

# 配置环境变量（无 Groq Key 时留空，系统自动降级）
echo "GROQ_API_KEY=" > .env
echo "YOLO_MODEL_PATH=yolov8s.pt" >> .env

# 启动后端
python main.py
```

启动成功标志：
```
INFO:     Uvicorn running on http://0.0.0.0:8000
INFO:     Application startup complete.
```

### 第二步：部署前端

```bash
# 打开新终端窗口
cd AIris-System/frontend

npm install
npm run dev
```

启动成功标志：
```
VITE v7.x  ready in xxx ms
Local:   http://localhost:5173/
```

### 第三步：验证部署

```bash
curl http://localhost:8000/health
# 预期返回：{"status": "healthy", "models_loaded": true, ...}
```

浏览器打开 `http://localhost:5173` 即可使用。

---

## 使用方法

### 物品抓取引导模式（核心功能）

1. 点击顶部 **「Start Camera」** 开启摄像头
2. 切换到 **「Activity Guide」** 模式
3. 在输入框输入目标物品名称（如 `bottle`、`phone`、`cup`）
4. 点击 **「Start Task」** 启动引导
5. 将手伸入摄像头视野，按照语音指令调整手部方向
6. 手部到达物品后点击 **「Yes」** 确认

### 全语音免触屏模式（Handsfree Mode）

点击界面顶部麦克风图标启用，所有操作均可通过语音完成：

| 语音命令 | 触发功能 |
|---------|---------|
| 「开启摄像头」 | 开启/关闭摄像头 |
| 「切换到引导模式」 | 进入物品抓取引导 |
| 「输入任务」 | 开启录音，识别目标物品 |
| 「开始任务」 | 启动引导流程 |
| 「是」/「否」 | 确认/否认抓取结果 |

---

## 常见问题

| 问题 | 解决方案 |
|------|---------|
| `mediapipe` 无 `solutions` 属性 | `pip install mediapipe==0.10.14` |
| `yolo26s.pt` 找不到 | 在 `.env` 中设置 `YOLO_MODEL_PATH=yolov8s.pt` |
| numpy 版本冲突 | `pip install "numpy<2.0.0"` |
| 前端 vite 命令不存在 | 确保在 `AIris-System/frontend` 目录下执行 `npm install` |
| 摄像头权限被拒 | 在浏览器地址栏手动允许摄像头权限 |

---

## 技术栈

| 类别 | 技术 |
|------|------|
| 物体检测 | YOLOv8s（Ultralytics）+ PyTorch |
| 手部追踪 | MediaPipe Hands |
| 语音识别 | OpenAI Whisper Tiny（离线） |
| 语音合成 | gTTS |
| LLM（可选） | Groq API / Llama 3.3-70B |
| 后端框架 | FastAPI + Uvicorn（Python 3.10+）|
| 图像处理 | OpenCV + NumPy |
| 前端 | React + TypeScript + Vite + Tailwind CSS |
| 硬件（可选） | ESP32-CAM（WiFi 无线摄像头）|

---

## 项目结构

```
AIris/
├── AIris-System/
│   ├── backend/
│   │   ├── services/
│   │   │   ├── activity_guide_service.py   # 核心引导逻辑
│   │   │   ├── model_service.py            # YOLO + MediaPipe 模型管理
│   │   │   ├── camera_service.py           # 摄像头服务
│   │   │   ├── tts_service.py              # 语音合成
│   │   │   └── stt_service.py              # 语音识别
│   │   ├── api/routes.py                   # REST API + WebSocket
│   │   ├── main.py                         # 服务入口
│   │   └── requirements.txt
│   └── frontend/
│       └── src/
│           ├── components/                 # React 组件
│           └── services/                   # API 客户端
├── Hardware/
│   ├── cam-casing/airis-case.stl           # ESP32 3D打印外壳
│   └── esp32-cam-test/                     # ESP32 固件
└── Documentation/
    ├── EvaluationReport.md                 # 性能评估报告
    ├── YOLO_Models_Research.md             # YOLO 模型选型分析
    └── COMP5523_Demo_Guide_CN.md           # 演示操作流程
```

---

## 性能指标

| 指标 | 数值 |
|------|------|
| 目标物体检测成功率 | 86.7% |
| 引导方向准确率 | 91.3% |
| 平均抓取时间 | 约18秒 |
| 端到端延迟 | < 2秒 |
| TTS播报延迟 | < 2秒 |

---

*COMP5523 Computer Vision and Image Processing | 2026*
