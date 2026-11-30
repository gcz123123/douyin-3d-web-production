---
name: douyin-3d-web-production
description: >-
  Tool-agnostic end-to-end production workflow for creating interactive 3D web
  experiences (Three.js + SparkJS Gaussian Splatting + AI Image-to-3D) for
  Douyin, Xiaohongshu, and Bilibili. Covers art-first reference gathering,
  visual frame auditing, WebGL performance optimization, 3A first-person UX,
  zero-mosaic 60fps recording, and authentic creator publishing.
---

# 抖音 / B 站 3D 交互网页制作通用实战技能

## 1. 美术先行与强制视觉审片流程
1. **中文目录规范**：项目下统一建 `01_策划与分镜`、`02_交互网页工程`、`03_3D与高斯素材`、`04_音效与配乐`、`05_录屏与成片`。
2. **参考图先行（严禁盲写布局）**：动代码前先归档室内色调、外景比例、主天体/光影参考图，并随分阶段任务书一起喂给 AI 编程工具。
3. **强制实机视觉审片**：绝不只信构建日志，每次大改后必须读取渲染截图或打开浏览器实测，重点核查：
   - 光源物理方向（如受光地球的主太阳必须在画外斜侧，不可与背光冲突）；
   - `9:16` 与 `16:9` 双画幅下主角与地面道具无遮挡；
   - 360° 漫游时后半区无空白平墙、玩偶无穿模/无“站军姿”、布料交互自然无尖角。

## 2. Three.js + SparkJS + AI 3D 资产性能与手感标准
- **兼容技术栈**：`Vite + three@0.180.0 + @sparkjsdev/spark@2.4.0`（WebGL2，不用 WebGPURenderer）；`dyno` `worldModifier` 初始化预编译，运行期仅更新 uniform。
- **AI 图生 3D 资产轻量化**：混元 3D / Tripo / Meshy 生成的原始高模（通常 50–80MB）存 `03_3D与高斯素材`，进网页前必经 `@gltf-transform` 减面至 ~3.5–4.5 万面 + 1024 WebP 贴图（单文件 2–3MB）。
- **实时高帧率保护**：平面 `Reflector` 降清至 `256×144` 并每 3 帧更新一次；主暖光软阴影按需重算（静止时不重绘）；后处理 `2x MSAA`；Spark LoD 预算桌面 `140,000`。
- **3A 开放世界第一人称手感**：站立眼高 `1.66m`、下蹲 `0.78m`、开阔过道出生；右键按住阻尼转头 + 左键纯点交互 + `F` 切锁鼠标准星 FPS；悬停/瞄准浮现眼前交互提示牌；`WASD` + `Shift` + 柔和贴边滑行防卡墙；工程线框绑 `E` 键不与 `W` 冲突。
- **电影级双色布光**：压低全局底光 35% 拉开暗部层次，用冷色窗外边缘光 × 暖色室内光斑岛形成双色对撞，爆炸/交互配 0.35s 瞬时闪光。

## 3. 零马赛克 60fps 录屏与发布规范
- **OBS 硬件直录金标准**：编码器选显卡硬件编码（如 `NVIDIA NVENC H.264`）+ 速率控制改 **`CQP 16`** + `60fps` + `.mp4`（剪映导出 `1080P / 60fps / H.264 / 码率更高 / SDR`）；录屏前按 `H` 隐藏 UI，OBS 画面按 `Ctrl+F`（横屏）或 `Ctrl+D`（竖屏）居中。
- **浏览器脚本自动录屏**：用 `canvas.captureStream(60)` 合并 `AudioContext.createMediaStreamDestination()` 音频流，**`MediaRecorder.start()` 禁设 timeslice**（避免主线程周期性微卡顿），录完一次性下载再经 `ffmpeg` 转码。
- **平台发布与真实语感**：保持真诚克制、零营销味，报清“可交互 3D”、工具栈与实测帧率；封面严格无字 3:4；发布页主动勾选「AI 生成」声明；抖音评论区绝不发外链，改引导进主页粉丝群体验。

## 4. 附注：如果本机用 CLI 非交互托管开发（可选）
- 若使用 Windows 本地 CLI 工具（如 Codex CLI 等）后台自动执行：勿用 `Start-Process` 嵌套启动以免被 Windows Job Object 回收，且通过管道传完 prompt 后关闭 stdin 防止死等。
