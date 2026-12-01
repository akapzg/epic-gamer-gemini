<div align="center">

# 🎮 Epic Awesome Gamer
### (Gemini Enhanced Edition)

<img src="https://img.shields.io/static/v1?message=Python%203.12&color=3776AB&style=for-the-badge&logo=python&label=Build">
<img src="https://img.shields.io/static/v1?message=Gemini%204&color=4285F4&style=for-the-badge&logo=google&label=AI%20Model">
<img src="https://img.shields.io/github/license/akapzg/epic-gamer-gemini?style=for-the-badge&color=orange">
<img src="https://img.shields.io/github/actions/workflow/status/akapzg/epic-gamer-gemini/docker-publish.yml?label=Auto%20Claim&style=for-the-badge&color=2ea44f">

<p class="description">
  🍷 <b>优雅、智能、全自动</b>。<br>
  专为 Docker 部署优化的 Epic Games Store 免费游戏领取机器人。
</p>

</div>

---

## 📖 项目简介

**Epic Awesome Gamer (Gemini 版)** 是一款高度定制的自动化领取工具。它在原版基础上针对 **Gemini AI** 进行了深度优化，能够通过 AI 视觉识别完美绕过 hCaptcha 验证码，并支持多架构（x86/ARM64）部署。

本项目基于原作者 [**QIN2DIM/epic-awesome-gamer**](https://github.com/QIN2DIM/epic-awesome-gamer) 进行及其他二次开发的基础上，进一步优化和修复相关bug。在此特别感谢的开源贡献！

支持 [**Finb/Bark**](https://github.com/Finb/Bark)推送领取成功消息

---

## ✨ Gemini 版核心特性

*   **🚀 Gemini 4 官方/中转双兼容补丁**：内置 SDK 底层拦截，自动注入 `GEMINI_BASE_URL`、剥离旧版 `thinking_budget` 并统一适配 Gemini 4 `thinking_level`（默认 `MEDIUM`），支持多图 Base64 内联免 400。
*   **🛡️ 智能鉴权与 18+ 门禁恢复**：严格校验真实登录态，支持 `Welcome back` 记住账号一键恢复、自动跳过 2FA 提醒与 18+ 年龄验证遮罩（`Sign in to confirm your age` / `Continue`）。
*   **🔔 防风控错峰与精准 Bark 推送**：定时任务（北京时间周四 23:30、每日 12:00）自动随机错峰 `10~600` 秒；结账后严格核验商品页主按钮变为 `In Library`，仅对本次真实新入库的游戏推送 Bark，绝不误报。
*   **📸 自动化截图与 1080p 录屏调试**：关键节点自动截图并保留完整 `.webm` 操作录像，方便 Headless 排错。
*   **📦 深度 Docker 优化**：预集成 Camoufox 反指纹浏览器与 Xvfb，支持 `linux/amd64` 与 `linux/arm64` 一键部署。

---

## 🚀 部署指南 (Docker)

### 1. 准备环境
确保你的宿主机已安装 Docker 和 Docker Compose。

### 2. 配置环境变量
在项目根目录下创建一个 `.env` 文件，内容如下：

```env
# 核心账号 (必须关闭 2FA)
EPIC_EMAIL=your_email@example.com
EPIC_PASSWORD=your_password

# Gemini AI 配置 (默认直连 Google AI Studio 官方接口，也可填中转地址)
GEMINI_API_KEY=your_gemini_api_key
GEMINI_BASE_URL=https://generativelanguage.googleapis.com
GEMINI_MODEL=gemini-4-neon
GEMINI_THINKING_LEVEL=MEDIUM

# 推送配置
BARK_URL=https://api.day.app/your_bark_key

# (可选) 细分模型覆盖 (未设置时默认继承 GEMINI_MODEL)
# CHALLENGE_CLASSIFIER_MODEL=gemini-4-hydrogen
```

### 3. 一键部署 (最简单)
只需在你的服务器上执行以下命令，脚本会自动为你生成配置文件并拉取最新镜像启动：
```bash
wget https://raw.githubusercontent.com/akapzg/epic-gamer-gemini/main/setup.sh
sudo bash setup.sh
```

### 4. 多账号进阶部署
如果你有多个 Epic 账号，**强烈建议使用 Docker Compose 多开容器**。在工作目录创建 `docker-compose.yml`：
```yaml
version: '3.8'
services:
  # 账号 1
  epic-gamer-main:
    image: ghcr.io/akapzg/epic-gamer-gemini:latest
    container_name: epic_gamer_main
    env_file: .env.user1
    volumes:
      - ./volumes/user1:/app/app/volumes
    restart: unless-stopped

  # 账号 2
  epic-gamer-alt:
    image: ghcr.io/akapzg/epic-gamer-gemini:latest
    container_name: epic_gamer_alt
    env_file: .env.user2
    volumes:
      - ./volumes/user2:/app/app/volumes
    restart: unless-stopped
```

---

## 🛠️ 运维与调试

### 调试与记录
程序会在每次领取流程的关键节点自动保存排错资料：
*   **截图 (`volumes/screenshots/`)**：遇到无法点击、弹窗阻挡或免结账直接成功等特殊情况时，自动拍下案发现场。
*   **录像 (`volumes/record/`)**：保留完整的浏览器操作 `.webm` 录像（每次任务结束前会额外延迟 3 秒记录最终成功画面）。

> 💡 **智能存储管理**：程序自带自动清理机制。**每次定时任务启动前**，会自动删除超过 `30 天` 的旧截图，以及超过 `30 天` 的历史录像，彻底免除服务器磁盘爆满的后顾之忧！

### 数据持久化说明
请确保挂载了本地目录至容器的 `/app/app/volumes`，它包含：
*   免密登录上下文缓存（防封号核心）
*   运行日志与错误堆栈
*   调试截图与操作录像

---

## ⚠️ 免责声明

* 本项目仅供学习与技术交流使用。
* 使用自动化脚本可能违反 Epic Games 服务条款，风险自负。

---

<div align="center">
<b>Enjoy your free games! 🎮</b>
</div>
