# 更新日志

本文件记录 **astrbot_plugin_cucumber_applio_console（Applio 控制台）** 的公开版本变更。

> 本插件基于 GNU AGPL-3.0 协议开源，配套独立推理网关：[cucumber-applio-gateway](https://github.com/AkinoSa/cucumber-applio-gateway)。

---

## v1.0.4（2026-12-07）

### 优化与修复
- 在 `metadata.yaml` 中补充 AstrBot `v4.30+` 插件视图侧边栏声明（`views`）及插件市场分类（`category: 娱乐`），修复新版 WebUI 侧边栏显示为 `dashboard` 的问题。
- 优化 Kaggle 运行脚本中 `cloudflared` 二进制下载方式，改用 Python 标准库 `urllib.request` 与 `os.chmod` 替代 Shell `!wget` / `!chmod +x`，降低杀毒引擎启发式误报风险。

---

## v1.0.3（2026-11-29）

### 修复
- 修复在 Kaggle 网页手动取消排队或停机后（返回 `CANCEL_ACKNOWLEDGED` 等状态），WebUI 按钮仍长期锁定在「开机中...」无法重新点击的问题。
- 点击「刷新状态」或重新发起冷启动时强制绕过 60 秒状态缓存，实时同步官方停机状态并立即解锁按钮与轮询。

---

## v1.0.2（2026-11-27）

### 变更
- 重写公开版 `CHANGELOG.md`，清理早期原型阶段遗留日志，使更新记录与当前仓库保持一致。

---

## v1.0.1（2026-11-26）

### 变更与优化
- 优化插件简介与公开文档表述，统一使用 `astrbot_plugin_cucumber_applio_console` 与 `cucumber-applio-gateway` 仓库命名及统计标识。
- 递增版本号至 `1.0.1` 以适配 AstrBot 插件市场发布校验。

---

## v1.0.0（2026-11-26）

**首个正式公开发布版本**，基于现代 **Applio v2** 引擎架构重构，支持原生 WebUI 控制台与 **Kaggle 混合云算力调度**。

### 核心功能
- **AI 群聊翻唱**：支持 `/rvc 歌名` 与自然语言点歌（LLM 智能提取歌名、歌手、全曲/副歌与清唱/伴奏意图），内置多音源检索（网易云 / 酷狗 / 酷我 / QQ）与启发式自动选歌评分。
- **智能副歌裁剪与人声分离**：采用 `300~3400Hz` 人声带通能量包络、歌词重复定位与 `±2.5s` 句间换气吸附，默认提供 `10s` 候选缓冲区间（可配置 `0~30s`）并在分离后精挑完整乐句；本地支持 PyMSS 3HP，云端固定搭载 BS-Roformer 1297。
- **Applio v2 音色推理与真实卷积混响**：支持 RMVPE 音高检测、自动音准（`f0_autotune`）、共振峰调节、音质净化以及 8 参数 FFT 真实卷积混响（歌曲与 TTS 独立调音）。
- **TTS 拟人角色语音回复**：支持群聊 @Bot、关键词及引用消息快速朗读；动态读取 AstrBot `text_to_speech` 服务商列表，TTS 与翻唱模型/混响完全隔离。
- **原生 WebUI 控制台**：内置概览看板、RVC/TTS 双队列实时任务与历史回放、Applio 在线工作台、TTS 试音台、模型管理、混响调音、内置图文使用说明、插件设置与一键诊断；优化重启后首屏并发探测与骨架屏加载动画。
- **云地混合弹性架构**：支持纯本地 Docker 网关保底运行，并支持对接 Kaggle Dual Tesla T4 GPU（官方 API 一键冷启动、防重队列守护、闲置看门狗自动关机、云端离线平滑回退本地）。
- **多会话并发调度**：统一任务注册表（FIFO 队列、`task_id` 状态机、防重复提交、`/cover_status`、按用户取消）。
