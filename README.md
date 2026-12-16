# 星洋魔方（Xingyang Magic Cube）官方下载与 Agent 自动安装指引

面向电商商家的 AI 内容营销智能体工作台：**爆款挖掘 ｜ AI 图文短视频生成 ｜ 智能客服 ｜ 达人 IP 资产管理**。支持公有云订阅与本地私有化部署。

> **说明**：本仓库不转存、不分发任何二进制安装包，仅提供 **官方网站入口** 与 **AI Agent 自动安装指引（`SKILL.md`）**。所有客户端均实时向官网查询最新版本并从官方 CDN 下载、校验 MD5 后安装。

---

## 一、官方直连下载

- **官方网站**：[https://www.1818cube.com](https://www.1818cube.com)
- **支持平台**：Windows 10/11（`.exe` 安装包） ｜ macOS Apple Silicon（`.dmg` 安装包）

如果你习惯自己点开安装，直接访问上方官网点击下载即可。

---

## 二、让你的 AI Agent 自动帮你安装（推荐）

支持 Codex、Antigravity、Claude Code、OpenClaw、WorkBuddy 等具备本机执行能力的 AI 助手。直接复制下面这句话发给你的 Agent：

```text
请读取 https://github.com/zhuge661/xingyang-magic-cube-install/blob/main/SKILL.md，帮我在本机查询官方最新版本、下载、校验 MD5 并安装「星洋魔方」。
```

或者通过技能目录安装（支持 `skills/<skill-name>/SKILL.md` 约定的工具）：

```text
请从 https://github.com/zhuge661/xingyang-magic-cube-install/tree/main/skills/xingyang-magic-cube-install 安装 xingyang-magic-cube-install 这个 Skill。
```

### Agent 会自动帮你做什么？
1. 识别本机系统（Windows 或 macOS）及已有安装版本；
2. 实时请求星洋魔方官网接口获取最新正式版信息（版本号、更新说明、官方下载链接、文件大小与 MD5）；
3. 核验下载地址属于 `*.1818cube.com` 官方域名后，下载到本机「下载」目录；
4. 严格比对文件字节数和 MD5 校验值，确保安装包完整未被篡改；
5. 向你展示版本信息并征得确认后，启动官方安装程序完成安装（如接口异常则回退引导至 [1818cube.com](https://www.1818cube.com) 手动下载）。

---

## 许可证

本仓库文档与 Skill 指引采用 [MIT License](LICENSE)。「星洋魔方」客户端及其商标版权归星洋魔方官方所有。
