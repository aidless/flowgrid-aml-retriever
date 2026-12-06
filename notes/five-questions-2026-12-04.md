# 五问：flowgrid-aml-retriever（2026-12-04） <!-- 来源: .agent-memory/prompts/five-questions.md -->

题面唯一载体：`.agent-memory/prompts/five-questions.md`。本轮**只审不改**：不动源码/数据/配置，不 commit、不 push。
底物：`git -C flowgrid-aml-retriever rev-parse HEAD` → `3e7185813930808895849e1ed1e5cfe468918c69`；`git -C flowgrid-aml-retriever log -1 --format='%h %s'` → `3e71858 ci: pr-checks 去掉假绿…`；`git -C flowgrid-aml-retriever status --porcelain` → ` M aml_retriever/dense.py`（他人未提交改动，`git diff --stat` → `1 file changed, 7 insertions(+), 2 deletions(-)`，内容是 `TYPE_CHECKING` 化 numpy/sqlite3 导入，非本轮所改）。
机器层基线：`.agent-memory/five-questions/flowgrid-aml-retriever.md`（auto 级，Q1/Q4/Q5 未做），本轮升级为 full。

## verifier（本轮实跑，命令原文 + 关键输出原文）

- `python3 scripts/resource-guard.py --check` → **EXIT=2**（如实记录，非 0）。`python3 scripts/resource-guard.py --once --json` → `"level":"crit"`，原因 `"/ 已用 95.98% > 95.0%且只剩 18.39G < 20.0G"`，`"mem_avail_gb":4.26`、`"mem_avail_pct":28.46`、`"cpu_temp":75.25`、`"gpu_util":0.0`、`"throttled":true`（来源: `scripts/resource-guard.py`）。据此重活全部 `nice -n 10` + `timeout ≤120s`，且探针一律写 `/tmp`（根盘已 crit，不再往工作区落大文件）。
- `cd flowgrid-aml-retriever && nice -n 10 timeout 120 python3 -m unittest discover -s tests` → `Ran 254 tests in 63.233s` / `OK`，`TEST_EXIT=0`（来源: 命令输出）。
- `cd flowgrid-aml-retriever && nice -n 10 timeout 60 python3 -m aml_retriever.cli selfcheck` → `selfcheck: OK — 8/8`，`SELFCHECK_EXIT=0`（来源: 命令输出）。
- `find . -name '*.py' -not -path './.git/*' -not -path '*/__pycache__/*' -print0 | xargs -0 wc -l | tail -1` → `13808 total`；生产子集 `aml_retriever scripts eval loadtest examples` → `9604 total`；`tests` → `4204 total`（来源: `wc -l` 输出）。
- 基准（合成负载，脚本 `/tmp/fq21/bench.py`，非项目文件）：`N=2000 add_total=29.810s add_per_op=14.905ms`；`search n=200 mean=76.975ms p50=85.571ms p99=191.510ms`（来源: `/tmp/fq21/bench.py` 输出）。
- profile（`/tmp/fq21/prof.py`，2000 条同底物、20 次 search）：`1091961 function calls in 13.606 seconds`；`retriever.py:1663(_score)` ncalls=20 cumtime=`8.328`；`retriever.py:1892(_annotate_temporal)` cumtime=`2.330`；`features.py:290(has_temporal_context)` ncalls=2000 cumtime=`1.697`（来源: cProfile 输出）。profile 比直跑慢（13.606 s / 20 ≈ 0.68 s vs 直跑 76.975 ms），只用于定位热点，不当加速比。
- 探针副作用：全部临时库建在 `tempfile.mktemp()`（实测落 `/data2/tmp/tmpwtadezzo.db` 等），HTTP 服务绑 `127.0.0.1:0` 随机端口、进程内起线程随进程退出；脚本副本留证于 `/tmp/fq21/{probe1..probe5,bench,prof}.py`，未在工作区新增任何文件（除本报告）。清理见「待办/未做」。

---

## 1. 把这段代码的性能提升 100 倍 <!-- 来源: .agent-memory/prompts/five-questions.md:29 -->

**裁决：不采纳（本轮只审不改，实测提升 0 倍；瓶颈已定位但优化未实施）。**

