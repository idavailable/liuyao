# 部署与加固清单（2026-11-09 复核）

> 对应 `liuyao-security-review.md` 中的高危/中危项。代码侧已改完并通过
> `npm test` + `test:fn`（392 项）；**Functions 与 `public/` 都有变更，必须重新部署**
> 才生效（secret 变更同样需要重新部署一次，见 README）。

## 一、本次改了什么

| # | 文件 | 行为变更 | 旧行为的问题 |
|---|---|---|---|
| 1 | `functions/api/_lib.js` | `writeGuard()`：写请求强制 `Content-Type: application/json`（415）+ `Origin` 同源（403，可用 `ALLOWED_ORIGINS` 放行） | `text/plain` 属浏览器「简单请求」不触发预检，任意网页可借访客 IP 调付费端点 |
| 2 | `functions/api/_lib.js` | `readJsonLimited()`：按实际字节流式累计，超限即 `cancel()` 上游流 | 只信 `Content-Length`，不带该头的 600 KB body 实测直接进业务逻辑 |
| 3 | `functions/api/_lib.js` | `rateLimit()`：默认开启，interpret 20/min、vote 6/min，`0` 才关闭 | 未配置即不限流 = 无边界；vote 一次 3 票 ≈ 17 neurons |
| 4 | `functions/api/_lib.js` | `json()` 单点加 `Cache-Control: no-store` + `X-Content-Type-Options: nosniff` | 三份拷贝，加头只改一处 |
| 5 | `functions/api/_lib.js` | `isSafeProviderBase()`：`CUSTOM_PROVIDERS[].base` 只收 https 公网主机名 | 配置层可指向 `169.254.169.254` / 内网（SSRF 跳板） |
| 6 | `interpret.js` / `vote.js` / `records.js` / `readings.js` | 上述守卫接入各写路径 | — |
| 7 | `functions/index.js` | 改写过的 HTML 显式补 HSTS + nosniff | `_headers` 只管静态资产，Functions 响应漏网 |
| 8 | `public/_headers` | 静态资源加 `Strict-Transport-Security: max-age=31536000; includeSubDomains` | 线上无 HSTS |
| 9 | `functions/api/_lib.js` | 四层反滥用限流：单 IP 分钟/自然日 + 全站每分/每日硬预算（interpret 20/120/40/600，vote 6/30/12/120），429 带 `Retry-After`；`records` / `readings` / `models` 也接入 IP 限流 | 单 IP 每分挡不住换 IP 代理池与分钟内并发，一条脚本可把免费额度/付费 token 打光 |
| 10 | `functions/api/_lib.js` | `requireCode` 口令失败计数同时落 D1 `rate_hits`（`auth:code`，10 分钟窗，同 IP 20 次 → 429），D1 不可用时退回内存；`AI_KILL_SWITCH=1` 可一键停掉两个 AI 端点（503） | 旧计数只在模块级 Map，线上 isolate 不复用等于没有 |
| 11 | `public/app.js` | 收到 `RATE_LIMITED` / `TOO_MANY_ATTEMPTS` 不再重试，直接展示服务端限流文案 | 旧版把 429 当可重试，空转重试并继续写 D1 计数 |

**行为上唯一需要留意的**：`RATE_LIMIT_PER_MIN` 从「可选」变成「默认 20/6」。若某天要做压测，
显式设 `RATE_LIMIT_PER_MIN=0` 再部署。

## 二、部署（按顺序）

