# DSH 0.3.0-rc.2 适配记录

2026-12-14，插件 v0.7.1。在 Windows 上对比了 [DSH RC1 与 RC2 的代码](https://github.com/deepseek-ai/deepseek-harness/compare/dsh-v0.3.0-rc.1...dsh-v0.3.0-rc.2)，对应提交 `bb6cdc38` 和 `3c8592f5`。其他上游变动见 [RC2 发布说明](https://github.com/deepseek-ai/deepseek-harness/releases/tag/dsh-v0.3.0-rc.2)。

## 兼容性结论

v0.7.0 已覆盖 RC2 的版本范围，现有用户可以直接升级 DSH。v0.7.1 将开发依赖和自动化测试对齐 RC2。两个版本打包后的四个 JavaScript 文件逐一校验相同，配置格式与 `engines.dsh` 范围均保持不变。

| 检查项 | 上游变动与处理 |
| --- | --- |
| 插件管理 | RC2 增加 [`plugins.item.control`](https://github.com/deepseek-ai/deepseek-harness/blob/dsh-v0.3.0-rc.2/packages/client/ui-plugin-manager/src/client/slot-contract.ts#L167-L174)，内置插件按条目 ID 显示控件。[第三方插件详情页](https://github.com/deepseek-ai/deepseek-harness/blob/dsh-v0.3.0-rc.2/packages/client/ui-plugin-manager/src/client/PluginManagerPage.tsx#L898) 仍用包名查找 `plugins.bundle.config`。本插件继续按包名注册，设置仍存于 `prompt-optimizer`。 |
| 输入框与模型 | 对比两个标签的 `ui-conversation`、`ui-slots`、`settings-controller` 和 `webserver` 源码，插件使用的接口没有变化。会话面板的折叠规则调整不影响读取近期消息。 |
| 测试 | 24 个类型包及 `dsh-llm` 更新至 RC2。新增 `s6`，用实际 `SlotCore` 验证内置控件与第三方设置同时存在时只有一张优化设置卡。加强 `u4`，检查 npm 发布的插件管理页面按包名渲染设置。 |

## 本地实测

在独立的 `DSH_HOME` 中运行官方 `@deepseek-ai/dsh@0.3.0-rc.2`，使用 Node.js 24.22.3、Edge 和 Playwright。模型请求通过 DSH 的 pi-ai 适配器发送到本机模拟的 OpenAI 兼容流式服务。未使用外部付费模型，未运行 Electron 桌面界面。

- **升级和设置**　同一个 Web profile 先安装 v0.7.0，预设固定模型 B，再安装 v0.7.1。升级前后 `cordis.patch.yml` 的 SHA-256 相同。测试连接依次返回保留的 B、默认 A、重新固定的 B 和取消固定后的 A。[查看设置页](screenshots/dsh-030-rc2-settings.png)
- **会话**　空草稿禁用优化按钮。输入后可见进度条和流式结果，替换、撤回、发送后关闭、再次优化和 Esc 取消均正常。下一轮优化请求包含上一轮的用户消息和助手回复。[查看优化结果](screenshots/dsh-030-rc2-optimize.png)
- **网络**　优化、测试连接两个接口均在未登录时返回 401，跨站请求返回 403，登录后同源调用返回 200。经 `--trusted-host` 允许的本地反向代理访问时，两个请求都保留了 `/ui/` 前缀并返回 200。

## 复查

```sh
npm ci --legacy-peer-deps
npm run sync:types
npm run typecheck
npm run build
npm test
npm pack
```

106 项自动化测试全部通过，包括 38 项 Host、25 项提示词、29 项客户端控制器、6 项槽位和 8 项上游接口检查。