- 基线（真实测量，不是估计）：写入 `add_per_op=14.905ms`（2000 条串行 add，`add_total=29.810s`）；检索 `mean=76.975ms / p50=85.571ms / p99=191.510ms`（200 次 search，top_k=100，2000 条底物）（来源: `/tmp/fq21/bench.py` 输出）。
- 瓶颈依据（profile，不是猜测）：`retriever.py:1663(_score)` 占累计 `8.328` s / 总 `13.606` s ≈ 61%（由这两个数相除，来源: cProfile 输出）；`_load_records`（`retriever.py:1613`）每次 search 载入 `2000` 行（ncalls=2000 / 20 次查询，来源: cProfile 输出），即**打分与时间注记是 Python 侧全候选线性扫描**，SQLite FTS 本身不是主成本。
- 100 倍目标折算：`76.975ms ÷ 100 ≈ 0.77ms`（由基线除以题面目标 100，来源: `.agent-memory/prompts/five-questions.md:29`）。在 2000 条底物上做到亚毫秒需要把 `_score`/`_annotate_temporal` 下推到 SQL 或预计算列——**该收益本轮未测量**，不写成结果。
- 可做的方向（未实施、未测量）：① `_score` 的候选裁剪（先按 FTS rank 截断再精排）；② `has_temporal_context`（`features.py:290`）每候选重复正则/扫描，可在写入期落成布尔列；③ `_epoch_of`（`retriever.py:1985`）ncalls=16000 的 JSON 解析可缓存。三者都是常数级到量级改进，**没有证据支持 100 倍**。
- 交叉：本轮零改动，`git status --porcelain` 仍只有他人的 ` M aml_retriever/dense.py`（来源: git 输出）。

## 2. 删掉一半代码，同时保留所有功能 <!-- 来源: .agent-memory/prompts/five-questions.md:33 -->

**裁决：不采纳（可证安全删除量为 0 行；「一半」在本仓无合法来源）。**

- 规模：全仓 Python `13808 total`；生产子集 `9604 total`；测试 `4204 total`（来源: `wc -l` 输出）。要删一半即约 `6904` 行（13808÷2，来源: 同上），而测试就占 `4204` 行——删测试凑数被题面第 2 条通用约束禁止。
- 功能保全判据：`Ran 254 tests ... OK`（来源: `python3 -m unittest discover -s tests` 输出）+ `selfcheck: OK — 8/8`（来源: CLI 输出）。本轮没删任何测试、没放宽任何断言（git 无本轮改动）。
- 死符号：机器层基线报 `定义 135 个 / 零引用 3 个`（来源: `.agent-memory/five-questions/flowgrid-aml-retriever.md:16`），逐个看均为公开入口而非死代码：`aml_retriever/dense.py:272 nomic_reset_availability_cache`（缓存复位 API）、`loadtest/locust_temporal_cache_storm.py:43 TemporalCacheStormUser` 与 `:123 quality_gate`（Locust 由框架按类名发现，静态零引用属预期）。故保守可删 = 0 行。
- 「像冗余其实不能删」的两处：`aml_retriever/store.py`（`286` 行，来源: `wc -l aml_retriever/*.py`）是 P0 词法基线，`aml_retriever/__init__.py:4,9` 明写「保留，作为回归基准／签名不得变更」，且 `tests/test_lexical_baseline.py` 直接依赖它；`eval/cases.jsonl` + `eval/run_cases.py` 是题库验收链。删它们等于删功能与判据。
- 真正可瘦身的候选（未做）：`examples/` 下的对比脚本与 `examples/vnext_multiturn_comparison.json` 属一次性实验产物，是否可归档需人判断口径，本轮不动。

## 3. 找出所有潜在的边界条件和逻辑漏洞 <!-- 来源: .agent-memory/prompts/five-questions.md:37 -->

**裁决：采纳（六类枚举完毕，复现 4 条真漏洞；本轮不修，全部进待办）。** 「所有」不可证，只报可复现项与已查判据。

### 3.1 输入域｜timestamp 超 int64 → OverflowError 泄漏成 500（真漏洞，已复现） <!-- 来源: /tmp/fq21/probe2.py 输出 + aml_retriever/retriever.py:591 -->

`aml_retriever/api.py:57-78`（`_coerce_timestamp` 只校验类型/整数性，不校验范围）→ `aml_retriever/retriever.py:591`（`con.execute` 绑定 ts_ms）→ `aml_retriever/api.py:223`（`except ValueError` 捕不到 OverflowError）→ `aml_retriever/server.py:117-118`（兜底 500）。

