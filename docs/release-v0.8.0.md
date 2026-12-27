# v0.8.0 — 适配 DSH 0.4.0-rc.1

适配 DSH **0.4.0-rc.1**，解决 v0.7.x 在 0.4.0-rc.1 下因 `engines.dsh` 版本范围不含 0.4 被判 `incompatible-version` 而不加载的问题（#24）。已在隔离环境的官方 DSH `0.4.0-rc.1` Web 上用**真实模型**完成端到端复测，并在隔离的 `0.3.0-rc.4` Web 上完成回落回归。

## 升级提醒（DSH 0.4 用户必看）

- **请先装 v0.8.0，再升级 DSH 到 0.4.0-rc.1**（或升级后立刻安装本版）。v0.7.x 不支持 `0.4.0-rc.1`，升级 DSH 后不装新版会处于「已启用但未加载」状态。
- **请从本页下载 `.tgz` 安装包安装**。npm registry 当前 `latest` 仍为 `0.7.0`（v0.7.1 起仅发布 GitHub Release），直接按包名从 npm 安装会装到 `0.7.0` 并在 DSH 0.4 上无法加载。

## 本次变化

- 24 个类型包、`dsh-llm` 和 `dsh-client-ui-slots` 钉版升至 `0.4.0-rc.1`，`cordis` 开发基线升至 `~4.3.0`，`package-lock.json` 同步。
- `engines.dsh` 新增 `>=0.4.0-rc.1 <0.5.0-0`，保留原有 `0.3.x` 等支持范围不变。
- 客户端模型目录按 0.4 官方关联服务键规范改为优先 `ctx.get('remote:models')`，缺席时回落 `remote.models`，两者都没有才走旧 `session/modelCatalog` RPC；`.catalog()` 调用方式不变。
- 对照官方 0.4 全部 27 篇升级指南核查，其余破坏性变更（`ctx.on/once` 布尔参数、`timer` 服务改名、`agents.create` 等）本插件均未使用。补充 `u7` 契约测试覆盖新旧服务键与旧 RPC 的优先级。

## 安装或升级

从本页下载 [v0.8.0 安装包](https://github.com/Y1X1n/dsh-prompt-optimizer/releases/download/v0.8.0/y1x1n-dsh-prompt-optimizer-0.8.0.tgz)。

Web 版（npm CLI）在下载目录执行以下命令，然后重启 `dsh web` 并刷新页面：

```sh
dsh plugin --profile web add ./y1x1n-dsh-prompt-optimizer-0.8.0.tgz
```

Windows 官方桌面版请先完全退出应用，使用安装目录自带的 CLI 在 PowerShell 中执行以下命令，再重新打开应用。请按实际安装位置替换 `E:\DSH`，并确认应用本身已升级到包含 DSH `0.4.0-rc.1` 的版本：

```powershell
& 'E:\DSH\resources\runtime\cli\bin\dsh.cmd' plugin --profile desktop add .\y1x1n-dsh-prompt-optimizer-0.8.0.tgz
```

安装包大小 `92,331` 字节，SHA-256 为 `c68ba61f22a75265f00c9134df7c2cb04152936c72fde127bb57fd6b792ea8d2`。

## 验证范围

类型检查、构建和 106 项自动化测试通过；CI 在 `ubuntu-latest` 与 `macos-latest`（Node 24.22.3）通过。维护者在本机完全隔离的临时 `DSH_HOME`（不触碰日常 profile，测试后已清理）中以官方 `dsh@0.4.0-rc.1` Web 运行时、Node 24.22.3、无头 Chrome 和真实模型（本机 Magpie 网关 `group/safely-deepseek`）完成 17 项端到端断言（另有未登录 401 单独核对），全部通过、插件零告警零 console error：

- 插件详情 `v0.8.0`、设置卡渲染、模型目录经 `remote:models` 列出 70 项、固定模型与刷新、真实「测试连接」探活（截图当次 2116ms）、GitHub 链接 `href` 正确；
- 空草稿禁用按钮、流式优化（32.5s 产出）、**携带会话上下文**（抓包确认请求 `context` 含上一轮 user/assistant 真实对话）、替换输入框、撤回恢复原稿、Esc 关闭面板与流式中 Esc 取消；
- 未登录 401、跨站 403、同源空文本 400。另在隔离的官方 `dsh@0.3.0-rc.4` Web 上回归通过 `remote.models` 回落（70 项）、刷新、连接测试（2553ms）、优化（4.2s）、替换与撤回（7/7）。贡献者另在其隔离 profile 实测桌面端随包 CLI 的 Web 形态（10.4s 出稿）。

未启动 Electron 桌面窗口界面（本次实测为 Web 形态），GitHub 外链核对了 `href` 未点击外跳；未调用模拟模型冒充真实验收。

[适配记录与实测截图](https://github.com/Y1X1n/dsh-prompt-optimizer/blob/v0.8.0/docs/dsh-040-rc1-diff.md) · [代码变动](https://github.com/Y1X1n/dsh-prompt-optimizer/compare/v0.7.2...v0.8.0)
