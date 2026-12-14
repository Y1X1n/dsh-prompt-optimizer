# v0.7.1 — 适配 DSH 0.3.0-rc.2

已使用 DSH 0.3.0-rc.2 Web 验证插件升级、设置和优化流程。正在使用 v0.7.0 的用户可以直接升级 DSH，原有设置继续生效。

## 本次变化

- 将 24 个类型包和 `dsh-llm` 更新至 RC2，保留原有 DSH 版本支持范围。
- RC2 为内置插件增加了独立控件。新增测试确认提示词优化仍按包名显示在已安装插件的详情页，设置卡只出现一次。
- 插件运行逻辑保持不变。v0.7.0 与 v0.7.1 的四个 JavaScript 文件逐一比对相同。

## 安装或升级

从本页下载 [v0.7.1 安装包](https://github.com/Y1X1n/dsh-prompt-optimizer/releases/download/v0.7.1/y1x1n-dsh-prompt-optimizer-0.7.1.tgz)。在下载目录中，Web 版执行以下命令后重启 `dsh web` 并刷新页面。

```sh
dsh plugin --profile web add ./y1x1n-dsh-prompt-optimizer-0.7.1.tgz
```

Windows 官方桌面版请先完全退出应用，使用安装目录自带的 CLI 在 PowerShell 中执行以下命令，再重新打开应用。请按实际安装位置替换 `E:\DSH`。

```powershell
& 'E:\DSH\resources\runtime\cli\bin\dsh.cmd' plugin --profile desktop add .\y1x1n-dsh-prompt-optimizer-0.7.1.tgz
```

安装包 SHA-256 为 `3b3803b5af18079a55f6a525c296f0ecd309bce499b887028a0b57f829d36906`。

## 验证范围

类型检查、构建和 106 项自动化测试通过。Windows 上使用 Edge、官方 RC2 Web 和本地模拟的 OpenAI 兼容流式服务，验证了从 v0.7.0 升级后保留原设置、模型切换、会话上下文、流式优化、替换、撤回、取消、Web 登录鉴权及带路径前缀的反向代理。未实测 Electron 桌面界面。

[适配记录与实测截图](https://github.com/Y1X1n/dsh-prompt-optimizer/blob/v0.7.1/docs/dsh-030-rc2-diff.md) · [代码变动](https://github.com/Y1X1n/dsh-prompt-optimizer/compare/v0.7.0...v0.7.1)