复现命令：`nice -n 10 timeout 60 python3 /tmp/fq21/probe2.py`
复现输出（原文）：
```
OverflowError: Python int too large to convert to SQLite INTEGER
  File ".../aml_retriever/retriever.py", line 591, in _add_locked
LEAK OverflowError Python int too large to convert to SQLite INTEGER
```
HTTP 侧同样复现：`/tmp/fq21/probe1.py` → `B ts=100000000000000000000: (500, b'{"detail": {"reason": "internal error"}}')`（来源: 探针输出）。契约要求非法输入回 422（`docs/API_CONTRACT.md` §校验矩阵，`api.py:18-22` 自述），实际回 500。修法：`_coerce_timestamp` 增加 `-2**63 <= v < 2**63` 范围校验并回 422。验证：该输入必须 422，现有 `tests/test_api_contract.py` 全绿。

### 3.2 时序/并发｜早退响应不消费请求体 → HTTP/1.1 keep-alive 连接错位（真漏洞，已复现） <!-- 来源: /tmp/fq21/probe3.py 输出 + aml_retriever/server.py:27 -->

`aml_retriever/server.py:27`（`protocol_version = "HTTP/1.1"`）+ `:99-105`（404/401 在读 body 之前 raise）+ `:115-116`（直接回包，未 drain `rfile`）。剩余 body 字节被当成下一个请求行解析。

复现命令：`nice -n 10 timeout 60 python3 /tmp/fq21/probe3.py`
复现输出（原文节选）：
```
{"detail": {"reason": "unauthorized: invalid or missing credential"}}HTTP/1.1 400 Bad request syntax ('{"query": "x", "user_id": "u", "top_k": 1}POST /search HTTP/1.1')
```
即：同一连接上先发一个未鉴权请求（401），紧随其后的**合法**请求被服务端读成畸形请求行并回 400。这是请求走私的同形缺陷（前置代理复用连接时可被利用）。修法：早退分支统一 `Connection: close`，或在回包前按 Content-Length drain/丢弃 body。验证：上述 pipeline 中第二个请求必须得到 200。

### 3.3 资源上限｜无 socket 超时 + 无线程上限 → slowloris 挂死（真漏洞，已复现） <!-- 来源: /tmp/fq21/probe4.py 输出 + aml_retriever/server.py:74 -->

`aml_retriever/server.py:74`（`raw = self.rfile.read(length)` 阻塞读满声明长度）、`:129-131`（`ThreadingHTTPServer` + `daemon_threads=True`，无并发上限）、`_Handler.timeout` 未设置。

复现命令：`nice -n 10 timeout 60 python3 /tmp/fq21/probe4.py`
复现输出（原文）：
```
handler.timeout = None | rbufsize -1
slowloris: NO response after 3.0 s — handler thread still blocked in rfile.read()
```
客户端只发头（`Content-Length: 100`）不发体，处理线程无限期阻塞；配合 `MAX_BODY_BYTES = 32 * 1024 * 1024`（`server.py:22`）每连接最多 32MB 常驻缓冲，N 个慢连接即可耗尽内存/线程。修法：`_Handler.timeout = 10`（BaseHTTPRequestHandler 会据此设 socket 超时）+ 并发上限/信号量。验证：上述探针必须在超时后收到 4xx 而不是永久挂起。

### 3.4 权限｜默认配置下 `/admin/delete_user` 无鉴权可删任意用户（真漏洞，已复现） <!-- 来源: /tmp/fq21/probe5.py 输出 + aml_retriever/config.py:353 -->

`aml_retriever/config.py:353-354`（`auth_mode: str = "none"`、`api_key: str = ""`）+ `aml_retriever/server.py:100`（`/admin/delete_user` 与 add/search 同门）+ `:52-58`（mode=none 直接放行；配了 mode 但 key 为空也放行）。

