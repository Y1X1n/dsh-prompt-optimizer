# v0.7.2 — 适配 DSH 0.3.0-rc.4

已使用本机 Web 端 DeepSeek Harness（DSH 0.3.0-rc.4）验证插件升级、设置与优化流程。正在使用 v0.7.1 的用户可以直接升级 DSH，原有设置继续生效。

## 本次变化

- 将 24 个类型包和 `dsh-llm` 更新至 RC4，`cordis` / `schemastery` 开发基线跟进 4.2.1 / 3.20.1，保留原有 DSH 版本支持范围。
- 核对 RC2 → RC4 的 102 个提交与发布产物：本插件使用的槽位、模型目录与 Web 鉴权接口均无变化，上游变化集中在自动电脑操作（CUA）、提问超时与 Chat 模式工具集。
- 插件运行逻辑保持不变。v0.7.1 与 v0.7.2 的四个 JavaScript 文件逐一比对相同。

## 安装或升级

从本页下载 [v0.7.2 安装包](https://github.com/Y1X1n/dsh-prompt-optimizer/releases/download/v0.7.2/y1x1n-dsh-prompt-optimizer-0.7.2.tgz)。在下载目录中，Web 版执行以下命令后重启 `dsh web` 并刷新页面。

```sh
dsh plugin --profile web add ./y1x1n-dsh-prompt-optimizer-0.7.2.tgz
```

Windows 官方桌面版请先完全退出应用，使用安装目录自带的 CLI 在 PowerShell 中执行以下命令，再重新打开应用。请按实际安装位置替换 `E:\DSH`。

```powershell
& 'E:\DSH\resources\runtime\cli\bin\dsh.cmd' plugin --profile desktop add .\y1x1n-dsh-prompt-optimizer-0.7.2.tgz
```

安装包 SHA-256 为 `d09e325ecd61e6059d90485e77da63bdd48bbeaab816a5e269a813d7016eadf8`。

## 验证范围

类型检查、构建和 106 项自动化测试通过。Windows 上使用 Edge、官方 RC4 CLI 和本机 Web profile（`~/.dsh/profiles/web`），配合本地模拟的 OpenAI 兼容流式服务，验证了插件升级到 0.7.2、插件详情与连接测试、流式优化、替换、撤回、Esc 取消、发送后关闭、会话上下文、Web 登录鉴权（401/403/200）以及 `--trusted-host` 域名访问。未调用付费模型，未实测 Electron 桌面界面。

[适配记录与实测截图](https://github.com/Y1X1n/dsh-prompt-optimizer/blob/v0.7.2/docs/dsh-030-rc4-diff.md) · [代码变动](https://github.com/Y1X1n/dsh-prompt-optimizer/compare/v0.7.1...v0.7.2)
