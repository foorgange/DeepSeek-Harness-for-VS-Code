# DeepSeek Harness for VS Code

foorgange 的个人 fork：在 VS Code 中使用 DeepSeek Harness，支持编辑器标签页聊天、`@dsh`、Web 端双向同步与回合级 Git 回退。

<p align="center">
  <a href="README.en.md">English</a> | <a href="README.md">简体中文</a>
</p>

<p align="center">
  <img src="media/icon.svg" width="72" height="72" alt="DeepSeek Harness for VS Code">
</p>

<p align="center">
  <a href="https://github.com/foorgange/DeepSeek-Harness-for-VS-Code/releases"><img src="https://img.shields.io/badge/version-0.12.6-2563EB?style=flat-square&labelColor=555555" alt="Version: 0.12.6"></a>
  <a href="https://marketplace.visualstudio.com/items?itemName=foorgange.dsh-vscode-pro"><img src="https://img.shields.io/badge/VS%20Code-%5E1.90.0-007ACC?style=flat-square&logo=visualstudiocode&logoColor=white" alt="VS Code: ^1.90.0"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-22C55E?style=flat-square" alt="License: MIT"></a>
  <a href="https://github.com/foorgange/DeepSeek-Harness-for-VS-Code"><img src="https://img.shields.io/badge/platform-Windows%20%7C%20macOS%20%7C%20Linux-181717?style=flat-square" alt="Platform: Windows, macOS, Linux"></a>
</p>

<p align="center">
  <a href="#安装">安装</a> ·
  <a href="#功能">功能</a> ·
  <a href="#兼容性与设置">兼容性</a> ·
  <a href="#开发">开发</a> ·
  <a href="#更新日志">更新日志</a> ·
  <a href="#相关链接">相关链接</a>
</p>

> **Fork 说明**
>
> 本仓库是 [NEXTINDIE/DeepSeek-Harness-for-VS-Code](https://github.com/NEXTINDIE/DeepSeek-Harness-for-VS-Code) 的个人 fork，不是上游主仓库。它在原版基础上包含个人定制，部分改动已通过 PR #3–#6 回馈上游。
>
> Fork 网络的贡献者统计可能显示异常，完整记录见 [Insights → Contributors](https://github.com/foorgange/DeepSeek-Harness-for-VS-Code/graphs/contributors)。

## 功能

| 能力 | 说明 |
|---|---|
| **会话界面** | 侧边栏按工作区管理会话，支持搜索与折叠；每个会话可在编辑器标签页中独立打开 |
| **原生 Chat 参与者** | 在 VS Code 原生 Chat 面板中输入 `@dsh`，支持 `/new`、`/session <ID>`、`/preset <name>` |
| **Web 端双向同步** | 同步会话历史、模型、推理等级、权限预设、工作区和任务进度 |
| **回合级 Git 回退** | 通过检查点还原工作区，先展示逐文件 diff，支持 `/undo`、`/redo`、`/checkpoints` |
| **设置面板** | 提供通用、模型、Agent 预设、插件、技能和服务器六个标签页，与 Web 端设置同步 |
| **其他能力** | 生成 SCM 提交信息、运行中插话、实时队列、长历史回放、中英文界面与减少动效适配 |

## 安装

### 方式一：VS Code 扩展市场

在扩展视图搜索 `DeepSeek Harness`，发布者为 `foorgange`；也可以直接打开 [Marketplace 页面](https://marketplace.visualstudio.com/items?itemName=foorgange.dsh-vscode-pro)。

### 方式二：安装 VSIX

从 [Releases](https://github.com/foorgange/DeepSeek-Harness-for-VS-Code/releases) 下载最新 `.vsix`，然后选择：

VS Code → 扩展 → 右上角 `...` → **从 VSIX 安装**。

### 运行要求

- VS Code `^1.90.0`
- 可用的 DeepSeek Harness 服务端
- 扩展默认尝试自动启动 `dsh web`；找不到 `dsh` 时回退到 `npx --yes @deepseek-ai/dsh@latest`

## 使用

1. 打开一个文件夹，扩展会把它作为 DSH 工作区。
2. 点击活动栏或辅助侧栏的 DeepSeek Harness 图标，使用 `+` 新建会话。
3. 在编辑器标签页中对话，或在原生 Chat 面板输入 `@` 并选择 `dsh`。
4. 点击齿轮按钮打开设置面板，切换语言或管理模型、预设和插件。

## 快捷键

| 操作 | 快捷键 |
|---|---|
| 发送消息 | `Enter`，`Shift+Enter` 换行 |
| 插话并打断当前回合 | `Ctrl+Enter`，macOS 为 `Cmd+Enter` |
| 停止回复 | 输入框右侧按钮 |

## 兼容性与设置

扩展同时支持两代 dsh 协议，并通过能力探测自动选择：

- **dsh 0.1.1**：点号路由，`events.mux` 与 `events.host`，无鉴权。
- **dsh 0.1.5+**：斜杠路由，单条 `remote.mux` 复用流，`/api` 路由要求浏览器会话 Cookie。

正常情况下无需修改配置，仅在排障时使用以下设置：

| 设置项 | 说明 |
|---|---|
| `dsh.protocol` | 默认 `auto`，探测服务端实际支持的协议；可强制设为 `legacy` 或 `modern` |
| `dsh.deriveAuthFromCredentials` | 默认开启。当服务端由外部终端启动时，仅从 `<DSH_HOME>/.credentials.yaml` 读取 `client-connection/browser-session` 一条记录，并为本地回环地址签发 Cookie；该 Cookie 只发往同一本地服务端。关闭后禁止读取该文件 |
| `dsh.authToken` | 高级排障选项，手动指定完整浏览器会话 Cookie，覆盖其他鉴权方式；正常使用留空 |

## 开发

需要 Node.js 与 npm：

```bash
npm install
npm run typecheck
npm test
npm run build
npm run package
```

`npm run package` 会构建扩展并将 `.vsix` 输出到 `Releases/`。

## 更新日志

<details>
<summary>展开近期更新</summary>

| 版本 | 主要变化 |
|---|---|
| **0.12.6** | 协议探测改为多候选端点，避免单个端点改名导致误判；网关错误补充方法名；增加协议探测离线测试 |
| **0.12.5** | 支持 dsh 0.1.5，同时保留 dsh 0.1.1；增加双协议自动探测、本地 Cookie 派生与手动鉴权设置；修复会话跟随、连接重试、检查点等兼容问题 |

完整记录见 [CHANGELOG.md](CHANGELOG.md)。

</details>

## 相关链接

- [Fork 仓库](https://github.com/foorgange/DeepSeek-Harness-for-VS-Code)
- [上游仓库](https://github.com/NEXTINDIE/DeepSeek-Harness-for-VS-Code)
- [DeepSeek Harness](https://github.com/deepseek-ai/deepseek-harness)
- [Marketplace](https://marketplace.visualstudio.com/items?itemName=foorgange.dsh-vscode-pro)
- [Releases](https://github.com/foorgange/DeepSeek-Harness-for-VS-Code/releases)
- [上游 PR 列表](https://github.com/NEXTINDIE/DeepSeek-Harness-for-VS-Code/pulls)

## 许可证

[MIT License](LICENSE)