复现命令：`nice -n 10 timeout 60 python3 /tmp/fq21/probe5.py`
复现输出（原文）：
```
default auth_mode = 'none' api_key = ''
DELETE (no credential): (200, '{"user_id": "victim", "deleted_messages": 1, "deleted_views": 2}')
after: (200, '{"data": []}')
```
不带任何凭据即可抹掉他人全部记忆（不可逆）。修法：破坏性端点独立强制鉴权（即使 auth_mode=none 也要求 admin token），或默认 `auth_mode` 改为需显式开启 none。验证：默认配置下该请求必须 401。附带：`server.py:60,63` 用 `==` 比较密钥，非常数时间（低风险，一并记待办）。

### 已查、无命中的类（给判据，不是「无需修改」）

- **并发**：8 线程同 `request_id` 竞态写入 → `race errors: []`、`stats messages=1`（来源: `/tmp/fq21/probe4.py` 输出），幂等键 `(request_id,user_id)` 在 `_write_lock`（`retriever.py:246-262`）下成立；连接池 `queue.Full` 分支关连接不丢数据（`retriever.py:233-244`）。全套件含 `tests/test_concurrency.py` 通过（`Ran 254 tests ... OK`）。
- **失败注入**：`_write` 对 SQLITE_BUSY 有限重试后抛原异常（`retriever.py:246-262`），未发现静默吞写；`fact_extraction.py:231,257,274,339,563` 的宽 except 是文档化的 fail-open 设计（`fact_extraction.py:23-26` 明写「任何异常都退回无事实抽取」），属有意降级，不算漏洞但缺可观测计数（进 Q5）。
- **输入域（其余）**：`top_k=0` → `200 {"data": []}`；FTS 特殊字符 `"`、`*`、`a OR b`、`NEAR(`、`\x00`、5000 字符长串、emoji 全部 200 且不报错（来源: `/tmp/fq21/probe1.py` 输出）；`_match_expr`（`retriever.py:1043-1045`）对 token 做 `"` 转义，未见注入面。负时间戳 `-10**15` 被接受并落库（`B ts=-1000000000000000: (200,...)`，来源: probe1 输出）——语义可疑但不崩溃，记待办不记漏洞。
- **隔离**：`user_id="u'1\n"` 写入后仅该 user 能搜到（来源: probe1 输出 D 两行）；`tests/test_privacy.py` 在全绿套件内。
- **未复现项**：`eval/run_cases.py:90` 的 `exec(compile(...))`（机器层基线标为动态执行风险）**未复现为漏洞**——理由：底物是本仓自有题库 `eval/cases.jsonl`，代码注释 `# noqa: S102 — 题库是我们自己的文件`，且不接受外部输入路径；除非题库可被第三方写入，否则不构成攻击面。磁盘 crit 下未做大规模 fuzz（`resource-guard --check EXIT=2`），长时压测与 locust 风暴脚本未跑，记「未做」。

## 4. 假设你有无限时间，重新审视整个技术方案 <!-- 来源: .agent-memory/prompts/five-questions.md:41 -->

**裁决：采纳 1 条真该改（检索期计算下推到写入期），不采纳整体重写。**

- **最贵的一个决定**：把「时间语义解析 + 相关性精排」全部放在**读路径**逐候选做。证据就是 Q1 的 profile：`retriever.py:1663(_score)` 累计 `8.328` s、`features.py:290(has_temporal_context)` 被调 `2000` 次/20 查询、`retriever.py:1985(_epoch_of)` 被调 `16000` 次（来源: cProfile 输出）。代价随底物线性增长，而写入侧已经算过一遍同样的东西（`_index_doc` 走 `features.index_text`，`retriever.py:1034-1039`）。
- **如果今天重做**：写入期把 `has_temporal_context`、`abs_epoch`、token 集合等落成 messages/views 的派生列（schema 已有 `abs_epoch/abs_granularity/partial_*` 等列，见 `retriever.py:1637` 的 SELECT 列表），读路径只做「取候选 → 读派生列 → 排序」；`_score` 退化为纯算术。这不是换引擎，是把计算搬一次位置。
- **迁移成本与回滚点**：影响面为生产子集 `9604 total` 行 + 测试 `4204 total` 行（来源: `wc -l` 输出）；需要一次 schema 迁移（`retriever.py:407` 已有 `ALTER TABLE messages ADD COLUMN` 的在线加列先例，可复用）。回滚点 = 当前 HEAD `3e7185813930808895849e1ed1e5cfe468918c69`（来源: `git rev-parse HEAD`），派生列可空、旧读路径保留开关即可单 commit revert。人力与墙钟**未测量**，不给估算数字。
- **真该改 vs 只是更优雅**：真该改 = 3.1–3.4 四条已复现缺陷 + 上述读路径下推；只是更优雅 = 把 `store.py` P0 基线合并进主引擎（会破坏 `__init__.py:9` 承诺的回归基准签名），不采纳。
- **与 Q1/Q2 交叉**：方案层下推只改变 Q1 的计算成本，不改变 Q2 结论——`store.py`（`286` 行）与测试（`4204` 行）仍必须保留，「删一半」依旧不成立（来源: `wc -l`、`aml_retriever/__init__.py:4,9`）。

