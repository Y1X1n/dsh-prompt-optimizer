# DSH 0.3.0-rc.1 适配记录

2026-12-13 对比了 [0.2.2-rc.5 到 0.3.0-rc.1 的官方源码](https://github.com/deepseek-ai/deepseek-harness/compare/dsh-v0.2.2-rc.5...dsh-v0.3.0-rc.1)，对应提交 `9c2670d3` 和 `bb6cdc38`。以下记录只涉及提示词优化插件。其他变更见[官方发布说明](https://github.com/deepseek-ai/deepseek-harness/releases/tag/dsh-v0.3.0-rc.1)。

## 插件 v0.7.0 的变化

| 范围 | 上游变化和插件处理 |
| --- | --- |
| 安装 | 旧插件的版本上限排除了 0.3 预发布版。现保留原版本范围，并从 `0.3.0-rc.1` 开始接受 0.3 系列。 |
| 设置 | 上游移除了 `ui-settings-plugins` 和 `settings.plugins.tab`。按[插件管理页的槽位声明](https://github.com/deepseek-ai/deepseek-harness/blob/dsh-v0.3.0-rc.1/packages/client/ui-plugin-manager/src/client/slot-contract.ts)，使用包名注册 `plugins.bundle.config`。设置仍按 `prompt-optimizer` 读取和写入。旧标签页和 0.1 的设置项分别按需注册。 |
| 详情页 | 宿主会在配置表单前显示包说明。增加中英文 `meta.detail` 和短说明，避免整份 README 占满页面及引用未打包的截图。 |
| 模型目录 | 按[官方迁移指南](https://github.com/deepseek-ai/deepseek-harness/blob/dsh-v0.3.0-rc.1/docs/upgrade-guide/v0.2.3-alpha.3/models-remote/guide.zh.md)调用 `remote.models.catalog()`。只有缺少该服务时才调用旧 RPC。鉴权失败和网络错误会直接显示。 |
| 模型选择 | 优先使用固定模型，其次是当前会话模型。两者均缺席时读取 `agentDefaultModel.currentSelection()`，与[宿主模型目录](https://github.com/deepseek-ai/deepseek-harness/blob/dsh-v0.3.0-rc.1/packages/api/settings-controller/src/models.ts)一致。修复了首个提供方没有可用模型时「测试连接」误报 409 的问题。 |
| 输入框和会话 | 两个 composer 槽位、`setDraft`、`phase: 'sending'` 和事件窗口仍可用。[待发送队列](https://github.com/deepseek-ai/deepseek-harness/blob/dsh-v0.3.0-rc.1/packages/client/ui-conversation/src/client/contract/input.ts)优先从 `useInput` 读取，旧宿主回退到会话快照。优化期间显示不定进度条。 |
| Web | 两个 POST 接口明确要求[宿主登录鉴权](https://github.com/deepseek-ai/deepseek-harness/blob/dsh-v0.3.0-rc.1/packages/host/webserver/src/index.ts)，在宿主传入身份时只接受 owner。保留旧版来源检查和 `--trusted-host`。客户端用相对路径保留反代前缀。 |
| 构建 | 钉住 24 个类型包和 `dsh-llm`。React 19 仍由宿主提供。按[动态插件包迁移说明](https://github.com/deepseek-ai/deepseek-harness/blob/dsh-v0.3.0-rc.1/docs/upgrade-guide/v0.2.3-alpha.2/client-packages-dynamic-plugins/guide.zh.md)从 `ui-slots/client` 加载真实工厂来测试槽位。 |

## 验证结果

Windows、Node.js 24.22.3、Edge 和 Playwright。通过 npm 安装两个官方 CLI，分别用独立的 `DSH_HOME` 和 Web profile 安装同一份插件包。两组测试均使用真实 DSH、pi-ai 适配器和本地模拟的 OpenAI 兼容流式服务。未调用付费模型，未启动 Electron 桌面界面。

- **RC1 会话**。空草稿按钮禁用，输入后可用。确认 SSE 逐段输出、替换、撤回、发送后关闭和 Esc 取消。发送一轮消息后再次优化，请求中包含该轮用户与助手的文本。[查看优化面板](screenshots/dsh-030-rc1-optimize.png)
- **RC1 设置**。插件详情页列出本地两个模型。改动写入测试 profile 的 `cordis.patch.yml`。测试连接依次返回默认模型 A、固定模型 B 和取消固定后的 A。[查看插件详情](screenshots/dsh-030-rc1-settings.png)
- **RC1 网络**。未登录请求返回 401，跨站来源返回 403，登录后两个接口均返回 200。经可信域名和 `/ui/` 前缀的本地 HTTP 反向代理复测，优化与探活均通过。开发探针也通过了登录和流式请求。
- **0.2.2-rc.5 回归**。确认走 `session/modelCatalog`，插件详情页能列出模型，连接测试、流式优化、替换和撤回通过。0.1 仅测试模拟槽位注册。

在仓库根目录复查自动化测试的命令如下。

```sh
npm ci --legacy-peer-deps
npm run sync:types
npm run typecheck
npm run build
npm test
npm pack
```

共 105 项通过，包括 38 项 Host、25 项提示词、29 项客户端控制器、5 项槽位和 8 项上游接口检查。
