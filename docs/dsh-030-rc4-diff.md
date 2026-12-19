# DSH 0.3.0-rc.4 适配记录

2026-12-20，插件 v0.7.2。在 Windows 上对比了 [DSH RC2 与 RC4 的代码](https://github.com/deepseek-ai/deepseek-harness/compare/dsh-v0.3.0-rc.2...dsh-v0.3.0-rc.4)，对应提交 `3c8592f5` → `181d6850` → `22a53e17`，共 102 个提交，中间包含 [RC3](https://github.com/deepseek-ai/deepseek-harness/releases/tag/dsh-v0.3.0-rc.3) 和 [RC4](https://github.com/deepseek-ai/deepseek-harness/releases/tag/dsh-v0.3.0-rc.4)。

## 兼容性结论

v0.7.1 已覆盖 RC3、RC4 的版本范围，现有用户可以直接升级 DSH。v0.7.2 将开发依赖和自动化测试对齐 RC4，并直接更新了本机的 Web 端 DeepSeek Harness。v0.7.1 与 v0.7.2 打包后的四个 JavaScript 文件逐一校验相同，配置格式与 `engines.dsh` 范围均保持不变。

RC3、RC4 的上游变化集中在自动电脑操作（CUA）默认启用与投屏虚拟指针、阻塞式提问超时、Chat 模式的工具集收窄，以及 Bash 工具可省略 `description` 参数；vendor 升级到 cordis 4.2.1、schemastery 3.20.1、cosmokit 1.10.1。

| 检查项 | 上游变动与处理 |
| --- | --- |
| 插件管理 | `plugins.bundle.config` 的声明与运行时寻址不变，第三方插件详情页继续按包名渲染设置。`plugins.item.control` 仍只供内置插件使用。 |
| 输入框与模型 | 对比两个标签的 `ui-conversation`、`ui-slots`、`ui-settings`、`ui-plugin-manager`、`settings-controller`、`session-controller` 和 `host/webserver`：源码、类型与包清单均没有变化。 |
| 槽位与接口目录 | 客户端槽位目录只新增 `app-cast.overlay`，`conversation.composer` 增加 CUA 首次使用提示占用者；Host 接口目录新增 app-cast overlay 与 user-questions 的 `watchTimeout` / `holdTimeout`。插件使用的槽位和远端接口没有变化。 |
| npm 产物 | 24 个类型包、`dsh-llm` 和 `dsh` 共 26 个发布的包逐一比对：其中 25 个包的 `lib/` 产物逐字节相同（`package.json` 只有版本号和 `cordis ~4.2.1` / `schemastery ~3.20.1` 依赖线变化）；`dsh-api-remotes` 的 `lib/client.js` 只新增 user-questions 超时端点，`.d.ts` 不变。`dsh` CLI 只有文档更新。 |
| 测试 | 24 个类型包及 `dsh-llm` 更新至 RC4，`cordis`、`schemastery` 开发基线跟进 4.2.1 / 3.20.1。106 项自动化测试全部通过，含 38 项 Host、25 项提示词、29 项客户端控制器、6 项槽位和 8 项上游接口检查。 |

## 本地实测

直接在本机 Web 端 DeepSeek Harness（`~/.dsh/profiles/web`）上验证：用官方 `@deepseek-ai/dsh@0.3.0-rc.4` CLI（Node.js 24.22.3）、Edge 和 Playwright。profile 依赖先由 pnpm 11 重装，再用 `dsh plugin --profile web add` 把插件从 0.3.17 升到 0.7.2。模型请求通过本次启动的临时 `--patch` overlay 指向本机模拟的 OpenAI 兼容流式服务（`po-local / local-a`、`local-b`），未改写 profile 的持久配置，未使用外部付费模型，未运行 Electron 桌面界面。

- **升级和设置**　Host 启动日志出现 `[dsh-prompt-optimizer] loaded, POST /dsh-prompt-optimizer/optimize`。插件详情页显示 v0.7.2，设置卡完整渲染；「测试连接」依次返回 `连接正常:po-local / local-a(138ms)` 和 `(140ms)`。[查看设置页](screenshots/dsh-030-rc4-settings.png)
- **会话**　空草稿禁用优化按钮，输入后启用；点击后可见进度条与流式中间态，约 0.9 秒产出「请用三条要点总结这份报告，并标明每项结论的依据。」，徽章为 `po-local / local-a · 用时 0.9s`。替换输入框、撤回、Esc 取消均正常。发送一轮对话后再优化，请求包含 `<conversation-context>` 中的上一轮用户消息和助手回复；替换后点击发送，结果面板立即关闭。[查看优化结果](screenshots/dsh-030-rc4-optimize.png)
- **网络**　优化、测试连接两个接口未登录时均返回 401；登录后跨站 Origin 和 `Sec-Fetch-Site: cross-site` 均返回 403；同源调用测试连接返回 200，空文本优化返回 400，有效文本返回 200 与 `wellFormed: true` 的 SSE `done`。伪造 Host 返回 403。用 `--trusted-host po.local.test` 启动后，以该域名登录并调用两个接口均成功，未声明域名与「可信域名 Host + 跨站 Origin」仍返回 403。浏览器控制台零 error、零未捕获异常。

## 复查

```sh
npm ci --legacy-peer-deps
npm run sync:types
npm run typecheck
npm run build
npm test
npm pack
```
