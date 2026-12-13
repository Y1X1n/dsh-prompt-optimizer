# v0.7.0 — 适配 DSH 0.3.0-rc.1

升级到 DSH 0.3 后，在「插件 → 已安装插件 → 提示词优化」里打开设置。原有配置会继续生效，无需重新选择模型。

## 主要变化

- 接入新版插件管理页和模型目录，保留 DSH 0.2 和 0.1 的设置入口。
- 修复「测试连接」误报 409 的问题。未固定模型且没有当前会话时，插件会使用 DSH 的默认模型。
- 适配新版输入队列，优化期间显示进度条。
- 在 DSH 0.3 Web 上，只有登录的宿主所有者可以优化提示词和测试连接。反向代理使用 `/ui/` 等路径前缀时，两项功能都会保留该前缀。

## 安装或升级

下载 [v0.7.0 安装包](https://github.com/Y1X1n/dsh-prompt-optimizer/releases/download/v0.7.0/y1x1n-dsh-prompt-optimizer-0.7.0.tgz)，在下载目录执行与使用环境对应的命令。

**Web 版**

```sh
dsh plugin --profile web add ./y1x1n-dsh-prompt-optimizer-0.7.0.tgz
```

重启 `dsh web` 并刷新浏览器。DSH 0.3.0-rc.1 的 npm CLI 需要 Node.js `^24.22.3 || >=26.13.1`。

**Windows 官方桌面版**

完全退出应用，用安装目录中的 CLI 执行以下 PowerShell 命令。按实际安装路径替换 `E:\DSH`，安装后重新打开应用。

```powershell
& 'E:\DSH\resources\runtime\cli\bin\dsh.cmd' plugin --profile desktop add .\y1x1n-dsh-prompt-optimizer-0.7.0.tgz
```

安装包 SHA-256 为 `c5645ba501b2852812d15293c53961af5d95d208c3c5bd6dbcb2a87fe05d4fa0`。

## 验证范围

类型检查、构建和 105 项自动化测试通过。在官方 DSH 0.3.0-rc.1 和 0.2.2-rc.5 Web 上，使用本地模拟的 OpenAI 兼容服务验证了流式优化、替换、撤回和模型连接。0.1 仅验证模拟槽位注册，未实测 Electron 桌面界面。

[查看适配记录和实测截图](https://github.com/Y1X1n/dsh-prompt-optimizer/blob/v0.7.0/docs/dsh-030-rc1-diff.md) · [查看完整代码变动](https://github.com/Y1X1n/dsh-prompt-optimizer/compare/v0.6.7...v0.7.0)