```bash
# 0) 确认工作区干净、测试全绿
git status --short
npm test && npm run test:fn

# 0b) 建限流表（只需一次；不建则限流退化为内存计数 = 线上无效）
#     用 D1 控制台执行 schema.sql 中 rate_hits 段，或：
#     npx wrangler d1 execute liuyao-db --remote --command "CREATE TABLE IF NOT EXISTS rate_hits (bucket TEXT NOT NULL, ip TEXT NOT NULL, w INTEGER NOT NULL, n INTEGER NOT NULL DEFAULT 0, PRIMARY KEY (bucket, ip, w)); CREATE INDEX IF NOT EXISTS idx_rate_w ON rate_hits(w);"

# 1) 轮换口令（值走 stdin，不要写进任何文件/命令历史）
npx wrangler pages secret put LIB_CODE --project-name=liuyao
# 如启用全站口令：npx wrangler pages secret put ACCESS_CODE --project-name=liuyao

# 2) 部署（部署根是 public/，LF 归一化副本见 README §部署）
npx wrangler pages deploy public --project-name=liuyao --branch=main \
  --commit-hash=$(git rev-parse HEAD) --commit-message="sec: 写路径守卫/流式限量/默认限流/HSTS"

# 3) 若换了 API Token，顺手重设（CLOUDFLARE_API_TOKEN 只放本机环境变量）
export CLOUDFLARE_API_TOKEN='<新token>'
```

## 三、部署后验收（逐条应命中预期码）

```bash
B=https://liuyao.dhxlsfn.dpdns.org

# ① 跨站 + 简单请求 → 415（旧版会越过守卫进入业务逻辑）
curl -s -o /dev/null -w '%{http_code}\n' -X POST "$B/api/interpret" \
  -H 'content-type: text/plain' -H 'Origin: https://evil.example' --data '{}'

# ② 跨站 JSON → 403
curl -s -o /dev/null -w '%{http_code}\n' -X POST "$B/api/interpret" \
  -H 'content-type: application/json' -H 'Origin: https://evil.example' --data '{}'

# ③ 600 KB 且不带 Content-Length → 413
curl -s -o /dev/null -w '%{http_code}\n' -X POST "$B/api/interpret" \
  -H 'content-type: application/json' -H 'Transfer-Encoding: chunked' \
  --data-binary @<(python3 -c 'print("{\"panText\":\""+"A"*614400+"\"}")')

# ④ 默认限流：同一 IP 连打 25 次，应出现 429
for i in $(seq 1 25); do
  curl -s -o /dev/null -w '%{http_code} ' -X POST "$B/api/vote" \
    -H 'content-type: application/json' --data '{"state":"x"}'
done; echo

# ⑤ HSTS 已下发
curl -sI "$B/" | grep -i strict-transport

# ⑥ 全站口令仍有效（设了 ACCESS_CODE 时）
curl -s -o /dev/null -w '%{http_code}\n' "$B/api/records"
```

期望：① `415`　② `403`　③ `413`　④ 前若干 `400/200`、之后 `429`　⑤ 有该头　⑥ `401`（未设口令则 `200`）。
③ 若返回 `400`，说明 curl 未能构造出无 `Content-Length` 的请求——改用浏览器 DevTools 或
`node -e` 以 `ReadableStream` 作 body 复验（`test-functions.mjs` 的 #26 组即此写法）。

## 四、Cloudflare 后台必做（CLI 不支持）

代码侧限流自 2026-11-09 起已**落 D1 跨 isolate 共享**（见 §六；本节旧文案
「代码限流是每 isolate 一份内存」已按现状更正）。但 D1 仍是单点依赖：
AI 端点在「D1 已绑定但闸门写失败」时默认 fail-closed（503，2027-01-01 起）；
非 AI 端点退化为内存计数（本 zone isolate 几乎不复用，约等于没有）。
控制台补一条边缘兜底规则——比 D1 计数更早拦截，也更省 D1 写配额：

1. Security → WAF → Rate limiting rules → Create rule
2. 表达式：`(http.request.uri.path in {"/api/interpret" "/api/vote"})`
3. 速率：`60 requests / 1 minute`，按 `IP`，动作 `Block`，时长 `1 minute`
4. 再加一条针对 `/api/records` 的 `120 / 1 minute`（正常翻页够用）

另建议：SSL/TLS → Edge Certificates 确认 **Always Use HTTPS** 与 **HSTS** 已开（本次代码只是补头，
HSTS 一旦被浏览器记住就不可撤回，确认后再开）。

## 四 b、2027-01-01 追加：口令与限流的两个新开关（审计 M1/M2）