## 5. 以顶级工程师的标准，把这个项目重新打磨一遍 <!-- 来源: .agent-memory/prompts/five-questions.md:45 -->

**裁决：采纳 3 项有判据的差距（本轮只列不改）。** 拿不出判据的「优雅」项不写。

| 差距 | 现状证据 | 改法 | 验证方式 |
|---|---|---|---|
| 错误处理契约不完整 | `api.py:223` 只捕 `ValueError`，OverflowError 逃逸成 500（3.1 复现输出） | 校验层补范围检查；wrapper 统一把已知输入异常映射 422 | 新增用例：ts=10**20 必须 422；`unittest discover` 仍 `OK` |
| 传输层缺省不安全 | `config.py:353-354` 默认 `auth_mode="none"`/`api_key=""`，`server.py:100` 破坏性端点同门（3.4 复现输出） | 破坏性端点强制鉴权；密钥比较改 `hmac.compare_digest`（`server.py:60,63`） | 默认配置下 `/admin/delete_user` 必须 401 |
| 降级路径无可观测性 | `fact_extraction.py:231,257,274,339,563` 宽 except 静默返回（`grep -n 'except' aml_retriever/*.py` 输出），fail-open 是设计（`:23-26`）但无计数 | 加降级计数器并在 `/stats` 暴露（`api.py:199-200` 已有 stats 通道） | 注入一次抽取失败，`/stats` 计数 +1 |

已达标、不需要改的（给判据）：测试覆盖 `Ran 254 tests ... OK`（来源: unittest 输出）；CI 存在且刚去掉假绿（`.github/workflows/` 含 `ci.yml/checks.yml/pr-checks.yml/sast.yml/packaging.yml/publish.yml`，HEAD commit message 明写「不再用 `|| true` 和 `command -v pytest` 吞掉失败」，来源: `git log -1`）；一键验收脚本 `scripts/run_tests.sh` 覆盖环境探测→单测→CLI 自检→HTTP smoke（来源: 该文件内容）；隐私日志只记元信息（`server.py:38-42,121-126`）。

---

## 待办 / 未做

1. **未修**：3.1–3.4 四条已复现漏洞全部未修（本轮硬约束「只审不改」）。优先级：3.4（不可逆数据删除）> 3.2（连接错位/走私同形）> 3.3（DoS）> 3.1（500 契约）。
2. **未做**：Q1 的三项优化（候选裁剪 / 时间列预计算 / epoch 缓存）未实施，收益未测量；不许把「预计」当结果。
3. **未做**：locust 风暴（`loadtest/locust_temporal_cache_storm.py`）与 `scripts/run_eval.py --scale medium` 消融未跑——`resource-guard --check EXIT=2`（磁盘 crit，`/` 剩 `18.39G`），本轮不往根盘写评测产物。
4. **未做**：负时间戳 `-10**15` 被接受的语义正确性未判定（不崩溃，但 `created_at` 语义可疑），需产品口径确认。
5. **未做**：`examples/` 一次性实验产物的归档口径需人判断，本轮不动。
6. **探针清理**：脚本副本留在 `/tmp/fq21/`（留证，按要求复制到 /tmp）；临时 SQLite 库由 `tempfile.mktemp` 建于 `/data2/tmp/`，进程退出后残留文件已在本轮结束时删除（见回报中的清理命令与输出）；工作区除本报告外零新增文件。
7. **他人改动**：` M aml_retriever/dense.py` 是本轮之前就存在的未提交改动，本轮未触碰、未提交。

**一句话总结**：这个项目最值得先做的一件事——给 `/admin/delete_user` 加独立强制鉴权（默认 `auth_mode="none"` 下任何人可无凭据抹掉他人全部记忆，已复现）。