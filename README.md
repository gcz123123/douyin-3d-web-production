# 🎬 Douyin 3D Web Production Skill（抖音 / B 站可交互 3D 网页制作通用工作流）

一套**全工具通用**的「可交互 3D 网页作品」从 0 到 1 制作指南与 Agent Skill，融合 **Three.js + SparkJS（3D 高斯泼溅）+ AI 图生 3D（混元 3D / Tripo / Meshy）**，助你把任何脑洞和情绪做成能在浏览器里 60fps 实时游玩的电影级 3D 交互世界，并零马赛克录屏发布到抖音、小红书与 B 站。

> **不绑死任何特定 AI 工具**：无论你使用 **Cursor、Claude Code、Codex、Antigravity、Windsurf、Trae** 还是其他 AI 编程助手，都可以直接加载本仓库中的 [`SKILL.md`](./SKILL.md) 使用。

---

## ✨ 这套 Skill 帮你解决什么痛点？

1. **告别 AI 盲写“粗糙灰盒子”**：先建参考图与 360° 空间布局，再分阶段开发，每次大改强制实机视觉审片。
2. **解决 3D 高斯泼溅 + 高精度潮玩模型卡顿**：自带混元 3D/Tripo 原始 60MB `.glb` 压缩至 2～3MB 的标准规范，以及平面反射隔帧更新、按需软阴影、2x MSAA、Spark LoD 预算控制，笔记本显卡也能丝滑高帧率运行。
3. **3A 开放世界级第一人称手感**：1.66m 真人眼高、右键阻尼转头防误触、左键纯点交互、`F` 键锁鼠标准星 FPS、悬停交互提示牌、贴边滑行防卡墙、`E` 键工程线框彩蛋不与 `WASD` 冲突。
4. **彻底消灭暗场/粒子录屏马赛克**：给出 RTX 显卡 OBS `NVENC H.264 + CQP 16 + 60fps` 与浏览器零卡顿 `MediaRecorder` 双方案，以及剪映无损感导出参数。
5. **真诚克制的创作者发布规范**：零文字 3:4 画廊封面、结尾 3 秒工程线框彩蛋、合规 AI 声明与抖音安全引流方式。

---

## 📂 目录结构

```text
douyin-3d-web-production/
├── README.md        # 中文使用说明文档（本文件）
├── SKILL.md         # 标准 Agent Skill 主文件（含 YAML Frontmatter）
└── examples/
    └── spaceship_prompts.md  # 实战案例：《阿尔忒弥斯 · 圣诞深空号》3 阶段完整提示词模板
```

---

## 🚀 如何使用本 Skill？

### 方式一：作为 Agent Skill 安装（推荐）
将整个 `douyin-3d-web-production` 文件夹复制到你所用 AI 编程工具的 Skills 目录即可自动识别：
- **Antigravity**：放到工作区 `.agents/skills/douyin-3d-web-production/` 或全局 `~/.gemini/config/skills/douyin-3d-web-production/`
- **Claude Code / Cursor / Codex / Trae 等**：放到对应项目的 `.claude/skills/`、`.cursor/skills/` 或直接 `@SKILL.md` 引用

### 方式二：直接抄作业做自己的 3D 交互场景
打开 [`examples/spaceship_prompts.md`](./examples/spaceship_prompts.md)，准备 2～4 张你喜欢的电影/场景参考图，按里面的 **3 阶段通用提示词模板** 替换成你的主题，一步步喂给任意 AI 编程助手即可！

---

## 🛠️ 推荐技术栈（开源免费）
- **前端与渲染**：`Vite` + `Three.js (WebGL2)` + `@sparkjsdev/spark`
- **模型轻量化**：`@gltf-transform/cli`
- **AI 图生 3D**：腾讯混元 3D / Tripo3D / Meshy（任选）
- **高清录屏**：OBS Studio（`NVENC H.264 + CQP 16 + 60fps`）

---

## 📄 开源协议
MIT License — 欢迎免费学习、魔改与二次创作！如果对你有帮助，欢迎点一颗 ⭐ Star！