| 变量 | 默认 | 行为 |
|---|---|---|
| `LIB_REQUIRE_CODE` | 未设 | 设 `1` 后，「`LIB_CODE`/`ACCESS_CODE` 均未配置」时 `/api/records` 读写删一律 `503 LIB_CODE_NOT_CONFIGURED`（不再 fail-open）。建议生产直接设为 `1`：secret 被误删/漏配时卦例库不会门户大开 |
| `AI_RL_FAIL_OPEN` | 未设 | 设 `1` 恢复旧行为：D1 闸门写失败时 interpret/vote 退化为内存计数。默认（不设）为 **fail-closed**：D1 已绑定却写失败 → `503 RATE_LIMIT_DEGRADED`（带 `Retry-After: 30`），宁可短时不可用也不放开 AI 账单闸门 |

同时 `records` / `readings` / `models` 增加全站分钟/日闸门（默认 240/6000、120/3000、
120/2000），堵住「慢刷无鉴权端点耗尽 D1 写配额 → 击穿 AI 预算闸门」的链式路径；
可用 `<端点>_GLOBAL_PER_MIN` / `<端点>_GLOBAL_PER_DAY` 覆盖。

## 五、若凭据曾经外泄

轮换顺序（前一项做完再做下一项，避免中途互相依赖）：

1. **GitHub PAT** → Settings → Developer settings → Tokens → 删除/重发；随后查 security log 有无陌生 IP。
2. **Cloudflare API Token** → My Profile → API Tokens → Roll；查 Audit Log 最近 24h。
3. **Tunnel token（`cfut_`）** → `cloudflared tunnel token <name>` 重签，旧 token 立即失效。
4. **站点口令**（`LIB_CODE` / `ACCESS_CODE`）→ 重新 `secret put` + 重新部署。
5. 最后再换 CI 里的 `CLOUDFLARE_API_TOKEN`。

> Account ID / D1 UUID 不是凭据，但已存在于公开仓库的历史提交中（`3e473e2`、`0e49ec6`），
> 无需改写历史；只要 token 轮换过，它们的暴露不构成直接风险。

## 六、限流为什么必须落库（2026-11-09 实测）

部署后先按 §三 ④ 打 25 次，若**一次 429 都没有**，先别怀疑代码——很可能是这两条之一：

1. **表没建**。`rateLimit` 在 D1 报错时静默退化为内存计数（为了不因限流设施故障而 5xx），
   而内存计数在本 zone 上等于没有（见下）。查 `rate_hits` 是否有行即可确认。
2. **你的出口 IP 在轮换**。限流按 `CF-Connecting-IP` 分桶，代理池/多出口的机器每请求换个 IP，
   每个桶都只 +1，永远到不了阈值。用固定出口重试，或直接查表看 `n` 是否在涨。

本次部署时实测到的关键事实：**Pages Functions 几乎不复用 isolate**。在 `/api/selftest`
里放一个模块级自增计数，连续 5 次请求分别得到 `1,1,1,2,1`——每次基本都是全新实例。
所以：

> 任何基于「模块级 Map」的计数（限流、口令失败次数）在线上都不会生效，
> 无论阈值写多少。这类状态必须落到 D1 / KV / Durable Object 才能跨请求存活。

`requireCode` 的口令失败计数自 2026-12-20 起也已落库（`rate_hits` 的 `auth:code` 桶，
10 分钟窗、同 IP 20 次 → 429），D1 不可用时自动退回内存计数；无需额外建表，沿用既有
`rate_hits`。四层限流默认值与环境变量覆盖见 `wrangler.toml` 的「费用/访问闸门」段；
发现异常刷量时可在 Pages 后台设 `AI_KILL_SWITCH=1` 并重新部署，立即止血（503 AI_DISABLED）。

线上验证记录（2026-11-09）：临时把阈值调成 1 的预览部署上，20 次请求出现 8 次 `429`，
确认「计数 → 判定 → 拦截」链路通；生产保持 20/6。
