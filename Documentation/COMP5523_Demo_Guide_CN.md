# AIris — COMP5523 现场演示流程手册

> **演示时间**：2026年4月14日（周二）12:30–15:30
> **演示时长**：约 3–4 分钟（含 PPT 讲解，共 10 分钟）
> **演示设备**：笔记本电脑 + 内置摄像头 + 内置麦克风/音箱

---

## 一、演示前准备清单（提前 30 分钟完成）

- [ ] 确认 `.env` 文件中 `GROQ_API_KEY` 已填写
- [ ] 启动后端：`cd AIris-System/backend && uvicorn main:app --reload`
- [ ] 启动前端：`cd AIris-System/frontend && npm run dev`
- [ ] 浏览器打开 `http://localhost:5173`，确认界面正常加载
- [ ] 提前在桌面摆好演示物品（推荐：**水瓶**，颜色鲜艳，与背景区分明显）
- [ ] 确认音箱/耳机音量适中，现场可以听清 TTS 语音
- [ ] 测试摄像头方向（默认 webcam 朝向用户，确认 Activity Guide 模式中"left/right"方向正确）
- [ ] 备用方案：若 LLM 不可用，系统会自动回退到 Rule-based 模式，**功能不受影响**

---

## 二、PPT 讲解期间同步展示（约 6 分钟）

| PPT 内容 | 同步操作 |
|---------|---------|
| 介绍项目背景 | 展示系统主界面截图/实物 |
| 介绍算法架构（YOLO + MediaPipe）| 展示系统框架图 |
| 讲到 Object Detection | 开启摄像头，让 YOLO 检测桌面上的物品（实时展示 bounding box）|
| 讲到 Hand Tracking | 伸手入镜，展示 MediaPipe 21 个关键点骨架 |
| 讲到空间引导逻辑 | 简单演示：手从左移到右，音频指令变化 |
| 讲到评估结果 | 展示 latency 对比表（5–17s → <2s）|

---

## 三、核心 Live Demo 流程（约 3–4 分钟）

### 场景设定（对观众说）

> "现在我们模拟一名视障用户的实际使用场景。桌上有一个水瓶，用户无法直接看到它，需要依靠 AIris 的语音引导来找到并拿起它。"

---

### Step 1：启动系统，开启摄像头

**操作**：点击"Start Camera"按钮（或语音说 "start camera"）

**展示重点**：
- 摄像头画面出现，**YOLO 已在实时检测**
- 屏幕上出现桌面物品的 bounding box（包括水瓶）
- 对观众说明：系统现在已经在持续识别环境中的所有物体

---

### Step 2：用户发出语音指令

**操作**：按下麦克风按钮，说出：

> **"Help me pick up the water bottle."**

**展示重点**：
- 实时转写气泡出现，显示识别到的语音文本
- 系统播报（TTS）：*"Okay, let's find the bottle."*
- 指令提取逻辑运行（Groq LLM 解析目标物体为 "bottle"）

**备注**：若 LLM 不可用，系统自动用关键词提取，结果相同。

---

### Step 3：系统检测物体，提示位置

**操作**：将水瓶放在摄像头视野内，稍微偏左或偏右

**展示重点**：
- YOLO 检测到 bottle，目标框变为**黄色高亮**
- 系统播报（TTS）：
  > *"Great, I see the bottle to your left and at chest level. I will now guide your hand to it."*
- 引导阶段从 `FINDING_OBJECT` 切换为 `GUIDING_TO_PICKUP`

---

### Step 4：实时手部引导（核心功能展示）

**操作**：伸出手进入摄像头视野，**故意从错误方向靠近**，然后按照语音指示调整

**展示重点**：
- MediaPipe 实时显示手部骨架（21关键点）
- 系统持续播报方向指令（每 ~3 秒更新）：
  > *"Move your hand left and up. The bottle is nearby."*
  > *"Move your hand left. The bottle is very near."*
  > *"Your hand is very close, almost touching the bottle."*
