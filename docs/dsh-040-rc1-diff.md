# DSH 0.4.0-rc.1 适配记录

2026-12-28，插件 v0.8.0。对应 [PR #25](https://github.com/Y1X1n/dsh-prompt-optimizer/pull/25)（贡献者 @mazongYY，关闭 [#24](https://github.com/Y1X1n/dsh-prompt-optimizer/issues/24)）。

在 DSH `0.4.0-rc.1` 下，v0.7.x 因 `engines.dsh` 仅到 `<0.4.0-0` 被判定 `incompatible-version` 而不加载。本版将类型基线与版本范围扩展到 0.4.0-rc.1，并按官方迁移指南把模型目录服务键改为冒号分隔的 `remote:models`（同时保留旧名与旧 RPC 回落），随后由维护者在本机隔离环境中对官方运行时用真实模型完成独立复测。

## 上游依据与兼容性结论

核对材料来自官方发布的 `@deepseek-ai/dsh@0.4.0-rc.1` npm 包（含 `docs/upgrade-guide/` 全部 27 篇 0.4 升级指南）与 `@deepseek-ai/cordis` 4.2.1 / 4.3.0 源码：

| 检查项 | 上游变动与本插件处理 |
| --- | --- |
| 关联服务键 `remote.models` → `remote:models` | 官方指南 `v0.4.0-alpha.1/cordis-associate-colon`：关联服务键由 `.` 改为 `:`（`remote:<namespace>`、`connection:authentication`、`uiSession:<name>`），属性访问 `ctx.remote.models` 保持点号不变；Cordis 4.3.0 的 `normalizeServiceName` 会把 `.` 归一成 `:`（过渡兼容，后续破坏性版本将移除，官方建议尽早改用 `:`）。`dsh-api-settings-controller` README 确认模型目录仍是 `models` namespace 下的 `catalog()`。本插件改为优先 `ctx.get('remote:models')`、缺席回落 `ctx.get('remote.models')`、两者都无再回落 `session/modelCatalog` RPC。 |
| 0.3 及更早宿主上的向后兼容 | Cordis 4.2.1 源码 `get(name, strict = true)` 直接按字符串键查 `this.ctx[symbols.isolate][name]`，找不到返回 `undefined`，不对 `:` 做任何特殊解析或抛错。因此 0.3 上 `ctx.get('remote:models')` 安全返回 `undefined` 后落到 `remote.models`（已在真实 0.3.0-rc.4 Web 上回归证实）。 |
| 插件用到的其他服务与注入 | Host `inject = ['llm']`，客户端 `inject = ['slots', 'connection', 'remote']` 均为单段服务名，不受关联键改名影响；其他 `ctx.inject`/`ctx.get` 键（`agentDefaultModel`、`settings`、`webStartup`、`webServer`、`httpServer`、`locale`、`modelDirectories`、`sessions`、`configForms`、`settingsScope`）均不含 `.`，无需改名；未使用 `connection.authentication` 或 `uiSession.*`。 |
| `cordis-std-timer`（`timer` → `std:timer`） | 本插件未注入 `timer`、未用 `ctx.timer` / `ctx.timeout()`，定时逻辑全部使用原生 `setTimeout` / `setInterval`，不受影响。 |
| `cordis-event-options`（`ctx.on/once` 第三参仅收对象） | 源码无 `ctx.on` / `ctx.once` 调用，不受影响。 |
| `llm-type-map-declarations` | 源码仅对 `'@deepseek-ai/cordis'` 做 `declare module`（槽位合并），无对 `'@deepseek-ai/dsh-llm'` 根入口的声明合并；`tsc --noEmit` 对真实 `dsh-llm@0.4.0-rc.1` 通过。 |
| `agent-carrier` / `agent-loop-create` / `auxiliary-models` 等其余指南 | 未使用 `agentCarrier`、`AgentLoop.create`、标题/时间线/翻译模型配置；27 篇 0.4 升级指南逐篇核对无其他波及面。 |
| 类型钉版与开发依赖 | `scripts/sync-types.mjs` 24 个钉版包、`devDependencies` 的 `dsh-client-ui-slots` 与 `dsh-llm` 全部钉 `0.4.0-rc.1`；`@deepseek-ai/cordis` 改为 `~4.3.0`（lock 解析 `4.3.0`）；`package-lock.json` 根版本同步为 `0.8.0`。上游 `dsh@0.4.0-rc.1` 的 `engines.node` 仍为 `^24.22.3 \|\| >=26.13.1`，与 0.3.0-rc.4 相同。 |
| `engines.dsh` 范围 | 新增 `>=0.4.0-rc.1 <0.5.0-0`，保留原有 `>=0.1.0-rc.7 <0.3.0-0 \|\| >=0.3.0-rc.1 <0.4.0-0`。semver 实测：`0.4.0-rc.1`、`0.4.0-rc.2`、`0.4.0` 匹配；`0.4.0-alpha.3`、`0.5.0-alpha.1` 不匹配。 |
| 自动化测试 | `test/upstream-contract.test.mjs` 的 `u7` 扩展为断言「新名命中后不再探测旧名 / 新名缺席才回落旧名 / 两者皆无才走旧 RPC / 目录拒绝或抛错时不换旧接口重试」。五套测试共 106 项检查全部通过（38 Host、25 提示词、29 控制器、6 槽位守卫、8 上游契约）。GitHub CI 在 `ubuntu-latest` 与 `macos-latest`（Node 24.22.3）均通过。 |

## 本地实测（真实模型 + 真实运行时，非模拟数据）

维护者在 Windows 上进行了完全隔离的两组端到端实测，**未触碰本机日常使用的 Web profile、桌面端 `desktop` profile 或 Electron 窗口界面**：

- **隔离方式**：在系统临时目录为两组测试分别新建独立 `DSH_HOME`（`home-040` 与 `home-030`），用官方 `@deepseek-ai/dsh@0.4.0-rc.1` 与 `@deepseek-ai/dsh@0.3.0-rc.4`（运行库自带 Node.js `v24.22.3`、pnpm `11.28.5`）通过 `dsh plugin --profile web add ./y1x1n-dsh-prompt-optimizer-0.8.0.tgz` 安装本版 tarball。两次安装均由宿主插件管理器正常完成，**无 `incompatible-version`**，`dsh.profile.bundles` 正常包含本插件。
- **进程与密钥**：以 `--no-open --port 0` 启动 `dsh web`（独立随机端口、`DSH_TELEMETRY_DISABLED=1`），浏览器自动化使用无头 Chrome（CDP 真实鼠标/键盘事件，不打开任何可见窗口、不抢占鼠标焦点）。模型走本机已在运行的 Magpie 网关（`provider: magpie`，`model: group/safely-deepseek`），密钥 `MAGPIE_GATEWAY_KEY` 只通过子进程环境变量传入，未写入测试新建文件、未出现在命令行参数中。测试结束后已终止全部临时服务与无头浏览器进程、删除临时目录。
- **模型说明**：所有模型探活、对话与优化均调用**真实模型**（非本地模拟 fixture）。

### 1. DSH 0.4.0-rc.1 Web 实测（17 项脚本断言全过 + 未登录 401 单独核对）

- **Host 与鉴权围栏**：Host 启动日志出现 `[dsh-prompt-optimizer] loaded, POST /dsh-prompt-optimizer/optimize`。未登录调用 `POST /dsh-prompt-optimizer/optimize` 与 `POST /dsh-prompt-optimizer/test-model` 均返回 `401`；携带登录 Cookie 但带跨站 `Origin: https://evil.example.com` 与 `Sec-Fetch-Site: cross-site` 返回 `403`；同源登录态提交空文本返回 `400`。
- **插件详情与设置卡**：插件详情显示 `当前版本 0.8.0`、状态 `运行中`。模型下拉 `select[aria-label="优化用模型"]` 列出 **70 项**（跟随会话默认 + 69 个模型，含 `magpie/group/safely-deepseek`），证明 `ctx.get('remote:models')` 在真实 0.4 生效。下拉选择 `magpie/group/safely-deepseek` 后持久化到 profile 的 `cordis.patch.yml`；点击「↻ 刷新」后仍为 70 项且选中保持；点击「测试连接」返回真实探活结果 `连接正常:magpie / group/safely-deepseek`（首次复测 `988ms`，截图当次 `2116ms`）。GitHub 链接 `href` 核对为 `https://github.com/Y1X1n/dsh-prompt-optimizer`（核对 `href`，未发起外跳）。测后将「优化用模型」重置回「跟随当前会话」以覆盖 `modelDirectories` 路径。
  - [查看设置卡与连接测试截图](screenshots/dsh-040-rc1-settings.png)
- **会话与上下文**：空草稿时「优化」按钮 `disabled=true`；输入第一轮消息「请记住暗号：蓝鲸7734。不要使用任何工具，只回复两个字：收到」后按钮启用；点击发送收到真实模型回复「收到」（模型未调用工具），会话内生成真实 `user` + `assistant` 历史。
  第二轮输入「帮我把这个暗号写成一句好记的提示语」点击「优化」，结果面板立即打开并流式完成，徽章显示 `magpie / group/safely-deepseek · 用时 32.5s`；产出内容明确围绕暗号「蓝鲸7734」改写。抓包核对发往 `/dsh-prompt-optimizer/optimize` 的请求体：`context` 为长度 2 的数组（`roles: ["user", "assistant"]`）且包含 `蓝鲸7734`，`sessionId` 非空，`provider: "magpie"`、`model: "group/safely-deepseek"` —— 证明 `ctx.sessions` 事件窗口与 `modelDirectories` 在 0.4 上均正常解析。
  - [查看携带上下文的优化结果截图](screenshots/dsh-040-rc1-optimize.png)
- **替换 / 撤回 / Esc**：点击「替换输入框」后优化稿成功回填进 composer；点击「撤回」后原稿恢复为 `帮我把这个暗号写成一句好记的提示语`；面板打开时按 Esc 正常关闭面板；重新发起优化并在流式进行中按 Esc，面板定格显示「已取消优化,以下为已生成的部分内容。」并保留已生成内容。以上过程中及全程结束时，插件自身 `console.warn` 为 **0 条**、`console.error` 为 **0 条**、未捕获异常 **0 条**。

### 2. DSH 0.3.0-rc.4 Web 回落回归（7 项断言全过）

在隔离的官方 `dsh@0.3.0-rc.4`（Cordis `4.2.1`）Web 上安装同一个 v0.8.0 tarball：

- 插件管理器正常安装启用（`engines.dsh` 同时兼容 0.3 与 0.4），设置卡显示 `0.8.0`。
- 模型下拉经「`remote:models` 未命中 → 回落 `remote.models`」列出全部 **70 项**模型；点击「↻ 刷新」后仍为 70 项。
- 「测试连接」真实模型探活返回 `连接正常:magpie / group/safely-deepseek(2553ms)`（见截图）。
- 新会话输入「帮我写一个 Python 函数计算斐波那契数列第 n 项」优化成功，徽章 `magpie / group/safely-deepseek · 用时 4.2s`；「替换输入框」与「撤回」均正常恢复原稿。
- 全程 `console.error` 为 **0 条**；仅在空会话尚无历史时打印两条预期的上下文降级 `console.warn`（按设计降级为不携带上下文，不影响优化）。

  - [查看 0.3.0-rc.4 回落回归截图](screenshots/dsh-030-rc4-v080-regression.png)

## 未覆盖边界

- 未启动 Electron 桌面窗口界面（本次验证覆盖 DSH Web 形态；贡献者另报告在其隔离 verify profile 中实测了桌面端随包 CLI 的 Web 形态，10.4s 产出优化稿并替换回填）。
- GitHub 外链核对了 `href` 指向正确仓库，未点击跳转外部网站。
- npm registry 当前 `latest` 仍为 `0.7.0`（v0.7.1 起仅发布 GitHub Release tarball，且本机 npm 未登录）；本版按 v0.7.1/v0.7.2 惯例发布 GitHub Release `.tgz`。README 已提示 DSH 0.4 用户使用 Release tarball 而非 npm 包名安装。

## 复查

```sh
npm ci --legacy-peer-deps
npm run sync:types
npm run typecheck
npm run build
npm test
npm pack
```
