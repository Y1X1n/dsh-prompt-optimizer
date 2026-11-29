# v0.6.7 — 修复反代 + 自定义域名部署下所有请求 403(issue #22)

**结论先行**:反代(TLS 终止)+ 自定义域名部署时,即使按 dsh 的 `--trusted-host` 声明了域名,插件的 optimize / test-model 仍会 403。根因是插件自带的 Host 围栏只认「回环地址」与「socket 本地地址:端口」,没有接入 core 已经提供给所有插件的统一可信 authority 来源。本版读取 core 的 `webStartup.trustedHosts` 并入围栏白名单,并保留 `Origin === Host` 同域检查;未声明域名的请求行为不变。无新增配置项。

## 变更

### 修复(issue #22)

- **根因**:`assertTrustedOrigin` 的白名单只有两类——Host 是回环名(`localhost` / `127.0.0.1` / `[::1]`),或 `host:port` 与 `req.socket.localAddress:localPort` 字面相等。经 TLS 终止反代访问时,Host 是公网域名(如 `dsh.nas.rockrock.top`),socket 本地地址是 `127.0.0.1:3080`,两者永不相等,所以用户已正确配置 `--trusted-host` 仍必然 403。
- **修复**:通过可选 `ctx.inject(['webStartup'])` 读取 core 的 `webStartup.trustedHosts`(即 `dsh --trusted-host` 的落点,与 `dsh-client-connection` 的 `/api` 围栏同源),Host 命中声明时放行:
  - 带端口条目(`host:port`)精确匹配该 authority;
  - 无端口条目(`host`)匹配任意端口;
  - Host 与条目都按**监听协议**归一(`webServer.protocol`),`:80` / `:443` 默认端口、大小写与冗余端口不影响结论;Origin 同域判定同样按 Origin 的 scheme 归一(与 core 的 `isTrustedApiRequest` / `isSameAuthorityOrigin` 同口径);
  - 非 bare `host[:port]` 的声明条目(userinfo / 路径 / 悬空冒号等)丢弃并告警,与 core 的加载期校验一致。
- **安全边界不变**:`Origin === Host` 的同域检查仍在最前,攻击者页面无法伪造目标域名的 Origin;未声明域名的伪造 Host(DNS rebinding)仍被 403。放行 trustedHosts 只是把「用户明确声明的反代 authority」纳入白名单,不改变跨站与 rebinding 的判定。
- **兼容**:`webStartup` 服务缺席(旧宿主 / 无 Web 启动层的形态)时保持空列表,行为与之前完全一致;不新增配置项,升级无需改 profile。
- **注意**:`--trusted-host` 只是让来源围栏承认该 authority,不是访问鉴权——能访问该域名的客户端都能调用优化路由并消耗模型额度(插件路由不走 core `/api` 的浏览器会话鉴权)。公网部署请在反代层补认证与限流。

## 验证

### 真实 0.2.2-rc.5 Web 端到端

2026-11-29,Windows,官方桌面端自带的 rc.5 runtime CLI 引导测试 profile `po-022-rc5-test`,安装本版 tgz 后以 `--trusted-host dsh.nas.rockrock.top` 启动(`127.0.0.1:3097`),用带 `Host` / `Origin` 头的真实 HTTP 请求验证:

| 请求 | 结果 |
|---|---|
| `Host/Origin = dsh.nas.rockrock.top`(已声明) | **400**「提示词内容为空」——已通过围栏进入参数校验(修复前必然 403) |
| `Host/Origin = evil.example`(未声明) | **403**「请求的 Host 与本机服务地址不符(可能的 DNS rebinding),已拒绝」 |
| `Host = dsh.nas.rockrock.top`、`Origin = evil.example` | **403**「已拒绝跨站请求(Origin 与 Host 不符)」 |
| `Host = dsh.nas.rockrock.top:443`、`Origin` 不带端口(反代重写) | **400**「提示词内容为空」——Origin 同域按 scheme 归一,不再误判跨站 |
| `Host/Origin = dsh.nas.rockrock.top.evil.example`(子域后缀混淆) | **403** |
| 真实优化调用(同一 trusted Host) | **200 SSE,成功产出优化稿**(`provider: magpie`、`wellFormed: true`、`truncated: false`;4.6s / 47.9s,终版复测 2.5s,差异来自模型侧延迟) |

Host 启动日志:`[dsh-prompt-optimizer] loaded, POST /dsh-prompt-optimizer/optimize`。

### 静态 / 自动化

- `smoke` 新增 `19b trustedHosts 接入(反代+自定义域名)`:声明域名放行、跨站 Origin 仍 403、未声明 Host 仍 403、子域后缀混淆拒绝、端口精确/任意端口、默认端口按监听协议归一(HTTPS 监听 `:443` ≡ 无端口、HTTP 监听 `:80` ≡ 无端口、HTTP 监听 `:443` 不匹配)、Origin 冗余端口归一、非法条目丢弃、大小写归一化、test-model 路由同规则。
- `npm run typecheck`:零错误
- `npm run build`:成功
- `npm test`:**5 套全绿**(smoke / prompt / controller / slot-guard / upstream-contract)

## 兼容性

| dsh 版本 | 反代 + `--trusted-host` | 直连回环 / LAN | 说明 |
|---|---|---|---|
| **0.2.2-rc.5** | ✅ 实测 | ✅ 行为不变 | 本版验证基线 |
| 0.2.2-rc.3 / rc.1 / 0.2.1-rc.x / 0.2.0 | ✅ 契约一致(`webStartup` 自 0.2.0 起提供) | ✅ 行为不变 | 未逐版回归;围栏逻辑为纯加法 |
| 0.1.x | 保持既有行为(通常无 `webStartup`) | ✅ 行为不变 | 服务缺席 → 空列表 |

## 升级

```sh
dsh plugin --profile web add ./y1x1n-dsh-prompt-optimizer-0.6.7.tgz
```

**官方桌面端**:先完全退出应用,用应用自带 CLI 安装后重启:

```sh
"E:\DSH\resources\runtime\cli\bin\dsh.cmd" plugin --profile desktop add ./y1x1n-dsh-prompt-optimizer-0.6.7.tgz
```

升级后重启宿主并刷新页面(建议 Ctrl+F5 强刷)。
