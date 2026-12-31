# Puresoft Chat

和朋友自在聊天，换台设备或切回 AI 工作台也能接着聊。

- **展示与 AI 工作台便捷安装门户**：[https://puresoft-org.github.io](https://puresoft-org.github.io)
- **全平台安装包下载中心**：[https://kr.puresoft.dpdns.org/chat/](https://kr.puresoft.dpdns.org/chat/)
- **Web 网页版直连**：[https://kr.puresoft.dpdns.org/chat/app/](https://kr.puresoft.dpdns.org/chat/app/)

---

## 全平台客户端与 Web 端

| 平台 | 形态与系统要求 | 现网入口 |
| :--- | :--- | :--- |
| **macOS 桌面端** | `DMG` 桌面客户端（macOS 12.0+ · Apple Silicon / Intel） | [前往下载](https://kr.puresoft.dpdns.org/chat/) |
| **Windows 桌面端** | `ZIP` 桌面客户端（Windows 10+ · x64） | [前往下载](https://kr.puresoft.dpdns.org/chat/) |
| **Android 移动端** | `APK` 手机客户端（Android 7.0+ · arm64） | [前往下载](https://kr.puresoft.dpdns.org/chat/) |
| **Web 网页版** | 免安装，浏览器直连即开即聊 | [打开网页版](https://kr.puresoft.dpdns.org/chat/app/) |

---

## AI 工作台官方插件

无需离开编辑器即可在侧边栏收发私聊与群聊消息、图文视频与表情包，或将 WebSocket Bot 直接桥接到本机 Agent 实时会话。

| 工作台 | 仓库 | 用途 | 一行安装命令 |
| :--- | :--- | :--- | :--- |
| **Google Antigravity** | [`agy-puresoft-chat`](https://github.com/puresoft-org/agy-puresoft-chat) | 右侧边栏（`Puresoft`）与全屏个人聊天面板 | `agy plugin install https://github.com/puresoft-org/agy-puresoft-chat` |
| **Google Antigravity** | [`agy-puresoft-chat-bridge`](https://github.com/puresoft-org/agy-puresoft-chat-bridge) | Sidecar 守护 + 桌面实时会话 Bot 桥接（`Puresoft Bot`） | `agy plugin install https://github.com/puresoft-org/agy-puresoft-chat-bridge` |
| **Tuanjie Cowork** | [`cowork-puresoft-chat`](https://github.com/puresoft-org/cowork-puresoft-chat) | 右侧栏个人聊天扩展（多工作区共享连接） | `codely extensions install https://github.com/puresoft-org/cowork-puresoft-chat --scope user --consent` |
| **Orca** | [`orca-puresoft-chat`](https://github.com/puresoft-org/orca-puresoft-chat) | 右侧栏个人聊天插件（零额外依赖、权限指纹确认） | `orca plugin install puresoft-org/orca-puresoft-chat` |

> **安全提示**：在现网客户端或网页版「设置 → 账号安全」生成 `psc_...` Personal Key（或复制 Bot 的 `psb_...` Token）后，请在插件面板内的密码框中粘贴登录，**切勿将密钥直接发送到与 AI 的对话消息中**。