- 随着手靠近，距离描述从 "some distance away" → "very near" → "almost touching"
- 对观众说明：这里同时考虑了**二维平面距离 + 深度估计（bounding box 面积比）**

---

### Step 5：手部到达物体，系统确认

**操作**：手完全覆盖瓶子（IoU > 0.3 或中心距离 < 100px）

**展示重点**：
- 系统播报：
  > *"Your hand is at the bottle. Can you confirm if this is correct?"*
- UI 出现 **Yes / No** 确认按钮

**点击 Yes**：
- 系统播报：*"Great, task complete!"*
- 演示成功结束 ✓

---

### （可选）Step 6：展示失败恢复机制

如果时间允许，点击 **No** 一次，展示自适应反馈：

- 系统说明：*"This might have been a depth issue. I'll guide you more carefully this time."*
- 系统自动提高 Confidence Threshold，重新引导
- 体现系统的**鲁棒性设计**

---

## 四、备用演示方案（若主演示出现技术问题）

| 问题 | 解决方案 |
|-----|---------|
| 摄像头无法识别瓶子 | 换用颜色更鲜艳的物品（红色苹果、黑色手机），或调整光线 |
| TTS 无声音 | 检查浏览器音频权限；备用：展示屏幕上的文字指令 |
| Groq API 超时 | 系统自动回退到 Rule-based 引导，**无需任何操作** |
| 摄像头方向导致 left/right 反转 | 在 Hardware Settings 中切换 Camera Facing 选项 |
| 整体服务崩溃 | 改为播放**预录制演示视频**（建议提前录制） |

---

## 五、演讲台词参考（关键节点）

**开场**：
> "AIris 是一个面向视障用户的实时视觉辅助系统。它的核心任务是：当用户想拿取某个物品时，通过摄像头追踪用户的手部位置和目标物体，然后用语音一步步引导用户的手到达物体。"

**展示 YOLO 时**：
> "我们使用 YOLO26s 进行实时物体检测，它基于 COCO 数据集预训练，覆盖了 80 类日常物品，包括瓶子、杯子、手机、笔记本电脑等。相比之前的 YOLOv8，YOLO26s 在 CPU 上推理速度提升了 43%，这对实时低延迟系统至关重要。"

**展示 MediaPipe 时**：
> "手部追踪使用 MediaPipe，它能实时检测 21 个手部关键点。我们根据手部边界框的中心位置与目标物体的相对坐标，计算出引导方向。同时，我们用 bounding box 的面积比来估算深度，判断手是否真正触碰到了物体，而不只是在同一 2D 平面上对齐。"

**展示引导时**：
> "每隔约 3 秒系统更新一次引导指令。引导逻辑完全基于规则（不依赖 LLM），确保低延迟。LLM 只用于解析用户的自然语言指令，提取目标物体名称。"

**结尾**：
> "整套系统从用户说出'Help me pick up the bottle'到最终手部到达物体，端到端延迟在 2 秒以内。系统支持全语音免手动操作，适合视障用户独立使用。"

---

## 六、与课程要求的对应说明（给自己参考）

| 课程要求 | AIris 实现 |
|---------|----------|
| Target object detection | YOLO26s，COCO预训练，实时检测 |
| Hand tracking / keypoint detection | MediaPipe Hands，21关键点 |
| Spatial relationship estimation | 2D 像素距离 + bounding box 面积深度估计 |
| Guidance policy | Rule-based 方向指令（left/right/up/down/forward/back）|
| Real-time pipeline | FastAPI + OpenCV + PyTorch，<2s 延迟 |
| Audio guidance | gTTS 语音输出 |
| Dataset preparation | COCO（物体检测）+ MediaPipe 预训练集 + 自制评估视频 |
| Performance evaluation | 延迟、检测成功率、引导精度（见 EvaluationReport.md）|

---

*文档创建：2026-04-08 | 演示对象：COMP5523 课程评审*
