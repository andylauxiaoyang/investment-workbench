# 前端口径（FRONTEND）— 改 index.html 之前必读

> 作用：把「取数逻辑已经台账化了，但计算逻辑还散在 3.7MB 单文件里」这块补上。
> 原则：**这里只写「谁是唯一真源 + 改动会踩什么」，不抄实现细节**；实现永远以 `edit_work/index.html` 为准，本文与代码不一致时以代码为准并回来改本文。
> 覆盖：`index.html` 3,750,957 字符（v897，2026-11-11；v881 时为 3,736,607）。函数位置会漂，故用 **tag** 定位，不用行号。

## 1. 前端读数的顺序（先搞清数据从哪来，再谈算法）

| 顺位 | 来源 | 何时读 | 覆盖内容 | 关键约束 |
|---|---|---|---|---|
| ① | `data/meta-bundle.json`（四合一静态包） | 首屏，经 `mbGet(key)` | 只有 4 个键：`holdings` / `watchlist` / `macro` / `gold` | **不是实时读取**；bundle 没重打＝页面旧，数据文件再新也没用（PITFALLS P1）。`fw2_v849_mb_timeout`：12s 未落地即显式失败，不许永久 pending |
| ② | 各独立 JSON（`data/fund-daily.json`、`data/pb-ratio.json`、`data/sec-daily.json`、`data/manager-pool.json` …） | 各模块按需 fetch | 序列类、画像类数据 | 每个都有 `cache:'no-store'` 或版本参数；新增 fetch 必须带，否则 SW 缓存会给你旧数据（PITFALLS P8） |
| ③ | `index.html` 内嵌快照（构建期注入） | 直接可用，无需 fetch | `SEC_DAILY`、`PB10Y`、`HOLDINGS_SEED`、`FUND_PROFILES_MIRROR`、`STRATEGY_SNAP` | 内嵌快照＝**构建时的静态副本**，与源文件同源但不会自动更新；改源文件后必须重打（`_make_bundle.py` / `_rebuild_macro_snap.py`） |

**判断「页面为什么是旧的」的固定顺序**：bundle 的 mtime → 对应源 JSON 的 mtime → 内嵌快照是否存在该字段 → 浏览器 SW/`?v=` 缓存。跳过前三步直接改代码，是历史上最常见的返工。

## 2. 五条硬口径（改前端时不许绕开）

**① 市值 = `shares × nav`，`holdRows()` 是唯一真源**

- `holdRows()`（导出为 `window.holdRows`，`fw2_v781b_hold_rows_export`）：合并「账户镜像 `pfMirMap()`」与 `DB.targets`，产出每只标的的份额/成本/净值/市值，是「我的持仓 / 资金平衡 / 资产配置」三处的共同数据源。
- 已被收编到 `holdRows` 的入口：`calcAlloc()`（资产分布，`v696`）、`calcSecurities()`（`fw2_v696_hold_core`）。原「流水份额 × `t.nav`」口径**已退役**——它就是三模块差 1114.09 的源头。
- 新增任何「合计市值 / 单只市值 / 占比」的地方，**必须走 `holdRows()`**，不许自己 `qty * nav` 再算一遍；绕过必被 `check_hold_consistency.py` 抓（`fw2_v696_hold_core` 已挂发布前硬卡）。
- 与天天基金账户总额的差额要**显式披露**（台账独占标的如手工建档股票），不许静默。

**② 价格取「昨收优先」**

- `priceOf(h)`：优先 `state.snapshot.quotes[code].preclose`，无则回落现价（`fw2_v260_px_unify`）。这样与资金平衡的收盘价口径一致；改成现价会与账户总额打架。

**③ 净值取序列，货币基金恒为 1**

- `navOnDate()` 从 `fund-daily.json` 序列取当日净值；**货币型（`funds[].isMoney`）在该文件里只有 `ret` 没有 `nav`**，必须补 `[d, 1.0]` 序列（`v650`），否则货基市值恒 0。这条踩过一次，改净值逻辑时先检查货基。

**④ 「数据截至」只能有一个出口**

- 所有卡片/图表的日期文案统一走 `asOf()`（`fw2_v878` 系列）：取序列末点或显式覆盖，不许各写各的。曾出现卡头 11-07、曲线末点 11-09 并存（PITFALLS P7）。

**⑤ 信号计算有缓存，改仓位后必须失效**

- `signalEvalAll(holdList, watchCodes, force)`（T/W/S 三段）：缓存 key 含持仓指纹（qty/cost/price/lastBuyNav/pePct）+ **5min TTL**（`fw2_v722_cache`）。
- `marketEvalAll(force)`（M 段宏观）：**600s 缓存**，`force=true` 绕过（`fw2_v429`，宏观数据就绪后主动重算让 M12 即时出现）。
- 教训：改了阈值或口径却只改函数体、没动缓存 key → 页面继续显示旧结论，看着像「没生效」。

## 3. 关键函数索引（改动落点）

| 函数 | 职责 | 改动前必须知道 |
|---|---|---|
| `holdRows()` | 三模块唯一持仓真源（份额/成本/净值/市值） | 只增不改；任何绕过它的市值计算都是 bug 源（`fw2_v781b`、`fw2_v696`） |
| `pfMirMap()` | 账户镜像（ttskill 同步结果） | 它是 `holdRows` 的上游；镜像缺标的时靠 `DB.targets` 补 |
| `priceOf(h)` | 单只价格 | 昨收优先（`fw2_v260_px_unify`） |
| `navOnDate(code, date)` | 单只某日净值 | 货基返回 1.0；序列未加载时返回 null 要显式处理 |
| `calcAlloc()` / `calcSecurities()` | 资产分布 / 证券合计 | 均走 `holdRows`；`status==='off'` 必须跳过（`v697d` 曾写反） |
| `poolHeldCodes()` | 三池「是否持仓」判定 | 账户权威优先，`manual_held` 只在未命中时生效（`fw2_v631_pool_held_live`；陈旧 off 曾抹掉真实持仓） |
| `signalEvalAll()` / `marketEvalAll()` | 信号 T/W/S 与 M 段 | 缓存 TTL 5min / 600s；改口径同时改指纹 |
| `mbGet(key)` | 读四合一包（仅 4 个键） | 必须处理超时失败态；新增键要先改 `_make_bundle.py` |
| `asOf()` | 统一数据截止 | 所有日期文案的唯一出口 |

## 4. 常见误改（每一条都真实发生过）

| 误改 | 症状 | 归属 |
|---|---|---|
| 新算一处市值（`qty*nav` 或 `qty*priceOf`） | 三模块数字不一致，差几十到上千 | P9 / `fw2_v696` |
| 改了阈值没改缓存 key | 刷新后仍显示旧结论，「像是没生效」 | PITFALLS P1 的变体 |
| 直接读源 JSON 而不读 bundle | 首屏空白/旧值，后台文件却是新的 | P1 |
| 内嵌快照里手改数值 | 下次重打被覆盖，或与源文件长期不一致 | P1 + 三条铁律第 3 条 |
| 给某个卡片单独写日期 | 卡头与曲线末点不同源 | P7 |
| 新增 fetch 不带 `no-store` | 换版本后线上仍是旧的 | P8 |

## 5. 改前改后各跑一遍（缺一项就别交付）

1. `& py check_js.py`（语法/未闭合/重复声明）
2. `& py check_html_comments.py`（注释隐患）
3. `& py check_hold_consistency.py`（三模块闭合、5 个入口必须经 holdRows、Σmv 与账户 total ±0.5）
4. **真实渲染截图**（本地 8791 → 点进对应页签 → 截图核对数值/日期/对齐）；只读代码不算
5. 改了页面必升 chip 版本并发布，发布后强刷验收（`sw.js` 必须同时发，P8）

## 6. 计划配置（5 万 / 11 只）不是数据文件，改标的或目标金额必须五处同源

`STRATEGY_SNAP` 是 v120 起**内联在 `index.html` 的手写主源**：无独立生成器、不在 `docs/data-ledger.json` 的 34 个数据集里、也不会被 `_make_bundle.py` 重打覆盖。L13 把它归进「内嵌快照」只表示「无需 fetch」，**与 `SEC_DAILY` / `FUND_PROFILES_MIRROR` 有源文件的那类不是一回事**——改它就改这里，别去数据链找生产者。

| 载体 | 定位 tag | 影响 |
|---|---|---|
| `STRATEGY_SNAP.assets` / `plan` / `first` | `window.STRATEGY_SNAP = {` 单行 JSON | 目标金额、定投档位、首次执行单；`assetOf()` / `liveMonthly()` / 执行卡全读它 |
| `firstInvest` / `monthlyNominal` | 同上，头部常量 | 首投合计 / **名义**月投额（后者＝11 只按 target÷12，不是 `plan.build` 数字和） |
| `ALLOC_DEF` | `var ALLOC_DEF = [` | 资产配置表计划内行；`planCodes` 据此把标的排除出「计划外存量」 |
| `roleCodes` / `roleNames` | `var roleCodes = {` | 逐标的执行卡角色归属与说明 |
| `SIGNALS_CFG.barbell.funds` | `barbell: {` → `funds: [` | 半杠铃四档目标权重 / 场内外对照 / 档位实际权重 |

- **现金标的实证（2026-11-10 CDP）**：`state.portfolio` 里 000912 是 `qty=5121.43 / cost=1 / nav=1 / marketValue=5121.43 / assetType=cash`，所以 `priceOf(cash)` 返回 1、`mvOf` 不会产出 `qty×cost` 的脏市值；把它纳入计划内后 `gap<=0 → liveMonthly=0 → 进度金额 0`，不会凭空多一笔定投。
- **改完必须同批**：`_audit_cross_module.py` 的 D 段只给 INFO 不 FAIL，别指望它替你发现 `barbell` 与 `ALLOC_DEF` 漂移（PITFALLS P19）。
- **验收**：`docs/PIPELINES.md` P8 全套；逐行按表头 x 断言列位（组头行 13 td / 普通行 11 td），改一行最容易复发 v872 的列错位事故。

## 7. 净值日期显示：分层时差，不按单一新鲜度阈值（v883 / `fw2_v883_nav_stale`）

| 落点 | 函数 / tag | 口径 |
|---|---|---|
| 交易状态列 | `tradeStatus(market, q, navDate, mlabel)` | 第 4 参数 `mlabel` 是**中文市场标签**（来自 `buildRows()` 的 `_mlabel = marketLabelOf(...)`），用于分层容忍窗口：海外 3 自然日 / 国内 1 自然日 |
| 时效判定唯一出口 | `navDateVerdict(navDate, overseas)` | 返回 `{label, kind, title, stale}`；`stale` 只在国内 `navDate < domNavMax`（**同账户国内基金最新净值日**，非 `state._pfAt`）时为真，`detailRow` 据此追加「·滞后」文字 |
| 现价列小字 | `detailRow` 第 6 个 `<td>` 的 `.sub-line` | `${r.navDate.slice(5)}` + `title` 解释「账户同步时点的最新已披露净值」与 QDII T+1~T+2 |
| 数据源 | `h.navDate`（`holdings-data.json` ← ttskill 双通道） | 页面显示的是**账户镜像的净值日期**，不是 `fund-daily.json` 序列末点；两者不同步时以序列末点为仲裁基准（见 `PIPELINES.md` P9） |

- ★**别把所有「净值11/06」都当异常**：QDII/海外基金跨市场结算，序列末点本身就可能只到 11-06，属正常时差；国内基金若早于账户同步日，才是「源站已有新净值、镜像未补齐」。按「距今几天」设统一阈值会同时误伤与漏报。
- ★**判据不依赖延后加载的序列**：v876 起 `fund-daily.json`（9 MB）在 6 s idle 或切视图才补齐，首屏 `__NAV_SERIES__` 可能为空。所以页面只用「市场标签 + `state._pfAt`」，把精确对拍交给离线硬卡 `_audit_nav_freshness_v883.py`，不要改回读序列。
- ★**改日期口径必同批**：`tradeStatus` 的 `overseas` 正则与 `navDateVerdict` 的 `pfDay` 判据、`detailRow` 的 `st.stale` 渲染是三处同源；只改一处会出现「标了但没解释」或「解释了但没标」。

- ★**v884 修正（2026-11-10 已发布）**：「滞后」参照**不能**用 `state._pfAt`（账户同步日）——今天盘中同步（`_pfAt=11-10`）而国内基金最新 NAV 日仍是 11-09 时，`11/09 < 11/10` 恒真会导致 8 只国内基金全误标「·滞后」。v884 改为取「**同账户国内基金 `navDate` 最大值**」（`domNavMax`）当参照（QDII 恒 ≤ 国内，取全体 max 等价取国内 max），今天盘中同步而 NAV 最新为 11-09 时不再误判；探针的 expected 也随之动态取 `domNavMax`（见 `PIPELINES.md` P9 发布记录）。
- **验收**：`docs/PIPELINES.md` P9 全套；`_probe_hold_dates.py` 的 `EXPECTED_STALE`（动态算，禁写死标的清单）必须等于 `FLAGGED`，海外行零误标、title 全非空、真渲染截图无溢出。

## 8. 资产配置表「共桶主题」限额制（v885 / `fw2_v885_us_broad`）

| 落点 | 函数 / tag | 口径 |
|---|---|---|
| 限额制主题白名单 | `var CAP_ONLY_THEMES = { '美股宽基': true }` | 标记哪些主题用「封顶预算桶」展示：子行**不显示各自目标金额/占比**（统一 `—`），只由组头与小计行展示桶合计 |
| 桶承载者 | `STRATEGY_SNAP.assets['016452'].target = 5000` | 共桶主题里**只有一只**在 SNAP 持 `target`，其余子行 `target=0`；`thGroups` 小计的 `tt` 对子行 `assetOf(code).target` 求和，自然 = 桶目标（5,000）|
| 主题归并 | `ALLOC_DEF` 016452 主题 `纳指100→美股宽基`；extra 块纳指/标普类 `xth = '美股宽基'` | 让 016452/019441/017641/096001 四只归入同一主题组，由同 theme 自动出小计行 |
| 子行目标列 | `renderStratAlloc()` 的 `it.m` 分支 `var capOnly = !!CAP_ONLY_THEMES[m[1]]; var tgtDisp = capOnly ? null : tgt;` | `capOnly` 时目标列渲染 `—`、目标占比同步 `—`；小计行不受影响（仍按真实 `tgt` 求和）|
| 档位归属 | `pileOf` 条件加 `|| xth === '美股宽基'` | 共桶主题归入「进攻/主题」档位，不依赖单只 code |

- ★**子行目标显 `—` 不等于「该主题无目标」**：桶目标 5,000 写在 `STRATEGY_SNAP.assets['016452']`，小计行照常展示 `5,000 / 10.00%`；`—` 只是说「这笔钱不拆给单只子行管」。改这块时别把小计的 `tt` 求和也屏蔽掉（小计 `tt` 用真实 `tgt`，与白名单无关）。
- ★**主题归并只在两处同批**：`ALLOC_DEF` 的主题字段 + extra 块 `xth` 判定；**禁动全局 `code→theme` 映射表**——那张表驱动持仓页/热力图家族聚合，动了会让别的模块跟着变。
- ★**列对齐陷阱（v872 同类）**：共桶主题的小计行若恰是「首组小计」（gi=0, first=true），它带 `grpTds`（合并「档位/档位目标」2 列）所以是 **13 列**（col 0–12）；被组头 rowspan 合并掉的子明细行是 **11 列**（col 2–12）。CDP 探针断言用「列集合 ∈ {[0..12],[2..12]}」判定，别用 `grp-start` class（首组小计行 cls 无 `grp-start`）。详见 `PIPELINES.md` P10 / `PITFALLS.md` P22。
- **验收**：`docs/PIPELINES.md` P10 全套；`_probe_alloc_us_v885.py` 的 `ALLOC_US_V885=PASS`（表头 13 列、子行目标列 `—`、小计 `5,000/10.00%`、无独立标普500/纳指100 小计、`errs=[]`）。

### 8b. v886 起：资产配置表按「指数家族」聚合，基金明细行整体隐藏（`fw2_v886_idx_alloc`）

用户拍板「明细只需要展示到指数合计，不需要标的明细（比如标普500、纳指100）」，且三决策＝**全表聚合 / 明细完全隐藏 / 目标按真实数据聚合**（推翻 §8 限额制「子行目标显 `—`」的展示层——聚合行直接承载真值）。

| 落点 | v886 后的口径 |
|---|---|
| 行结构 | 组内按 `idxFamily(code)`（v796 分类器，恒返回字符串）归并 `idxGroups`，每家族一行；`subtotal-row` 类、首行携带 `grpTds`、rowspan=家族数；**无主题小计层、无基金明细行** |
| 目标金额 | 组内 `it.m` 的 `assetOf(code).target` 求和（0 → `—`）——纳指100=5,000（016452 承载）、标普500=`—`（096001/017641 计划外 target 0） |
| 实际金额 | `it.m` 走 `mvMap`、`it.x` 走 `extra.mv`，逐只累加进家族 |
| 退役机制 | `CAP_ONLY_THEMES`/`tgtDisp` 不再被渲染引用（数据层归桶仍在：`ALLOC_DEF` 主题、extra `xth`、`pileOf`）；`allocThemeToggle`/thGroups/th-hide 折叠逻辑随明细行删除退役 |
| 审计锚点 | `_audit_alloc_cols.py` B 组重锚 `fw2_v886_idx_row`/`fw2_v886_planoutside_row`；A11/A12 断言旧明细行已删；`_audit_alloc_lag_color_v874.py` B02/B07/B09 重锚——**审计口径必须随合法行型变更同步重定目标，改锚点≠放水** |

- ★**rowspan 仍是 v872 回归点**：组头 rowspan=家族数、首行 13 列（grpTds 2 + 11）、续行 11 列；CDP 断言仍是「列集合 ∈ {[0..12],[2..12]}」，探针 `_probe_alloc_v886.py` 逐行按表头 x 归位。
- ★**探针解析陷阱**：单元格 textContent = 名称 + gsub「N 只同指数」直接拼接，`纳指100`+`11 只同指数` → `纳指10011 只同指数`，用 `\d+只同指数$` 剥离会把名字尾部数字一起吃掉——名称必须读 `<b>` 子元素，禁止解析拼接串。
- **验收**：`_probe_alloc_v886.py` `ALLOC_US_V886=PASS`；三审计 `_audit_alloc_cols`(21) / `_audit_alloc_color_v873`(20) / `_audit_alloc_lag_color_v874`(28) 全 PASS。
- **v887 增补（同日）**：`idxFamily` 末级兜底桶「主动权益」非真实指数（实证混主动基金/QDII/货基/国债ETF），按用户指令**展开为逐只标的行**（`fw2_v887_active_fund_row`/`fw2_v887_pl_fund_row`，rowspan 计入展开行数），指数家族聚合行不变。行型判定改二分：指数行=名称含「N 只同指数」、标的行=代码列 6 位码；`_audit_alloc_cols` 扩至 26 断言（B06–B10）；CDP `_probe_alloc_v887.py` `ALLOC_ACTIVE_V887=PASS`（线上 v887，4,332,491 B）。
- **v888 增补（同日）**：用户指令「保留一行主动权益小计＋下方明细」→ v887 纯展开升级两层：该家族先出**小计行**（`fw2_v888_active_subtotal_row`/`fw2_v888_pl_subtotal_row`，`subtotal-row` 类、`N 只标的·小计`、组内聚合目标/进度/实际、`offOf` 唯一实现）＋下方 v887 明细行；rowspan＝`1+明细数`。**家族横跨多档位组时各位置各自出小计**（CDP 实证 3 处）——组内聚合口径，跨档位不可加总。行型三分：指数行（N 只同指数）/ 小计行（N 只标的·小计）/ 标的行（6 位码）。`_audit_alloc_cols` 扩至 32 断言（B10 v888 公式＋B11–B15 小计模板）；CDP `_probe_alloc_v888.py` `ALLOC_SUBTOTAL_V888=PASS`（线上 v888，4,335,613 B，21:57 日频自动化代发、`git/blobs` 回读与本地一致）。整元显示下小计与明细和可差 ±1/行（舍入噪声，PITFALLS P24；严格配平须改口径另拍板）。
- **v889 增补（同日，最终口径）**：用户指令「直接展示标的，不用主动权益合计，主动权益不要显示在表格里」→ v888 小计行删除、明细行直出、**主题标签列空 td**——「主动权益」从表格 DOM 彻底消失（数据层 `idxFamily` 分组保留）。行型两分：指数行（N 只同指数）/ 标的行（6 位码）。rowspan＝`主动权益明细数 / 指数家族 1`（PITFALLS P25：计数按渲染行数非 items 数）。`_audit_alloc_cols` 32 断言（B06–B10 重锚＋B11–B15 负断言）；CDP `_probe_alloc_v889.py` `ALLOC_FLAT_V889=PASS`（14 可见行、「主动权益」表格零出现、明细 4 只标签列空、rowspan 闭合；线上 v889，4,332,564 B）。

### 8c. v890 起：配色 token「原蓝 ＋ 爱马仕橙」

- 用户三态预览后拍板①原蓝＋橙（**否决**方案 B 的克莱因蓝主色）。主色 `--brand #3F5DF8`、`--brand-ink #3a55d6`、15 处品牌蓝 rgba 派生、ECharts 线色与渐变、语义色四值（涨红 `#b91c1c` / 跌绿 `#047857` / 警示琥珀 `#9a4708`）**全部不动**。
- 新增 `--accent-warm #FC8416`（`:root` **单一真源**，只作非文字点缀）；`--ring` 原地改 `rgba(252,132,22,.42)`（焦点环）；`--accent` 仍是深蓝文字色——橙字白底仅 2.48:1，**禁用于文字**。
- 橙出现位置：主按钮底（配 `#101828` 深字 7.14:1，**含 hover 态**）、导航选中左条、聪明钱小色条、选中芯片 / 添加按钮边框、页签选中下划线。橙明定为「中性强调」，不承载涨跌 / 警示语义，面积压在 10% 以内。
- 规则放 `</body>` 前 `<style id="fw2_v890_orange_accent">`（PITFALLS P26：压过 body 后段同特异性规则、连伪类一起覆盖）；懒渲染元素用动态临时节点验证后置覆盖。
- 双层对比度复扫：静态 CSS 层 131 条规则 / 不达标 0 / 压线 0 / 四横线裸用 0；CDP 九视图合并不达标聚类 0；`_check_orange_v890.py` `ORANGE_V890=PASS`（20 项 computed）。
- **已知弱项（知情取舍）**：橙左条压原蓝底 2.05:1（图形元素建议 ≥3:1），比克莱因蓝底 4.71:1 弱；用户拍板的是预览所见，未擅自加粗 / 补描边。


### §8d 数据管理模块（v891，2026-11-11）

- **唯一真源**：`data/data-mgmt.json` 由 `_gen_data_mgmt.py` 生成，前端 `renderDataMgmt()` 正常态直读其 `datasets` 全字段；内嵌 `DMCONFIG` 只作状态文件加载失败时的骨架兜底（v845 起反漂移）。两份配置必须逐字段同源，`_audit_dm_v845.py` 卡 `driftKeys=0`。
- **展示粒度 ≠ 产物粒度**：一个 `macro-data.json` 在页面上拆成 macro / chain_extra / amt / us_fsi / wave 多行；`user_track` 合并 capital-balance + watchlist + ledger-import 三个文件取最新时间戳。故「发布清单 33 个 json」与「页面 39 行」不矛盾，禁止按文件数硬对齐。
- **时间戳口径**：`time` 取文件内字段（如 `meta.asOf`）、`time_text` 从 index.html 内嵌块抽、`time_files` 多文件取最大；`yellow/red=None` = 手动轨只显示天数不判滞后。`fund_jjcc` 用 `concDate`＝**披露期**（三季报 2026-09-30），不是刷新日；顶层无 meta 是结构决定，禁加 meta（会改前端 asOf 语义）。
- **新增/删除条目四步**：生成器 DMCONFIG → 前端 DMCONFIG → 页面写死条数文案 → 重跑状态文件；若产物进过 `push_gh_v39.py` FILES，发布硬卡会自动查漏登。
- **v891 实证补齐**：`sec_daily` 补登（此前发布清单有、页面无）；`fund_jjcc`/`macro_extra`/`user_track` 三项文案订正；`_audit_dm_v845.py` 挂成发布无条件硬卡。CDP `DM_V891=PASS`（39 行 10 列逐行归位）。
- **v892 三项口径拍板**：① 状态文件顶层删 `antiHalluc`（前端零消费、每天虚刷 `appliedAt`），防幻觉功能本体（页面展示列 + `_anti_halluc_p0_*` 注入字段）保留；② `fund_jjcc` 维持 `concDate` 季度披露期，数值与 time 路径不动，仅把口径写进 DMCONFIG 可见 `src` 列；③ `sources.json` 因 3 处真实消费（死规则① 数据日期 / `_audit_pe_chain_v846.py` 单源例外硬卡 / `verify_sync.py` 标记串）不删本体，只删 `_note` 失真宣称并如实化两端 DMCONFIG 的 `sources` 行。`DM_V892=PASS`。


## §8e 资产配置表「定投金额（月）」列（v893）

- **列位**：「目标占比」之后、「进度金额」之前，全表 14 列（colgroup 合计 100%，新列 9%）。组首行 14 td（含 2 个 rowspan 组头）、续行 12 td、合计行 14 td；合法归位集合为 `[0..13]` 与 `[2..13]`。
- **口径**：`_dcaMonthly(code)` = `liveMonthly(code)` = 目标金额 ÷ `totalMonths()`（固定分期），已达标（`gapOf().gap <= 0`）与日限额标的（020712）为 0 → 显示占位「—」。**计划口径，不是台账实际投入**，已在 `strat-note` 写明。
- **同源链**：指数家族行 = 组内各标的月定投额之和；主动权益标的行 = 单只月定投额；计划外两类行 = 「—」；合计行 = 按已渲染行累计的 `sumMonthly`。进度金额 = 月定投额 × 已过期数 `_ME`，进度金额合计 = `sumMonthly × _ME`。旧 `_dcaPlanTotal()`（独立遍历 ALLOC_DEF 全表）已退役，避免与表格逐行口径分叉。
- **改动配方（加/删列必做四步）**：① colgroup + thead + 四类行模板 + 合计行同时增减 td；② CSS `th:nth-child` 数字列居中规则按新索引重锚；③ `_audit_alloc_cols.py` 表头列数 / 行模板 td 数 / 列序索引同步；④ 历史 CDP 探针里的硬编码列索引（`_probe_alloc_color.py` 9/11/12）与其静态锚点（`_audit_alloc_lag_color_v874.py` B27）同步。漏任一处＝发布链红或历史配方悄悄测错列。
- **验证**：`_probe_alloc_v893.py` 逐行按表头 x 归位 + 新列/进度金额倍数同源 + 合计配平 + 表头 nowrap 不溢出 + 「主动权益」零出现 + 无 JS 错误。

## 8e 资产配置表列名口径（v894 / v896 回正）

- 表头 14 列，第 8 列「定投金额（月）」＝计划每月应投（`liveMonthly`，目标÷总月数·固定分期）；第 9 列「累计应投」＝它 × 已过定投期数 `_ME`；第 10 列「**实际市值**」＝持仓市值（`mvMap`＝份额 × 最新净值，含浮动盈亏，v896 由不准确的「实际已投」回正）；第 11 列「进度滞后」＝实际市值 − 累计应投。
- **「实际市值」不是台账累计净投入本金**。v894 曾把该列改名为「实际已投」，名字暗示本金但值是市值，且被两个公式引用，属 v697d 同类「宣称≠实现」；v896 按数值口径把名字改回来，并在可见说明追加「不用于计算投入产出」。`strat-note` 必须保留「含浮动盈亏；非台账累计净投入本金」字样，静态硬卡 `_audit_alloc_cols.py` E03 / E04 / E05 分层卡死。若将来真要换成台账本金口径，须同时改取数、口径说明与 E01–E07，不可只改列名。
- **改名连带清单**：`index.html` 表头 + `strat-note`；`_audit_alloc_cols.py` 的 `ths[]` 断言与 C01；所有用 `col('列名')` 定位的 CDP 探针。历史版本探针按版本冻结保留，不回溯改名。

## 8f 定投执行融合资产配置后的结构（v895）

- 策略执行页 3 个 tab：`alloc` / `bt` / `review`；`plan` 已退役。`stp-alloc` 是唯一承载容器，所有内容由 `renderStratAlloc()` 拼进**同一个 `html` 字符串**再 `el.innerHTML = html` 一次写入：`renderStratTodo()`（上方折叠条）→ 主表卡片 → `renderStratPlan()`（下方折叠存档卡）。任何新增内容必须拼进这条链，事后 `append` 会被重写抹掉。
- 两卡用原生 `<details>`，不用按钮 + 事件委托：切换由浏览器负责，**但折叠态本身会随 innerHTML 重写而丢**，故另存 `window.__ALLOC_OPEN__`，在 `el` 上挂 `toggle` 捕获监听（`toggle` 不冒泡、捕获阶段经过祖先；`el` 不被重写），写入后按状态恢复。静态硬卡 `_audit_plan_merge_v895.py` G01–G03 + CDP V11 卡死。
- **`.strat-note` 是历史探针的定位串**：`_probe_alloc_v88x` / `_probe_alloc_v894` 等都取 `#view-strategy` 内第一个 `.strat-note` 当主表口径说明。待办条位于主表之前，复用该 class 会令探针读到错误文本却不报错 → 新卡一律用 `.alloc-note` + 内联样式（C05 硬卡）。
- 回撤预警标记只加 `<span>` 到 `nm` 单元格内部，**不加列**：`_audit_alloc_cols.py` 的 14 列表头 / 四类行 12 td 断言、`_probe_alloc_color.py` 的列索引 10/12/13 全部无需重锚。这是「融合而不加列」的关键约束。
- 存档卡为历史经验参数（常态期 / 分位<30 加倍档 / 资金源，11 行），明确标注「2026-09-29 v4 · 5 万口径 · 非当前执行依据」与「策略配置截至」；当前每月应投以主表「定投金额（月）」为准。旧「建仓期（当月实投）」表头清零（CDP V10）。

## 8g 投资逻辑 ①–⑧ 表结构（v1029 建、v1050/v1054 加列）

- ①–⑦ 普通层 **10 列**：`代码 / 中文名 146 ｜ 信号含义 300 ｜ 作用·方向 92 ｜ 三态 136 ｜ 生效作用 300 ｜ 引擎 78 ｜ 实测 76 ｜ 口径 300 ｜ 动作 240 ｜ 备注 240`，`min-width:1890px`（实测 1908）。⑧ 层准入表 **5 列**：`150 ｜ 300 ｜ 380 ｜ 320 ｜ 250`，`min-width:1400px`，无三态与生效作用列。
- 三个文案常量同在一个 IIFE 内、互不挂 window：`LOGIC_EFF`（v1050，`[作用点, 组合影响, 现状]`）、`LOGIC_MEAN` / `LOGIC_WHERE`（v1054，id → 字符串）。渲染只有两个出口：`logicRowHtml`（行模板，BT 与非 BT 两分支）与 `logicEffTd(r, knob)`（生效作用单元格）。**改文案只改常量**，不要在两处模板里各写一份。
- 「生效信号显示位置」蓝字在 `logicEffTd` 末行（`#2563EB` / 10px / 1.5）；⑧ 层没有这一列，蓝字「落地位置」写在含义格内。映射缺失时渲染「（未登记含义）/（未登记显示位置）」——出现这两个占位就是数据漏了，不是设计。
- 列宽是硬约束：新增列必须重算 `min-width` 与 colgroup 总和（v505d 事故：项目列 auto 导致全表错位）。表容器为横向滚动，538px 视口下左 3 列可见，属预期。

## 9. 组合回测页口径（v897 / `fw2_v897_bt_panel` 起）

> 这一页曾经「数字都算得出来、但语义反着说」。改这里之前先把下面 6 条对齐，否则很容易把一条对的口径改成错的。

| # | 硬口径 | 唯一实现 | 踩了会怎样 |
|---|---|---|---|
| 1 | **收益率分母 = 本金 + 实际动用的预算外备用金**（`capBase = cfg.budget + P.gridUsed`） | `btRun()` 里 `stats` 段 | 分母钉死 5 万 ⇒ 48.74% 被显示成 66.59%（v896 实证，P32②） |
| 2 | **未动用的备用金既不进期末市值、也不进分母** | 同上；`endV = P.cash + Σqty·nav` | 算进分子＝「没进场的钱也在赚钱」的假高收益 |
| 3 | **「仅本金」口径另存 `retBase`，与主口径并列显示，不许合并/替换** | 统计卡「策略·总收益(仅本金)」 | 合并成一个数＝把「资金规模差异」藏起来，用户无法判断 |
| 4 | **差值一律「策略 − 对照」**；回撤是负数指标，策略更浅应为**负**差值（标红） | `card()` 第 3 参数 + 各卡传参 | 传 `hold.mdd - strat.mdd` ⇒ 策略更差时得正数、染绿（v896 实证，P32①） |
| 5 | **日期标签分三口径**：distinct 净值日期（含货基每日）/ 日历日 / 工作日；`annRet` 用日历天 | `calDays`、`curCalDays`、曲线 hint | 把净值日期数写成「交易日」（3281 vs 2390，P32③） |
| 6 | **截止日上限 = 数据 asOf，且要在数据到齐后回写** | `btMax` + `btLoad().then` 里 `eEnd.setAttribute('max', asOf)` | 只读首屏 `BT_CACHE` 会落占位值 `2026-12-31`；硬编码则选不到更晚日期（P32④）
| 7 | **回撤预算 = 用户亲口给的上限（当前 20%），不得由代码猜** | `btCfg().ddBudget`（默认 20）+ 一次性迁移 `fw2_v898_bt_ddbudget_migrate` | v897 默认写 35% 并在文案里括「可忍 25–35%」——那是**代码替用户编的风险偏好**，直接导致「只用了 35% 预算」这类错误结论（P32⑥） |
| 8 | **占用卡要带方向**：`h = ddBudget − |mdd|`（余量>0 绿 / 越界<0 红）；**Calmar 用严格口径** `(年化 − 无风险)/|回撤|`，达标线 `(目标年化 − 无风险)/回撤预算`；无风险利率走输入框 `btIn_rf`（默认 1.59%＝中国货币网 2026-11-10 10Y 国债 1.5880%） | `card()` 第 3/4 参；`ddCap`、`stats.rfUsed`、`calmarS` | 恒灰看不出越界；简版 Calmar（不扣无风险）会把「跑赢定存的部分」虚增，达标线也跟着虚高（v899 前：1.44 vs 0.50；v899 后：1.32 vs 0.42） |
| 9 | **备用金是「额外追加」，不占 5 万本金**；主口径分母＝本金＋实际动用追加，另列「仅本金」口径 | `capBase = cfg.budget + P.gridUsed`、`retBase` | 把追加当成「5 万内划出」会让两个口径混成一个，48.74% 与 66.59% 无法区分（P32②） |
| 10 | **结果区信息分层，不平铺**：固定四层——①结论条（✓/✗ 达标 + 差多少 + 一句诊断）②两行仪表（年化进度、回撤预算用量）③策略 vs 对照表（差＝策略−对照）④折叠 `<details>` 明细（档位/分年度/流水）。新增指标先决定放第几层，禁止再往平铺卡墙里塞 | `conclBar`、`gbar`、`cmpHtml`、`detailHtml`（tag `fw2_v900_bt_layout`） | 13 张同尺寸同权卡把结论/对照/明细压成一样重，读者要做减法，也看不出「差 3.61pct 是策略问题还是资金问题」（v900 前的用户原话：不够清晰明了、逻辑性不强） |

- **v901 起不再有「口径 / 收益口径」两行提示**（tag `fw2_v901_bt_hint_remove`）：规则文本（建仓 40/35/10/15、网格档距、止盈止损、再平衡带、分母含追加、年化按日历天、严格 Calmar 与无风险 1.59%）只在本文件 §9 与本页结论条体现，页面不再铺成文说明；改口径先改这里，别指望页面自己会解释。

配套不可逆的几处：
- **`tgtAt(d) = (1+目标年化/100)^((d - curve[0].d)/365.25天)`**，以 `curve[0]` 为 1.00 原点；图例/系列/颜色（`#9a4708` 琥珀虚线）三处必须同步，少一处图例就少一条。
- **`Calmar = ann / |mdd|`**、**回撤预算占用 = |mdd| / 回撤预算**：分母为 0 时返回 0，不许 return NaN。
- **分年度收益**：`yrMap[y] = {first, last}`，逐年首末净值求当年收益、**不复利**，超额 = 策略 − 对照。
- **档位表必须有「现金/未部署」行 + 「合计」行**，且合计值 = `stats.strat.end`（与期末市值同源），否则四档加总永远差一截（P32⑤）。
- **交易流水汇总**依赖逐笔 `trades[i].side ∈ {'buy','sell'}`；给 `Px.trades.push` 加新类型时，汇总三元组会漏，必须同时补分支。

### 9b. v902–v903 阈值分组、减配口径与 band 语义变更（2026-11-12）

- **阈值分组（v902b 起）**：`BT_PF` 11 只，宽基 base 4（001015 / 012761 / 023917 / 022438）、进攻 off 4（160422 / 012920 / 020712 / 016452）、黄金 hedge 1（000307）、国债 hedge 1（511260）、现金 bond 1（000912）。四组归属由各标的 **2017-05-07 起** 的实测 vol/mdd 决定（`pfBasis(code)` 实时算，页面同源）。
- **v903 止盈②退役**：`BT_PF` 的 `tp1/tp2` 全部清零，止盈分支代码保留但不触发（便于回滚）。「越涨越减配」改由 `btRebalance` 的**标的级只上带**实现：目标市值 = `T.per[code]` 归一化 × 当前总资产（现金＋全部持仓市值）；市值 > 目标 × (1+band) 就卖出至目标，跌破不补。
- **band 语义变更（最易踩）**：v903 前 `cfg.band`（默认 5）是「档位占比偏离提示」的带宽，只影响标红与提示；v903 起是「单标的减配带宽」（默认 25），直接驱动卖出。`btCfg()` 读到 `band ≤ 10` 一律重置为 25 并 `console.warn('BT_BAND_MIGRATED')`。**任何新增依赖 band 的逻辑，必须先确认拿到的是新语义。**
- **减配资金停在现金**（用户 2026-11-12 拍板）：只减不补、卖出的钱不自动转入其他标的。2017 起实测期末「现金/未部署」35.91%（目标 10%），底仓/进攻分别低于目标 13.65 / 15.74pct——这是设计选择不是漏算，页面动作口径已写明。
- **止损口径未变**：`pf.sl` 触发 `trySell` 清仓该标的、`sellLvl` 归零；之后网格可重新买入。
- **`000912` 特例**：`BT_PF['000912'].bd = 0`，不参与减配（现金等价物反复买卖无意义）。

### 9c. v904 五层信息结构 + 参数区降级（2026-11-12，本地草案）

用户拍板的三问：①参数区同意降为「运行条＋抽屉」②止损卡必须明写「清仓」③曲线把减配点、止损点一起标。

| 层 | 内容 | 实现 / id | 约束 |
|---|---|---|---|
| L1 结论 | `conclBar`：✓/✗ 达标 + 三个原子数（年化差多少 / Calmar 与达标线 / 回撤预算用 %）+ 一句诊断 | `fw2_v904_bt_concl_absorb` | 两行仪表（`gbar`/`gaugeBox`）与结论条重复算「回撤预算占用」，**已不再拼进 `out.innerHTML`**；变量与函数仍留（死代码，可后续清） |
| 运行条 | `#btRunBar`：起始日 / 截止日 / 可投资金 / 运行回测 / 全部参数 ⚙ / `#btRunSum`（一行「当前规则：减配 ±25% · 止损 8% · 网格 3%」） | `fw2_v904_bt_param_drawer` | 摘要独占一行（内联会挤成两行）；`_num()` 整数化，避免 `25.00%` / `¥500.00` |
| 抽屉 | `#btDrawer`（`display:none`）分「资金与区间 / 规则阈值 / 目标与口径」三组 | `fw2_v904_bt_drawer_btn` | **所有原 `btIn_*` id 必须原样保留**，否则 `go()` 收参与 `change` 监听（`btIn_` 前缀 + 250ms 防抖）会断 |
| L2 对照 | `cmpRows` 5 行（年化 / 最大回撤 / Calmar(严格) / 期末市值 / 交易笔数）+ `cmpSwap` 一句换算 | `fw2_v904_bt_cmp5` | 其余 4 行下沉 `cmpSub` 进 L5「对照口径细节」；换算句 = `|回撤差| / |年化差|`，分子为 0 时改文案不写「少亏 inf 块」 |
| L3 规则 | 三卡（减配 / 止损 / 网格），每卡「触发 · 动作 · 资金」三要素；止损动作 **红字加粗「清仓该标的全部持仓」** | `fw2_v904_bt_rules` | 数值由 `res.pfTable` 聚合（`_slBy`/`_gsBy` 按档位），不写死；阈值明细折进 `<details>▸ 按标的阈值（11 只）` |
| L4 证据 | 曲线 `markArea`＝最深回撤段（`_nearestX` 把峰谷日期映射到抽样类目索引）+ `markPoint`＝减配/止损触发点（最多 12 个）+ 分年度表**提到明面** | `fw2_v904_bt_chart_marks` | 类目轴标注必须用**索引**（`{xAxis: idx}`），用日期字符串会静默不显示；抽样 `step = ceil(len/500)` 故日期要经 `_nearestX` |
| L5 明细 | 期末档位占比 + 对照口径细节 + 交易流水（带类型筛选） | `fw2_v904_bt_trade_filter` | `btFilterTrades(k)` + 行 `data-t`；v903 已退役止盈档位，**止盈①② 按钮已删**（否则恒 0 行） |

- **总装顺序不可随意调**（`out.innerHTML =` 一行）：结论条 → 三条提示（asOf/备用金/网格）→ 对照表 + 换算句 → 规则三卡 + 阈值展开 → 曲线 → 分年度 → 明细 `<details>`。
- **`_num` 必须定义在 `conclBar` 之前**：`var` 会提升但赋值不会，放在 `ruleHtml` 之后会让整页弹「回测失败：_num is not a function」（本轮真踩，`fw2_v904d`）。
- **曲线必须跟随容器宽度**：`mountChart` 不自带 resize，挂 `ResizeObserver` 观察 `#btChart`（`fw2_v904f`），否则窄屏停在宽屏 canvas 宽度、整页横向溢出（实测 538px 视口溢出 433px）。
- **验收口径**：数字必须与 v903 逐项一致（2017-05-07→2026-09-28、5 万＋备用金 1 万：年化 6.08% / 回撤 −7.37%（对照 −15.42%）/ Calmar 0.61 / 预算占用 36.85% / 期末 ¥98,369.35 / 34 笔）；canvas 在页面滚动后**截图抓不到**（合成问题），取证改用 `canvas.toDataURL()` 导出。


### 9d. v905 对照表 7 行 + 总投资金额口径 + 「减配」改称「止盈减仓」（2026-11-12，本地已核验、未发布）

| 项 | 口径 | 实现 | 约束 |
|---|---|---|---|
| 对照表顺序 | 投入 → 时长 → 结果 → 风险 → 性价比 | `fw2_v905_bt_cmp7_tp_rename` | 7 行：总投资金额 / 投资年限 / 期末市值 / 总收益率 / 年化收益 / 最大回撤 / Calmar(严格)；**交易笔数下沉 `cmpSub`**（它是操作量，不是投资结果） |
| 总投资金额 | 本金 + **实际动用**的备用金 | `res.cfg.budget + S.gridUsed` | 不是设定额度（`gridFund` 10,000 只动了 6,500）、更不是累计买入流水；剩余备用金另起一行 `备用金未用尽` |
| 总收益率 | 与总投资金额**同分母**（`capBase`） | `S.strat.ret` | 必须与「总投资金额」自洽：`期末市值 / 总投资金额 − 1`。**不要用 `retBase`**（= `endV/budget`，分子含追加收益、分母只有本金，系统性高估；本机实测 96.74% vs 74.11%） |
| 投资年限 | 日历天 / 365.25 | `(new Date(S.end) − new Date(S.start))/86400000/365.25` | 不要依赖 `S.calDays`（渲染层未导出该字段）；`dateStr + 'T00:00:00'` 强制本地解析，避免 UTC 位移 |
| 止盈减仓 | 涨超目标 1+band 卖回目标 | `btRebalance`（未改逻辑） | **只改展示文案，`trades.type` 保持 `'再平衡'`**；筛选键 `data-k`/`data-t` 与 `actMark` 过滤依赖该值，改 type 会同时打断流水筛选与曲线标注 |
| 差列单位 | 收益率差 = pct，金额相对差 = % | `rN(nm, sv, hv, dv, u)` 第 5 参 | 期末市值这类行必须传 `'%'`，否则 `+5.30 pct` 单位错 |
| 标题防挤 | 长 hint 会把 `h3` 压成两行 | `h3 style="white-space:nowrap"` + 脚注 | 加长 hint 前先看窄屏；口径补充说明放表下 `font-size:11px` 脚注，不进 `card-h` |


## 8g v896 列名回正后的分区与重锚（2026-11-11）

- **旧列名不是全局清零**：`index.html` 全文「实际已投」允许且仅允许 2 处，都在表头 JS 注释块里——v894 改名史实 + v896 回正映射。现役表头与 `strat-note` 必须零残留。故 E04 硬卡用**精确形态**判定（`实际已投 = 当前持仓市值` / `目标 − 实际已投` / `实际已投 − 累计应投` / `<th>实际已投</th>` 四种），不能用 `'实际已投' not in s`，否则会误删护栏锚点。E06 反过来卡死史实注释必须保留。
- **改名的连带面比想象大**：`_audit_alloc_cols.py` A03b（`ths[9]`）/ C01 / E01 / E03 是发布硬卡，漏一处直接拒绝发布；`_probe_alloc_progress.py` 的 `col('实际已投')`、`_probe_alloc_v893.py` 的 `ths[9]['t']` 是复用探针，漏改会静默取到 `-1` 列。历史版本专用探针按版本冻结，不回溯改名。
- **分层硬卡防「改回名字又偷偷改数」**：E07 卡 `_dcaProg` / `_dcaMonthly` / `liveMonthly` 三处函数实现原文不动（注意 `_dcaMonthly` 真实形态带 `typeof` 守卫，别凭印象写锚点）；A02/A03/B03–B05/D01–D07 继续卡 14 列与同源。
- CDP 探针 V1 除列序外额外断言「表头零旧列名」，V1b 断言「口径说明零旧列名 + 投入产出禁用声明可见」；线上核验 A14 / C9 把同一判定延伸到 `git/blobs` 与 Pages 实况，避免本地对了、CDN 还是旧字节。

### 9e · v906 备用金不限额 / 投资口径三行 / 零头

| 指标 | 取值 | 必须自洽的点 |
|---|---|---|
| 总投资金额 | `预算 + 累计动用备用金`（`stats.gridUsed`） | 备用金不限额时＝实际累计花掉的总额，不再是固定 `+10,000` |
| 累计买入 | `Σ trades(side=buy).raw` | 含卖出回款再买，是**周转量**，不等于投入 |
| 净投入 | `累计买入 − 累计卖出` | 反映"还压在场内"的自有资金 |
| 总收益率 | `strat.ret`（分母 `capBase = 预算 + gridUsed`） | 与总投资金额同分母；**末期口径**，后投入资金未按期初计权，属保守读数 |

实现要点：

- **不限额哨兵**：`P.gridFund === null` 表示不限额，`0` 表示预算内（不开备用金）。判定必须写 `Px.gridFund !== 0` —— 写成 `!= null` 会把哨兵本身排除（`null != null === false`），表现为 `gridUsed` 恒 0、总投资金额倒退回本金。
- **不限额时的三处特殊处理**：`need` 用 `Infinity`（否则 `null < amt` 恒真、每笔都买不进）；`gridFund -= amt` 必须跳过（`null` 参与算术会被当 0）；`gridOk` 对 `null` 直接放行。
- **零头**：`gridAmt` 是单档金额，余额在 `(0, gridAmt)` 时改为按余额买，否则余额永远凑不够一档、`gridFundLeft` 永久为正且页面显示"未用尽"却再也不动。
- **金额精度**：流水 `t.amt` 是 `Math.round` 后的展示值，累计买卖必须用 `t.raw`，否则几十笔叠加会出现与总投资金额对不上的尾差。

### 9f · 持仓过程四图（v910）

容器：`#btPosChart`(320px) / `#btDDChart`(190px) / `#btMonChart`(250px) / `#btAttrChart`(290px)，插在净值曲线 `#btChart` 之后，标题「持仓过程」。挂在同一个 `setTimeout(..., 0)` 回调末尾，各自 `try/catch` + `console.warn`。

数据全部在 `renderBacktest()` 内由 `curve / trades / seriesBy` 现算，**不新增 `btRun` 返回字段**：

| 序列 | 构造 | 口径要点 |
|---|---|---|
| `_posSeries[code]` | 逐日推 `qty`（buy 加 `amt/nav`、sell 减 `min(amt/nav, pre)`），市值 = `qty × nav` | nav 取 `seriesBy[code].seq[d].nav`，停牌日沿用上一有效值；**月末覆盖**；`qty=0` 写 `null` 断线（写 0 会让所有线压在 0 轴） |
| `_posTot` | 同一时刻各标的市值之和 | **挂右轴** `yAxisIndex:1`——单只 5–8 千、合计 2–5 万，同轴会把单只压平 |
| `_ddSeries` | `v / 峰值 − 1` | 日频，面积倒挂 |
| `_monRet2` | 月末净值环比 | 柱状，正绿 `#047857` / 负红 `#B91C1C` |
| `_attrRows` | `mv + sell − buy` | 降序；**合计必须等于 `期末市值 − 累计买入`**（v910 实测 20,050.11 = 80,050.11 − 60,000） |

硬约束：本页 ECharts 只有 `line` / `bar` / `pie`，**heatmap / scatter / custom 会被静默丢弃**（见 PITFALLS P40）。

尺寸同步：`mountChart` 已在 v911 统一挂 `ResizeObserver`（`init` 后 `observe(el)` + 立即 `resize()`，`dispose` 前 `__ro.disconnect()`），窗口缩放 / 抽屉展开 / 面板显隐都会重绘。**判断布局宽度必须用 `canvas.getBoundingClientRect().width`，不能用 `canvas.width`**（后者是 DPR 绘图缓冲，会差 1.5–2 倍，见 PITFALLS P41）。

标题层（v912）：四图各有独立小标题 `① 分标的持仓市值` / `② 回撤水下` / `③ 月度收益` / `④ 收益归因`，各配一句 11px 灰字口径说明；大标题 `持仓过程` 的 hint 只留读法（四张图连看：谁在长 · 跌多深 · 哪个月难受 · 谁在撑）。标题是 HTML `<div>`，**不要**改成 ECharts `title` 配置——图内 title 会占 `grid` 顶部空间并与 legend 争位，窄屏更糟。说明行在 530px 内容宽下单行不折行，新增文案前先按此宽度估字数。

### 9g · 自选基金池与回测标的池（v913）

**子模块**：`#dcPoolWatchWrap`（tab `data-dc="pool-watch"`，排在 `overview` 之后），入口 `renderPoolWatch()`。数据三源合并：

| 来源 | 存储 | 写入方 |
|---|---|---|
| 自选表 | `watchlist-data.json` → `window.POOL_WATCHLIST` | 助手手工维护（生产链外，2026-10-22 后未更新） |
| 筛选池转入 | `localStorage.fw2_watch_added_v1`（无 `manual` 标记） | 「筛选基金」操作列 `data-pool-act="toWatch"` |
| 手动加入 | 同上，`{name, addedAt, manual:1}` | 本 tab 工具条 `#pwAddCode` / `#pwAddBtn`（支持「代码 名称」） |

剔除：`fw2_watch_removed_v1`（移除）、`poolHeldCodes()`（已持仓）。来源列按 `manual` 分「自选表 / 筛选池 / 手动」，note 三类计数分列。列集：**v914 起自选池改用精简 7 列**（`poolWatchCols()`，与资产配置/筛选池的 61 列全列集分开）：

| 列 | 取值 | 说明 |
|---|---|---|
| 名称 / 代码 · 来源 | `_meta.name` / `row.code` / `_meta.source` + `_meta.watchAt` 短日 | 三行小字，名称限宽 124px 折行（**必须** `inline-block + max-width + white-space:normal + word-break:break-word`，改 `nowrap` 会撑破列宽） |
| 档位 / 家族 | `_meta.e.role` / `_meta.e.family` | 双行，限宽 78px |
| 近1年 / 近3年 / 最大回撤 / 总分 | 直接复用 `poolColsAll()` 的 `iv_y1` / `iv_y3` / `mdd` / `score` 列对象 | 渲染与格式化仍在 `poolTableHtml` 内，别自己算 |
| 操作 | `opCell` 已买入 / 移除 | **竖排**（横排两按钮宽 ~110px 会把整表顶到 536px） |

实测 `scrollWidth=500 / clientWidth=501 / overflow=0`。资产配置池 61 列 / 4639px、筛选池 61 列，均未受影响；完整 64 列数据仍在两池可查。

**加载时序**：`loadPoolData()` 原只在 reload/首次进入基金数据时调用，`pool-watch` 分支漏调 → 自选表恒空。v913 在 `showTab` 的 `pool-watch` 分支先 `loadPoolData()`，并在 fetch 成功回调里检查当前 tab 是否仍是 `pool-watch` 再补渲一次。

**回测标的池**（`fw2_v913_bt_pool`）：

- 开关：`btCfg().pool`（`BT_KEY` 持久化），抽屉 `sel('pool', …)`，取值 `barbell`（默认，零回归）/ `barbell_watch` / `watch`。
- `btTargets(budget, cfg)`：`barbell` → `SIGNALS_CFG.barbell.funds` 原样（13 条，含 022676/007866 两只 w=0 候选）；其余两种模式把自选池里「不在原标的集」的代码追加（`barbell_watch`）或替换（`watch`）。
- 归堆：`btRolePile(role)` —— `底仓/缓冲→base`、`进攻/主题→off`、`海外独立→off`、`安全垫→bond`、`对冲→hedge`、其它→`off`。
- 权重：新增标的 `w = 该档非零 w 的中位数`（不能给 1，会被原标的 w≈10 压成 1%~2%），档内按 w 归一。
- `watch` 模式额外做一次档位归一：只在有标的的档位间按原 target 比例换算（缺档预算摊入其余档），否则全在进攻档时只用 35% 预算。
- 自选表要拉 `watchlist-data.json`，但回测闭包够不到 `loadPoolData` → 自带 `btEnsureWatchPool()`（相对路径 fetch，到位后 `__btGo()` 重跑一次）。
- `btRun` 返回新增 `poolInfo{ mode, planned, used, zeroW, skipped[] }`，摘要行据此回显「计划 / 实际建仓 / w=0 候选 / 缺日频代码」；`used` 必须排除 `w=0` 与无 `seriesBy` 的代码，才能与「按标的阈值」表只数（`res.pfTable.length`，v913 前硬编码 11）对齐。
- 阈值：新标的无 `BT_PF` 记录时 `btPF` 回退全局 `cfg`（sl/band/gridStep），不需要维护新表。

### 9g-b · 回测权重口径与「按基金类型」分档（v916）

- **权重口径＝每只固定占总预算 X%**（`btCfg().watchW` 默认 5，上限 45，抽屉 `#btIn_watchW`）。`btTargets` 里每只自选 `per = budget × watchW%`；同一档合计超该档目标 **85%** 时按比例压缩，压缩明细写进 `squeezed`（如 `off 99%→29.8%`）。
- **「杠铃 + 自选池」**：原杠铃标的只分「该档目标 − 自选占用」后的剩余预算，按原有 w 比例摊；自选 3 只各 5% 时不挤压原标的档位归属。
- **「仅自选池」**：**缺档预算不摊入其余档，直接留现金**（用户明确否决摊入方案）；空置比例写进 `idle`，摘要回显「缺档空置 85% 预算留现金」。
- **档位按基金类型判定 `btTypePile(code)`**（类型优先，`btRolePile` 仅兜底）：债/货币→`bond`；QDII/海外→`off`；黄金/商品（`type` 含其他/商品/另类 且 `family` 命中黄金/商品/原油/白银/REIT）→`hedge`；`family` 命中宽基白名单（A500/沪深300/中证500/中证800/上证50/红利/现金流/全指/MSCI/价值/成长/宽基）→`base`；其余 `type` 含 股票/偏股/指数 →`off`；都没有才回退 `role`。
- **画像加载是硬前提**：`poolProfileE()` 已加内嵌镜像懒加载（否则直接进策略页时 `FUND_PROFILES` 为 null、分档全落进攻）→ PITFALLS **P45**。
- `btRun` 返回的 `poolInfo` 透传 `watchW / idle / squeezed`，摘要行（`#btRunSum`）按模式回显，非 `barbell` 模式才出现自选权重段。

### 9g-c · 自选池列集回归三池统一（v917，用户 2026-11-12 要求）

- **口径**：自选池 `renderPoolWatch` 的 `cols` 从 `poolWatchCols()`（7 列精简）改回 `poolColsAll()`，与「资产配置」「筛选基金」**同一套 61 列、同一表头、同一列序**（实测三池 `thead th` 数量均为 61，前 12 列逐字相同：名称 / 代码 / 状态 / 档位 / 家族 / 收益36.27% / 风险27.47% / 经理27.47% / 产品8.79% / 总分 / 申赎 / 今年以来）。
- **操作列**：`opW` 108→170、竖排→横排（与筛选池 `opCell` 同款），末三列「申购限制 / 详情 / 操作」。
- **首列 sticky 恢复**：v915 关掉 `#dcPoolWatchWrap` 首列 left sticky 的三条覆盖整段删除（含表头 `top:0`），恢复与另两池一致的冻结首列。
  - **前提**：完整列集必然产生真实横向滚动（实测 `.table-wrap` `4566/509`），P44 的「`scrollWidth < clientWidth` 时 sticky 吞内容」不成立；`scrollLeft=1200` 与滚到最右（`4057/4057`）两种位姿下首列文字均可见（`firstTD.x=10`）。
  - **反向约束**：若日后又把自选池列集压到一屏之内，必须重新关掉 left sticky，否则首列内容会被裁（P44）。
- **名称列宽**：与筛选池完全一致（`td` 118px / 内层 `div` 105px / `overflow:hidden` / 全名进 `title` 悬浮 + 点击进基金透视），不是自选池单独收窄。
- `poolWatchCols()` 保留但不再被调用（v914 的 7 列定义仍在，便于回退）。

### 9g-d · 组合回测拆双入口 + 自选组合（v918，用户 2026-11-13）

**背景**：用户要求「组合回测里包含持仓组合回测、自选组合回测两项」，自选组合可选范围＝已持仓 / 自选池 / 筛选池三处。v913 曾有 `watch` / `barbell_watch` 两个遗留模式（只能取自选池），v918 保留它们但归到「自选组合」语义下，同时新增 `custom` 自由勾选模式。

**入口与路由**
- `renderBacktest()` 顶部 `btTab(v,t,sub)` 生成两个卡：`barbell`＝持仓组合回测（副标题「杠铃 11 只固定档位（原口径）」）、`custom`＝自选组合回测（副标题「自己勾基金：持仓 / 自选 / 筛选任选」）。
- 高亮：`on = (v==='barbell') ? cfg.pool==='barbell' : cfg.pool!=='barbell'`。**不要**写成 `cfg.pool===v`——旧的 `watch`/`barbell_watch` 会让「两个卡都不亮」或「亮错卡」。
- 点卡 → `cfg.pool = v` → `btSave(cfg)` → `window.__btGo()`。
- 面板显示条件 `cfg.pool !== 'barbell'`（不是 `=== 'custom'`）：旧模式也要能看到面板与「切换到自选组合」按钮。

**数据流**
- `btEnsureScreenPool()`：`fetch('./screen-pool.json')` → 失败走 `raw.githubusercontent.com/.../master/caifu/screen-pool.json` → 写 `window.SCREEN_POOL`；`window.__BT_SP_LOADING` 防重入。
- `btCustomUniverse()`：三池合并去重，`src` 优先级 **持仓 > 自选 > 筛选**；`pile` 用 `btTypePile(code)`（与 v916 分档同源，勿另建规则）；`hasSeq` 看 `BT_CACHE.rowsByCode[code]`，无序列的项标「无日频序列」并在跑回测时跳过（摘要行会列出来）。
- `btCuState() = { src:'all'|'held'|'watch'|'screen', kw:'' }`（`window.__BT_CU_STATE`）；`btCuSelected()` 读 `window.__BT_CUSTOM_CODES`，为空时回退 `cfg.customCodes`。

**权重口径（`btTargets` 内的分支顺序，顺序错会串模式）**
1. `mode==='custom' && wMode!=='fixed'` → 等权满仓：`pct=100/n`、`per=round(budget/n)`、`idle=0`；
2. `mode==='barbell'` → 原杠铃档位目标；
3. `else`（`barbell_watch` / `watch` / `custom+fixed`）→ v916 固定百分比（`watchW`%，缺档留现金，同档合计超 85% 压缩）。

**结果口径**
- custom 模式下 `tgtOut` 的四档目标＝勾选基金按 `pile` 汇总的真实占比，不再恒显杠杆档位 40/35/10/15。
- 透传 `customN / customWMode / eqPct` 到 `_poolInfo`，摘要行文案：「自选组合（等权满仓）（计划 N 只 / 实际建仓 M 只；N 只等权，每只 X%）」/「自选组合（每只固定 X%）（… 缺档空置 Y% 预算留现金）」。
- 空组合：`go()` 在 `btTargets` 前拦截，写「本次回测：自选组合未勾选任何基金」。

**事件绑定（IIFE 收尾处，改任一处都要把另外几处一起看）**
`[data-bt-tab]` 切 tab｜`[data-cu-code]` 勾选（change → 写 `__BT_CUSTOM_CODES` → `btSave` → 重跑）｜`#btCuSearch` 关键词｜`[data-cu-src]` 来源 chip｜`[data-cu-wm]` 等权/固定｜`[data-cu-act]` 预置（`barbell` 需 `filter(f => (+f.w||0) > 0)`，否则 13 只）｜`[data-cu-legacy]` 旧模式切 custom｜`window.__btCuRefresh` 供异步三池到位后重刷列表。

**验收基线（本地 8791，50,000 / 2021-01-04→2026-11-11 / sl=10 / band=25）**
- 持仓组合：年化 5.08%、计划 13 / 建仓 11、备用金 20 笔 ¥10,000、流水 41 行、面板隐藏。
- 自选组合等权 3 只（006373/270042/007817）：各 ¥16,667、年化 −1.83%、三只全止损清仓、期末 ¥48,005。
- 自选组合固定 5%：各 ¥2,500、空置 85%。
- 三池列表 66 项（持仓 23 / 自选 3 / 筛选 40），面板 509×418 无溢出。

### 9g-e · 删除「模式」下拉：回测口径固定为「固定预算」（v919，用户 2026-11-13 要求）

**背景**：v351 起参数抽屉有「模式」下拉，两项：
- `fixed` 固定预算（5 万从零建仓）：按 `btTargets` 的档位目标金额、在标的序列起点一笔建仓；
- `real` 真实持仓口径（台账买入驱动）：读 `localStorage.fw2_trade_ledger_v1` 的买入流水，用区间内首笔买入的**日期与金额**建仓。

2026-11-13 用户看过两者口径说明后要求删除 `real`。理由（实测）：`real` 是**混合口径**——只有台账在区间内买过的标的走真实分支，没买过的仍回退按档位目标建仓（判据 `ledgerBy[code] && ledgerBy[code].length`），名字与实现不符；且台账在本机常为空，一开就红字拒绝跑。

**删除清单（六处，缺一处就会留孤儿逻辑）**
1. `btCfg()`：`mode` 字段保留但合并 localStorage 后**强制** `d.mode = 'fixed'`（旧配置残留 `real` 就地压回）；
2. `btRun()` 开头：删 `ledgerBy` 整段（含 `LEDGER_KEY` 读取、按 code 分组、按日期排序）；
3. `btRun()` 建仓处：删 `realFirst` 分支，只留 `var amt = s.targetAmt;`；
4. `renderBacktest()` 抽屉：删 `sel('mode', …)`，替一行静态说明；
5. `go()`：删 `btIn_mode` 读取，写死 `c.mode = 'fixed'`；
6. `go()` 数据加载前：删「`mode==='real'` 且台账为空 → 红字拦截」。

**残留检查**（`_chk_v919.py`）：`ledgerBy` / `btIn_mode` / `realFirst` / `mode === 'real'` 必须全为 0；`LEDGER_KEY` 应仍有 7 处（「交易台账」页在用，不动）。

**验收基线**：徽标 v919、`btIn_mode` GONE、年化 5.08% / 41 笔流水（与 v918 固定预算一致）；把 `fw2_bt_cfg_v1.mode` 手动改成 `'real'` 再重载 → `savedMode` 必须是 `fixed`。

**代价（如实记录）**：删掉后无法在页面上对比「按真实买入时点/金额的复盘曲线」；要恢复只能从 v918 备份（`D:\Temp\index_v918_backup.html` 若有）或发布历史里取回这段实现。

### 9g-f · 「策略 vs 对照」改按标的明细宽表 + 合计行（v920，用户 2026-11-13 五点拍板）

**用户原话**：「组合回测完成后需要形成一个详细的表格，结合策略VS对照表的形式，把策略VS对照表融合成一个表，新表格的字段策略VS对照的所有字段，但是必须是以具体明细标的展示，最下面才是合计。」五点拍板：①同档位的标的放一起 ②按 20 列宽表 ③标的回撤和波动「都保留」（不并成一列） ④新表替代原「策略 vs 对照」表 ⑤「差异归因」列加。

**数据接入点（`btRun` 内，函数末尾）**
- 新增 `perFund` 数组并随 return 导出（`poolInfo` 之后）。字段：`code/name/pile/d0/dEnd/closed/yrs/buy/sell/mv/net/cnt/gridN/gridAmt/targetAmt/hEnd/retS/retH/annS/annH/mddS/mddH/volS/volH/calS/calH/why`。
- 策略侧全部由 `P.trades` 聚合：`buy=Σ buy.raw`（含 `src='备用金'` 的网格买入）、`sell=Σ sell.raw`、`d0`＝首笔 buy 日、`dEnd`＝`pp.qty<=0` 时的最后一笔 sell 日，否则 `days[n-1]`；`mv=pp.qty×s.lastNav`（`P.pos` 未随 return 导出，故必须在 `btRun` 内算）。
- 对照侧＝`s.targetAmt × navEnd/nav0`：`nav0` 取 `seq[d0].nav`、`navEnd` 取 `seq[S.end].nav`（S.end 当天若缺行则回退 `s.lastNav`）——**与内核 B 的市值口径完全同源**，合计恒等于 `stats.hold.end`（实测 11 只合计与组合级 44.57% 一致）。
- 回撤/波动：`_dd(vals)` 逐点峰谷、`_vol(vals)` 日收益总体标准差 ×√252（脚本内私有实现，未改全局 `annVol`/`maxDD`）。货基 `seq[d].nav` 恒为 1 → 回撤 0、波动 0、收益 0，与内核一致。
- 年化用 `Math.pow(1+ret, Math.min(365.25/hDays, 3))−1`，与组合级 `annRet` 同封顶规则。

**渲染层（`renderBacktest`）**
- 原 `cmpRows`（9 行主表）删除；`rN/rT` 保留给「明细·对照口径细节」副表 `cmpSub` 用。
- 排序：`_pord = {base:0, off:1, bond:2, hedge:3}`，同档内 `b.buy - a.buy`（投入降序）。
- 列（23）：标的（名称(代码)+清仓徽章）｜档位｜建仓日｜年数｜投入｜卖出｜期末在仓｜净收益｜总收益率 策略/对照/差｜年化 策略/对照/差｜回撤 策略/对照｜Calmar 策略/对照｜波动 策略/对照｜笔数｜备用金买入｜差异归因。
- 表宽 1850px（`min-width:1780px` + `width:100%`，auto 布局）、外层 `overflow-x:auto`；**整表 `white-space:nowrap`**（见 P48 ②）。
- 合计行：`_sb=S.buyAmt / _ss=S.sellAmt / _sm=S.sumPiles`，`net` 强制由三者相减；比率与风险列直接用 `S.strat.* / S.hold.*`（组合级），末格写「组合级」。
- 行内闭合：逐只先把 `buy/sell/mv` 四舍五入到分，再 `net = mv+sell−buy`，`retS = net/buy`，并让「差」列由两个已舍入值相减 —— 保证表内能被手算复核。
- 差异归因 `why`：`止损清仓 / 止盈减仓×N / 网格×N / 再平衡×N` 用「 · 」拼接；全无则「买入后未操作」。

**验收基线（本地 8791）**：11 行（底仓 4 / 进攻 4 / 安全垫 1 / 对冲 2）；合计 `¥60000.00 / ¥36717.91 / ¥43496.56 / +¥20214.47`（相减闭合）；`+33.69% / +44.57% / −10.88pct`；`+5.08% / +6.49% / −1.41pct`；`−7.02% / −21.66%`；Calmar `0.50 / 0.23`；波动 `4.59% / 8.09%`；41 笔；`¥10000.00 ×20`。逐行 `rect.height` 必须全为 30px（有折行即列宽不足）。

**已知边界**：①未清仓的 8 只「回撤/波动 策略」与「对照」必然相同（同一净值序列、同一区间），用户已明知并要求两列都留；②自选组合的 `fixed` 权重与「缺档留现金」两种路径未逐项验证 `perFund`；③逐只 Calmar 不扣无风险利率（合计行扣，脚注 ④ 已写明）。

**v921 补充（逐只 Calmar 口径统一）**：`perFund` 的 `calS / calH` 由 `年化/|回撤|` 改为 `(年化 − rfUsed)/|回撤|`，`rfUsed` 就是 `btRun` 里 v899 引入的那个（`cfg.rf`，抽屉 `btIn_rf`，默认 1.59%），与组合级 `stats.strat/hold.calmarS` 同一公式；`mdd === 0` 记 0。脚注 ④ 同步改写。**注意**：`rfUsed` 是 `btRun` 的局部变量，`renderBacktest` 里要用 `S.rfUsed`（见 P49）。逐只加权平均不等于合计（金额与持有期不同），脚注已写明，不要拿它做校验。

**v922 补充（配色口径）**：本表统一走 `_oC(v)`＝`v>0 ? CHART.up : (v<0 ? CHART.down : '#71717A')`（中式：盈利红 `#b91c1c`、亏损绿 `#047857`），回撤策略列同规则；「差」列因配色翻转，语义改写为「红＝策略更好 · 绿＝策略更差」。**注意**：`CHART.up/down` 在本工程就是「涨红跌绿」，别再单独写死颜色；结论条用的是另一套 `okCol`（状态语义），改配色时不要误伤。

**v923 补充（回测页配色口径）**：整页统一为「正数/盈利＝红 `CHART.up #b91c1c`、负数/亏损/回撤＝绿 `CHART.down #047857`、零＝灰 `#71717A`」。落点：明细表 `_oC`、摘要卡 `dcol`、副表 `rN`、按标的汇总与流水浮动 `_pColor`（三态）、风险 chips、月度柱 / 归因条 / 水下面积 / 净值图回撤区。**不在此口径内**：结论条达标状态色（`okCol` 绿 / `CHART.bad` 红）、流水动作类型色、报错红字、图表系列线色。新增着色时先问一句「这是盈亏还是状态/分类」，前者走 `_oC`/`_pColor`，后者别套红绿。


## v924 补充（自选组合回测：逐只参数口径）

- **逐只参数唯一来源**：`cfg.pf = {code:{w,bd,sl,gs,on}}`（`fw2_bt_cfg_v1` 内）。面板改动先写内存 `window.__BT_CU_PF`，再 `btSave`。
- **只在 custom 生效**：`btPF(code,cfg)` 里 `cfg2.pool === 'custom'` 才读 `cfg.pf`；`pool='barbell'` 仍走 `BT_PF_CONST`（内置预设），改自选组合里的同码标的不会影响持仓组合回测。
- **权重语义**：`w` 是该只占总预算的百分比。合计 >100 时 `btTargets` 按比例压到 100 并写入 `squeezed`；不足 100 的差额进 `idle`（留现金，摘要行回显）。
- **规则开关**：`on=false` 时 `btPF` 返回 `on:false`，该只只建仓、不执行止盈减仓/止损/网格；`sl=0` 是「设置止血损」（与 `on=false` 不同，止盈仍可触发）。
- **档位**：`btTypePile` 先查 `SIGNALS_CFG.barbell.funds` 的 `pile`，再按画像 `type/family` 判——杠铃标的的档位以杠铃配置为准（511260 曾被判「进攻」）。


## v925 补充（自选组合参数表 + 网格金额口径）

- **网格金额（ga，元/档）**：`cfg.pf[code].ga`。语义＝**每次网格触发买入多少钱**；与 `gs`（跌多少触发）相乘才是完整网格规则。默认取抽屉 `gridAmt`（¥500），逐只可改。
- **生效链路**：`btPF(code,cfg)` 返回 `ga`（custom 分支读 `cfg.pf[code].ga`，其余回落 `cfg.gridAmt`）→ `btRun` 网格段 `var _ga = (pfg.ga>0 ? pfg.ga : cfg.gridAmt)` → 用于 `gridOk` 余额判断与 `tryBuy(code,_ga,...)`。改 `cfg.gridAmt` 只影响没单填 ga 的标的。
- **仍为组合级、未逐只化**：备用金上限 `gridFund`、无风险利率 `rf`、本金 `budget`、起止日。
- **表格派生列**：`投入¥ = budget × w%`；`占投入% = ga / 投入¥`；`实测波动/最深回撤` 由 `btCuRef()` 从 `BT_CACHE` 现算（2017-05-07 起、日收益年化 252、峰谷回撤，货基 0，样本<30 给 —）。三者都**不落库**，随参数即时重算（`syncDerived`）。


## v926 补充（回测参数单一来源：组合级 ≠ 逐只级）

- **两层参数，各只有一个入口**：
  - **逐只级**（只对自选组合有意义）：`cfg.pf[code] = {w, bd, sl, gs, ga, on}` —— 权重% / 止盈带宽% / 止损% / 网格步长% / 网格金额¥/档 / 是否执行规则。编辑入口＝「标的与逐只参数」表的 12 列。
  - **组合级**（作用于整个组合）：`budget / start / end`（运行条）＋ `gridExt / gridFund / tgtAnn / ddBudget / rf / rebal / perFund`（表格上方「组合级参数」横条）。**这些不进逐只行**——它们对每只都一样，进表只会重复 N 遍。
- **id 复用约定**：组合级横条里的输入沿用 `btIn_gridFund / btIn_tgtAnn / ...` 这套 id。`go()` 用 `getElementById` 逐个读、document 级 `change` 委托按 `btIn_` 前缀触发 250ms 防抖 `__btGo`，所以**搬 DOM 位置不用改绑定**；代价是**同一 id 全页只能出现一次**，抽屉在 `pool=custom` 时必须不渲染这些 input（否则读到最后渲染的那个，值可能被空值带偏）。
- **抽屉条件渲染**：`pool=custom` → 只渲染建仓口径说明 + `btIn_pool` + 提示；被移走的全局兜底值（`gridStep/gridAmt/sl/band/watchW`）以 `type=hidden` 保留，因为 `btPF` 在逐只没填时会回落它们。`pool=barbell` → 完整抽屉（13 项）。
- **权重口径唯一化**：`customWMode` 在 `pool=custom` 下恒 `'manual'`。「等权」＝面板「等权重排」按钮把每只写成 1/N，不再有独立口径分支。


## v927 补充（自选组合参数表列序）

- **13 列（自上而下唯一口径）**：`基金名称 / 基金代码 / 档位 / 来源 / 权重% / 止盈带宽% / 止损% / 网格步长% / 网格金额¥/档 / 投入¥ / 实测波动·最深回撤 / 规则 / 操作`。
- **列身份**：名称格只放基金名（`esc(nm)`），代码格放 `sub`（6 位代码，非日频标的带「· 无日频」）；档位＝`pileTxt[x.pile]`（底仓/进攻/安全垫/对冲），来源＝`srcTxt[x.src]`（持仓/自选/杠铃）。这三格都是**只读派生**，不参与编辑。
- **联动三处必须同改**：`<thead>` 的 th 数量、`tbody tr` 的 td 数量、`tfoot td` 的 `colspan`（当前 13）。三者任一不同步，视觉上表现为表头错位或合计行留白。
- **编辑列定位**：仍靠 `data-pf="code" data-k="w|bd|sl|gs|ga|on"` 与 `data-cu-row="code"`，不靠 td 序号——所以重排列序不改任何事件绑定。

## v928–v932（2026-11-13，组合回测：滚动窗口 + 投入方式）

- **v928–v931 滚动窗口**：`btRoll(cfg, data)` 逐窗口 `cloneCfg` 后调 `btRun`；`btRollHtml(roll, S)` 渲染结论块 + B/C 矩阵 + 39 行明细（13 列，`min-width:980px`）。B 口径用 `_rollAvail` 白名单（只取进场时点已存在的杠铃标的，同档按 w 重归一）；C 口径固定 5 只长历史池。三处口径修正：货基按 `fund.isMoney` 放行（nav 恒 null）、相等判「平」（容差 0.05pct）、交易日历剔货基。
- **v932 投入方式**：
  - 入口：抽屉 `#btIn_investMode`（`lump|drip|base`）、`#btIn_baseRatio`、`#btIn_investPeriods`；`go()` 白名单校验后写入 `c.investMode/baseRatio/investPeriods` 并按 `fw2_bt_cfg_v1` 持久化。
  - 引擎：`_IV = {mode, periods, ratio}`（期数优先 `cfg.investPeriods`，否则 `(y1-y0)*12+(m1-m0)+1`）；`P.pos[code]` 增 `invested/dripDone/lastMo`、`P` 增 `invBase`；`tryBuy` 预算内买入累加 `invBase`；建仓段首期按模式、后续每月首投，对照侧（`B.pos`）同节奏。
  - **月首投点必须用 `_mfByCode[code][ym]`（逐标的当月第一个有净值的交易日）**，不能用全局日期并集的月首——货基元旦/节假日计提行会让权益标的整月跳过（实测 71 期只投 51 期）。
  - 分母＝`invested`（预算内 `invBase` ＋ 备用金 `gridUsed`）；`unused = budget - invBase` 只留在资产里、不进分子分母。收益率序列 `_vS = (pv - unused)/invested`，对照 `_vH = (Bv - bUnused)/bInv`，最大回撤从这两条序列上取。
  - 曲线：`(v - unused)/invested`（一次性仍 `v/budget`）。
  - 渲染回显：运行条 `#btRunSum` 显示投入方式与「已投＝预算内＋备用金／未投留现金」；明细说明 ⑤ 同步；② 说明在分批时改「对照同节奏」。
  - `cloneCfg(st, ed, avail, hold)` 的第 4 参用于按 `hold*12` 设期数，两处调用都要传 `h`，否则滚动窗口期数退回默认值。


### v933 补投与双口径回撤

- `_perOf(df)`：期数＝该标的可投月数（`max(start, dataFrom)` → `end`）；`_IV.explicit > 0` 时直接用 `_IV.periods`。首期 `amt/_perOf(...)`、后续 `perN = base ? max(1,pc-1) : pc`、循环条件 `dripDone < pc`。
- 全预算回撤：`stats.strat.mddFull = maxDD(curve.map(x=>x.v))`，与 `strat.mdd`（已投口径）并列；一次性两者相同。
- 结论条仅在 `S.dripMode !== 'lump'` 时显示括号内的全预算对照。


### v934 年线信号联动（C 组第一段：破 MA200 减半 / 破 MA20 清仓，T+1）

- **入口**：抽屉 `chk('sigYear')` → `go()` 写 `c.sigYear`（布尔）＋ `c.sigMa=200`；`btCfg()` 默认 `sigYear:false / sigMa:200`，并在合并存量配置后做**布尔归一化**（`d.sigYear === true || d.sigYear === 'true'`，防止手工改库把字符串 `'false'` 判成开）。
- **参数对象**：`btRun` 顶部 `_SG = { on, maL:200, maS:20, cut:0.5, warm:260 }`。`on=false` 时以下所有分支都不进入 → v933 口径逐位不变。
- **取数与预热**：`_rowsAll = rowsByCode[code].filter(r => r.d <= end)`；`rows = _rowsAll.filter(r => r.d >= start)`；建 `seq` 用 `_rowsAll.filter(r => r.d < start).slice(-260).concat(rows)`。**`allDays` 仍只吃 `rows`** —— 区间、曲线、分母不变；预热只服务均线（P54）。
- **均线预计算**：`seriesBy[c].ma = { [d]: {l, s} }`，用前缀和 `_sum[n]-_sum[n-200]` 求 MA200、`_sum[n]-_sum[n-20]` 求 MA20，`n < 窗口` 时置 `null`。O(n)，39 个滚动窗口 × 80 只也只多几毫秒。货基 `nav` 恒 1 → MA 恒 1，永不触发。
- **状态机**：`P.pos[code]` 增 `maSt`（1 正常 / 0 破 MA200 / −1 破 MA20）、`maPend`（待执行指令）、`sigOff`（已信号清仓）。**建仓当日按当天位置记 `maSt` 初值**，否则「入场即破线」会被当成刚跌破，买完次日就清仓。
- **T+1**：判定在每日循环末尾（网格/止盈之后、`btRebalance` 之前），只写 `pp.maPend`；执行在**下一交易日循环开头**（更新 `lastNav` 之后）按当日 `nav` 成交，流水 type 记 `年线减半` / `年线清仓`。跌破 MA20 直接 `'exit'`（不再先 `'half'`），回升不自动补回。
- **联动抑制**：网格买入加 `&& (!_SG.on || pp.maSt > 0)`；定投段 `_sigMute = _SG.on && (pp.sigOff || pp.maSt <= 0)` 只压策略侧，**对照片区照常**（保持「同节奏、不同规则」可比）。
- **渲染**：结论条追加一行「年线信号（C1）：MA200 … 触发 X 笔减半 / Y 笔清仓…」；`#btRunSum` 追加「· 年线信号 开（…）」；明细「差异归因」列补 `年线清仓×N` / `年线减半×N`（原先不认这两个 type，会显示「买入后未操作」）；滚动窗口卡追加「信号开时 39 窗同样带信号、不可与关闭时横比」。
- **stats**：`sigOn / sigMa / sigMaS / sigHalf / sigExit`。**注意 IIFE 必须写 `()`**——`sigExit: (function(){…})` 少一对调用括号，`check_js` 照样通过，但页面会把函数源码当数字打印（P56）。
- **实测口径**：一次性 关 0.55%/−0.11/47.89% → 开 0.29%/−0.24/27.47%；定投 71 期 开 0.76%/−0.08/49.73%（已投 ¥22,449.30、未投 ¥30,050.70、全预算最深回撤 −2.44%）。
- **已知缺陷**：`511260` 十年国债 2021-01-29 被 MA20 清仓且不回补，策略 +0.24% vs 对照 +22.97%（P55，待拍板豁免方式）。


---

> **文档恢复说明（2026-11-27 16:30）**：本文件在本轮编辑中曾被误覆盖为 4 KB 残片；已从 `D:\Temp\FRONTEND.md.bak_v1055pre`（73,139 B / 509 行）恢复 §1–§9 与 v1055 前内容。v1056–v1155 的 §10.x 明细暂缺（约 1,300 行），本节之后只补当前架构摘要与 v1156 新模块；历史章节需从备份或 README/INBOX 逐版补回，未补回前不要把本文件当作 v1056–v1155 的唯一真源。

## §10.46 v1056–v1155 变更索引（2026-11-27 从 README 重建，非原文）

> 说明：本节不是原 §10.16–§10.48 全文，而是按 README「当前进度」逐版条目提取的一行索引，供接手者定位版本与主题；详细实现仍以 README 对应条目和代码为准。索引按版本从新到旧排列。

- **v1155** · 2026-11-27 · v1155 第 3 项：标的池统一为「发现层」
- **v1154** · 2026-11-27 · v1154 第 2 项：策略工厂 v1（波动率目标 / 趋势跟踪，已发布）
- **v1153** · 2026-11-27 · v1153 012920 复盘改进第 1 项：T2b 条件化峰值回撤止盈 + T17 单只超配削峰
- **v1152** · 2026-11-27 · v1152 数据债第 1 项
- **v1151** · 2026-11-27 · v1151 P2-9 回撤账本补记 + JSON 导入
- **v1150** · 2026-11-27 · v1150 P2-9 实际回撤按 A+ 接执行层
- **v1149** · 2026-11-27 · v1149 P2-9 压力 20pp 接进买入冻结（历史；实际回撤已由 v1150 按 A+ 补接，见上条）
- **v1148** · 2026-11-27 · v1148 P2-11 三条边界收口
- **v1147** · 2026-11-27 · v1147 P2-11 从只读卡接成真正买入过滤
- **v1146** · 2026-11-27 · v1146 P2-11 终止风险闸门第一段只读卡
- **v1145** · 2026-11-27 · v1145 P2-9 单只 20% 接执行层
- **v1144** · 2026-11-26 · v1144 P2-9 组合风险闸门只读卡
- **v1143** · 2026-11-26 · v1143 012920 份额对账收口 + 活期宝按底层货基拆行
- **v1142** · 2026-11-26 · v1142 R2 定投保持关 + RB/BW/L1/TREND 只作手动参考
- **v1141** · 2026-11-26 · v1141 审计 P1：估值缺数据降级 + 证据分级 + 负边际移出生效叙事
- **v1140** · 2026-11-26 · v1140 ERP 固定 3% 口径
- **v1139** · 2026-11-26 · v1139 执行清单阶段2.4：今日待办 Top5
- **v1138** · 2026-11-26 · v1138 执行清单阶段2.3：按信号类型 SLA
- **v1137** · 2026-11-26 · v1137 执行清单阶段2.2：同日冲突优先级
- **v1136** · 2026-11-26 · v1136 执行清单阶段2.1：交易信号 act 四态
- **v1135** · 2026-11-26 · v1135 预算迁移一次性守卫
- **v1134** · 2026-11-26 · v1134 资产配置表标题预算 62,000→50,000
- **v1133** · 2026-11-26 · v1133 执行清单阶段1收口
- **v1129** · 2026-11-26 · v1129「我的持仓」新增账户口径对账卡
- **v1128** · 2026-11-26 · v1128 持仓信号隐藏活期宝等现金/货币基金兜底
- **v1127** · 2026-11-26 · v1127 持仓信号按持仓市值降序
- **v1126** · 2026-11-26 · v1126 宏观数据补丁
- **v1125** · 2026-11-26 · v1125 配置回测 V11 狙击筛选池加载时序
- **v1124** · 2026-11-26 · v1124 接手复核（文档轨，未改代码/数据、未重新发布）
- **v1123** · v1123 交接文件
- **v1122** · v1122：V11 赔率公式统一
- **v1121** · v1121：V11 狙击补运行回测 + KPI 压成 5 列 + 赔率门限统一 2.50
- **v1120** · v1120：交易信号页删除 V11 逐只执行行（2026-11-25，已发布 master `b3e2261f8c5c` / index 5,336,202 B / SHA256 `BC86EFD7A…
- **v1119** · v1119：V11 狙击从「交易信号」迁入「策略执行」（2026-11-25，已发布 master `2389e776e324` / index 5,338,041 B / SHA256 `7DAC3…
- **v1118** · v1118：5 万策略口径写进页面文案
- **v1117** · v1117：深跌买入出厂默认改为 10 万 / 每档 5,000
- **v1116** · v1116：801862 终止样本接入 2016+ 全池对照
- **v1115** · v1115：深跌买入接入「已终止指数 · 幸存者偏差校正」卡
- **v1114** · v1114：801862 补齐全历史日线与终止前 100 只最终名单；OMX 补最终 12 只（index-term v2，2026-11-25；页面/前端未动，徽标仍 v1112）
- **v1113** · v1113：新增「已终止指数 + 历史成分」数据集（index-term v1，2026-11-25；页面/前端未动，徽标仍 v1112）
- **v1112** · v1112：深跌买入补「区间曾深」+ 全池59（逐日机会）
- **v1111** · v1111：深跌买入焦点只看接近 70% + 买入区前移 + 组合默认最深 10
- **v1110** · v1110：核算块默认折叠 + 跨档「今日/对比日」日期对齐
- **v1109** · v1109：胜率后补「赔率」
- **v1108** · v1108：补「投入资金口径」——投入资金收益率 + 资金加权年化（XIRR）
- **v1107** · v1107：回测结果下方补每个指标的核算过程
- **v1106** · v1106：回测结果紧跟「档位回测」
- **v1105** · v1105：深跌买入显示顺序（方案 A，2026-11-24，index 5,283,743 B；数据未动）
- **v1104** · v1104：深跌买入六项全做
- **v1103** · v1103：子页签更名「深跌买入」
- **v1102** · v1102：分档股息率中位 + 便宜又深交集 + 距下档排序 + 窄屏紧凑列 + 预取骨架屏
- **v1101** · v1101：分档汇总加 PE 分位最低 + 组合池只选回撤最深 10 + 回撤表头点击排序
- **v1100** · v1100：分档汇总表 + 只选便宜一半 + 相对同类三态排序
- **v1099** · v1099：组合池按类别批量 + 估值「相对同类」列 + 跨档卡跟随类别
- **v1098** · v1098：快捷「距下档 ≤2pp」筛选 + 对照表 8 列 + 方案卡跟随排序
- **v1097** · v1097：监测卡「排序」开关 + 估值卡「同类别对照」
- **v1096** · v1096：先证伪三条补源路，再补两处可用性
- **v1089** · v1089：估值卡升 PE/PB 双分位 + 新增「今日跨档提醒」
- **v1088** · v1088：回撤档位新增「估值参考」卡
- **v1087** · v1087：回撤档位新增「多指数组合（共享资金池）」回测
- **v1086** · v1095：全指数 45 → 63 只（补境外 4 + 补齐 14 只 A 股）+ 估值卡全列
- **v1079** · v1080：资产配置「定投金额（月）／累计应投」改计划口径
- **v1078** · v1078：① 选品层 × 筛选规则口径统一（B 方案，2026-11-24，index 5,143,575 B，SHA256 `f799300eb1ae77b882f4e877fb25f70f45b…
- **v1077** · v1077：全量数据刷新 + 三处对比度与一处断言修正
- **v1076** · v1076：总纲五项冲突修复
- **v1069** · v1073：目标 4 行列序修正
- **v1068** · v1068：总纲「信号阈值（纲领）」入口挪到 ⑧ 准入规则之后
- **v1067** · v1067 · T10 开关：关 → 生效
- **v1066** · v1066：信号阈值（纲领）＝总纲内「独立入口 + 独立子视图」（方案 B，2026-11-23，index 5,102,781 B，SHA256 `6887474E79EE4B627225E3CB2…
- **v1059** · v1059：纲领与实验拆成两套——总纲三键独立存储、参数页恢复可编辑、页面去掉「母版」
- **v1058** · v1060：一次性迁移旧纲领值 + 清掉 tgGotoCard 死代码
- **v1057** · v1057：投资总纲改名后的可见文案一致性收尾
- **v1056** · v1056：投资逻辑升为独立一级模块「投资总纲」，回测参数迁回策略执行

## §10.49 网格计划：v1156 独立 → v1167 退役（当前态）

**当前态（v1172，2026-11-29）**：策略执行**不再有**「网格计划」独立页签，`data-st="gd"` 与 `#stp-gd` 均已删除；v1172 起策略页签收为 **8 个**；v1172 曾把等权基准 / 参数母版 / 策略复盘移入研究工具条，v1174 又按用户「这两个不该放这里」把前两者归位（见 §10.50b / §10.50d）。网格只作为杠铃策略的执行提示，继续在「交易信号 → 持仓信号」以 `T13 网格跟踪（网格买入）` 提示；v1168 起 **T13 覆盖全部非现金持仓**，同一跟踪指数只保留当前市值最大的一只出 T13 行，其余同指数基金不再出 T13 行（不是显示「未纳入」）。

**为什么退役**：按用户 2026-11-28「把这个删了吧，我认为没必要独立展示，只需要在持仓信号里提示即可」。网格不是核心-卫星之外的第三套仓；四档杠铃 40/35/10/15 已承担核心-卫星，网格预算独立，但买入份额市值仍计入所在桶，不做份额级拆分。

**保留的读取链**：`gdHydrate()` 仍在 `renderStrategyView()` 中执行，把 `localStorage.fw2_grid_plan_v1` 的逐只配置写入 `C.grid.pf`；`gdCfgOf` 仍导出为 `window.SIGNALS_CFG.gridCfgOf`，供 `signalEvalAll` 的 `T13` 段优先读取。`GD_PRESET` 七只（`012920 / 001015 / 160422 / 000307 / 022438 / 012761 / 023917`）仍优先使用原预设 `amt/cap`；其余非现金持仓不再落「关闭」，改由 `gdCfgOf` 按当前市值给自动预算。配置结构 `{ver,updatedAt,funds:{code6:{on,step,amt,cap,src,since}}}` 未变。

**自动预算（v1168，待用户确认）**：未配置或无预设的持仓，`cap = 当前市值 × 10%`，按 100 元取整、最低 **¥100**、最高 **¥1,500**；单笔 `amt = min(¥500, cap)`。这是为了不让碎片仓位被 ¥500/档 过度加仓的保守口径，不是用户确认过的预算规则；改公式只影响 T13 提示金额，不改持仓/流水/回测。

**T13 文案（v1168）**：所有非现金持仓都会生成 T13 行，`_gOn = true`；正常行 `sig='T13 网格跟踪'`，行动列「网格买入 ¥xxx/档 · 上限 ¥xxx · 预算内（逐只计划）」。旧的 `curSub='未纳入逐只网格配置'` / `plan='【不动】未纳入网格计划…'` 分支已不可达，代码保留但不再显示。**同指数去重**：`signalEvalAll` 在 `holdCodes` 后用 `window.holdRows()` 的 `mv` 分 `gdIndexKey` 组，按 `mv` 降序每组只留第一只；其余代码写入 `_t13Hide`，**不生成 T13 行**。`gdIndexKey` 通过 `window.SIGNALS_CFG.t13IndexKey = gdIndexKey` 导出，跨 script 块必须走 `C.t13IndexKey`；直接在 `signalEvalAll` 里 `typeof gdIndexKey` 判断会因闭包不可见而失效。

**死代码（暂留）**：`gdCardsHtml / gdRender / gdSave / gdReset / gdResetAll / gdUsage / gdRole / gdMoney / gdDedupeRows` 与 `.gd-*` CSS 已无 UI 调用；但 `gdIndexKey` 已被 T13 去重复用，**不能再当死代码删**。清理前必须保住 `gdHydrate / gdCfgOf / gdRead / gdWrite / GD_PRESET / gdIndexKey`。

**窄屏**：`#stratTabs` 媒体查询必须 `repeat(4,minmax(0,1fr))`、gap 3px、字号 9.5px、padding 7px 1px；538 实测 8 页签 4 列 × 2 行，每枚 125×44、`x=10/138/266/394`，工具条 4 件单行（96/56/56px），无横向溢出。写成 8 列会挤成一行，写成 6 列会 6+2 不好看。

**历史（v1156–v1166，仅供追溯）**：v1156 新增第 9 个页签与 22 张逐只卡；v1157 接 `gridUsage` 成交流水；v1158 增逐只 `since`；v1160 收成 7 只 / 合计上限 ¥6,000；v1166 按跟踪指数去重显示（24 行→11 卡、隐藏 13）。这些展示逻辑在 v1167 已不再渲染，阈值与配置口径仍由 T13 读取链继承。

**别碰**：不要恢复独立页签；不要猜已用金额（只认 `gridUsage`）；不要把预算独立说成市值不计入；不要把网格当第三套仓；不要新增 window 顶层键；不要用裸 `name === 'gd'` 做全文件断言（历史 changelog 注释仍含该串）。

## §10.50 策略执行页与信号执行链（v1136–v1172 当前态）

**策略执行页签**：v1172 起 `#stratTabs` 现役 **8 个**，v1173 首颗改「杠铃资产配置」，顺序为杠铃资产配置 / 配置回测 / 自选回测 / 深跌买入 / 赔率狙击 / 波动率目标 / 趋势跟踪 / 动量轮动。`data-st` 为 `alloc / bt(pool=strategy) / bt(pool=custom) / dd / v11 / sf(mode=vol|trend|mom)`；三个 `sf` 按钮共用 `#stp-sf` 面板。**v1174 起**：`#stratToolBar` 只留「策略复盘」（`data-tool=review`）；参数母版由回测页「回测配套」行进入，等权基准由三个择时页标题下的「等权基准（对照）」进入（见 §10.50d）。`__stratActiveTab` 白名单、`__stratPaneRender` 分支、`switchStratTab` 重画名单三处必须同步；面板容器 `#stp-alloc / #stp-bt / #stp-param / #stp-dd / #stp-v11 / #stp-sf / #stp-review`，**无 `#stp-gd`**。`renderStrategyView()` 进入页时仍先 `gdHydrate()`（供 T13 读取逐只配置），再按 active tab 渲染；`sfRender()` 无参时用 `sfCurMode()` 从当前 active 的 `data-sf-mode` 取模式，不再新增 `window.__SF_MODE`。

**信号表列**：持仓/自选/筛选/市场统一 9 列——信号 / 当前值 / 阈值 / 状态 / 执行 / 行动方案 / 数据日 / 来源 / 操作；表内 `min-width:1180px`，但 `.dc-card / .dc-body / .sig-wt-area` 必须 `min-width:0`、`.table-wrap` 必须 `max-width:100%`，否则 538 视口执行/行动/操作列不可达。

**act 四态**：`fw2_act_state_v1`，键 `pool:code:信号名`，值 `{st,at,upd,doingAt,doneAt}`；`pending → doing → done`，条件不再触发才 `expired`。已执行保留 45 天，过期记录保留 14 天；`actStateSync` 只对 `lvl==='act'` 建状态，不能在 `signalEvalAll` 里写状态。

**同日冲突**：`ACT_PRIO` 按 `sig.split(' ')[0]` 取规则码；T4 硬止损 / R6 硬止损 rank10 → T2 峰值回撤止盈20 → R7 再平衡30 → T1 阶梯止盈40 → T3 估值止盈45 → T16 卖出后破位减半50 → P2 单票暴露55 → TREND-DN/S-TREND 60 → T7/W2/S2 回撤补仓70 → T8 估值加仓75 → T13 网格跟踪/R3 网格买入80 → V11 狙击85；改信号代码首 token 必须同步改键，否则静默落 rank99。`actConflictMap` 按 `pool|code|name` 聚合，买入被更高 rank 且 `pending/doing` 的风控/拦截/卖出压制时，按钮 disabled 并显示「先 T4 硬止损」等中文名。

**按类型 SLA**：`ACT_SLA` 风控/卖出与拦截复核 T+1，网格/补仓/加仓 T+2，观察 T+5，季频/宏观 90 日，组合级不设；按周一至周五计，不含法定节假日。执行列只在 `pending/doing` 显示 SLA，`done/expired` 不显示也不计超时。

**今日待办 Top5**：`#todayTop5` 在 `#todayBand` 后、`#pfSrcNote` 前，`<details>` 默认收起，展开态 `fw2_tt5_open='1'`；`todayTop5Data()` 只收 6 位基金代码 + `lvl==='act'` + 非 `padRow`，排除 `done/expired`，按 `code|sig` 去重优先持仓，再用同日冲突；排序 `ACT_PRIO` → SLA（over > due > 正常）→ 日龄降序 → doing 优先 → 池优先级。卡片点击切 `showView('signal')`，筛选池切 `data-sigtab="screen"`、其余 `hold`；目标行 `data-sigkey` 加 `sig-row-hit` 1.8s，700ms 后要复查 DOM 是否被重写。

## §10.50a 策略执行 IA：策略工厂拆除，四策略各自成页（v1171 历史，2026-11-29）

**用户口径**：策略执行本身相当于策略工厂；这一级只放具体策略与策略回测，不再保留一个叫「策略工厂」的容器。工厂内若有多套策略，每套单独作为子模块，并按策略内容命名。

**v1171 历史态（现役 8 见 §10.50b）**：四桶资产配置 / 配置回测 / 自选回测 / 策略回测参数 / 深跌买入 / 赔率狙击 / 波动率目标 / 趋势跟踪 / 动量轮动 / 等权配置 / 策略复盘。前四个是配置与回测工具，中间五个是策略本体，最后一个是复盘；V11 狙击 可见文案统一为 V11 赔率狙击、页签简称 赔率狙击。

**四套经典策略命名**（原「策略工厂」下拉里的 `vol/trend/mom/port`）：
- **波动率目标**（`vol`）：单标的按已实现波动率缩放仓位，波动越高仓位越轻，用现金压回撤；参数有目标年化波动、再平衡频率。
- **趋势跟踪**（`trend`）：双均线只做多，快线在慢线上方满仓、下方空仓；参数有快线/慢线日数。
- **动量轮动**（`mom`）：全池按动量排序，每月持有正动量前 N 名，趋势转弱换出；参数有 Top N、回看日数。
- **等权配置**（`port`）：全池等权、每月再平衡，不择时的对照组；用于判断择时是否真的加分。

**共用面板与模式**：四套策略都渲染到 `#stp-sf`，`sfShellHtml(mode)` 按 `mode` 拼不同表单；单标的模式保留标的 `select`，组合模式保留组合池 `select`，`port` 不显示参数敏感性。模式状态只存隐藏 `select[data-sf="strategy"]` 与闭包 `SF_CUR`，由 `sfCurMode()` 从 active 按钮的 `data-sf-mode` 取值；**不要再新增 `window.__SF_MODE`**。切换时 `sfRender(mode)` 重建面板并重置 `SF_RAN/SF_LAST/SF_SENS`，异步回调用 `SF_CUR !== want` 丢弃旧结果。

**结果隔离**：本机结果键从单一 `fw2_sf_last_v1` 改为 `fw2_sf_last_v1_<mode>`，四套策略各存各的；旧单键不再读取。`sfSave/sfSaved/sfClear` 通过 `sfCfg().strategy` 取当前模式。`sfResultHtml` 组合结果头不再重复策略名（`R.port ? '' : label + ' · '`）。

**发现层与数据标签**：`gen_discovery.py` 的 `sourceName` 改「V11 赔率狙击」「经典策略候选」，`state` 改「策略回测候选」；V11 数据集标签统一「V11 赔率狙击信号」「V11 赔率狙击 · 运行回测 ETF 日线包」。

**实测（538 真渲染，2026-11-29）**：11 按钮各 82×44，第一行 6 枚、第二行 5 枚；波动率目标 39.02% / MDD −40.89%，表单 runbox 479×32 单行；趋势跟踪 70.06% / MDD −27.12% / Calmar 0.18 / 调仓 12；动量轮动 59.52% / MDD −32.02% / 调仓 101；等权配置 168.84% / MDD −21.96% / 期末 7 只各 14.3%；trend→vol→trend 切换 active 唯一、本机结果正确恢复。

**别碰**：不要把四套策略再塞回一个下拉容器；不要恢复「策略工厂」字样；不要把 `data-sf-mode` 与 `data-st` 混用；不要新增 `window.__SF_MODE`；不要把 `fw2_sf_last_v1` 旧单键当四模式共用；不要把这四套研究结果接实盘/下单。

## §10.50b 策略执行 IA：只留策略与回测，工具收进研究工具条（v1172，2026-11-29）

**用户口径**：你回复「按照你建议做」，即接受 V11 新名，并按助手建议把策略执行 IA 收紧为「只展示具体策略与策略回测」。v1171 的四策略页签中，`port` 只是不择时对照，不算策略；`策略回测参数 / 策略复盘` 是研究与复盘工具，也不应占策略页签。

**现役 8 页签**：四桶资产配置 / 配置回测 / 自选回测 / 深跌买入 / 赔率狙击 / 波动率目标 / 趋势跟踪 / 动量轮动。`data-st` 为 `alloc / bt(pool=strategy) / bt(pool=custom) / dd / v11 / sf(mode=vol|trend|mom)`；`V11 赔率狙击` 名称不再改。

**研究工具条**：`#stratToolBar` 紧随 `#stratTabs`，三个按钮：
- `等权基准（对照）`：`data-tool="port" data-st="sf" data-sf-mode="port"`，仍渲染 `#stp-sf`，内部 `SF_MODES.port` 改中文名「等权基准」；旧 `fw2_sf_last_v1_port` 本机结果继续读取。
- `参数母版`：`data-tool="param" data-st="param"`，仍渲染 `#stp-param`；`btCfgGo('plan')` 仍点 `#view-strategy [data-st="param"]`，现在命中工具按钮。
- `策略复盘`：`data-tool="review" data-st="review"`，仍渲染 `#stp-review`。

**状态**：`switchStratTab(name,pool,mode,tool)` 增第 4 参 `tool`；工具点击传 `true`，写 `#stratTabs[data-tool]` 为 `port / param / review`（`sf` 用 `sf:port`），清空全部 `.st-tab` active、高亮对应 `.st-tool`。`__stratActiveTab()` 优先读 `data-tool`，`sfCurMode()` 优先识别 `sf:` 前缀，避免无 active 页签时回落到隐藏 `select` 的旧模式。普通页签点击把 `data-tool` 清空。

**已修模式回落 bug**：从等权工具切回 `vol/trend/mom` 时，隐藏 `select[data-sf="strategy"]` 仍残留 `port`；旧 active 判定用 `sfCurMode()` 会拒掉新页签。现改为 `(mode || sfCurMode())`。实测 port→vol 出 39.02% / MDD −40.89%，port→trend 出 70.06% / MDD −27.12%，active 唯一、工具按钮失活。

**布局**：538 `#stratTabs` 4 列 × 2 行、每枚 125×44；`#stratToolBar` 单行 4 件（标签 44px + 三按钮 96/56/56px）。1440 页签单行、工具条独立一行。

**边界**：工具视图不持久化，刷新回默认「四桶资产配置」；等权基准只做对照、不生成买卖指令；`#stp-param / #stp-review` 仍保留，只是不再占页签；不新增 `window` 顶层键。

**别碰**：不要把等权基准放回页签；不要恢复「等权配置 / 策略回测参数 / 策略复盘」页签；不要用 `data-st` 冒充 `data-sf-mode`；不要把 `data-tool` 改成 `window` 状态；不要删 `btCfgGo` 的 `data-st="param"` 点击链。

## §10.50c 首颗页签改名「杠铃资产配置」（v1173，2026-11-29）

**用户口径**：你指出策略执行首颗页签「四桶资产配置」应叫「杠铃资产配置」。v1173 只改可见页签名，不改任何数据与口径。

**改动**：`#stratTabs` 首颗 `<button class="st-tab v-tab active" data-st="alloc">杠铃资产配置</button>`；8 页签数量、`data-st` 顺序、`#stratToolBar` 三入口均未动。徽标 `v1173`，tag `fw2_v1173_barbell_label`，`sfSave` 的 `ver` 同步 v1173。

**故意不改**：面板内标题仍「四桶目标 vs 实际 / 新钱分配路线 / 四桶缺口合计」，因为四桶是杠铃策略内部的四个桶；四档仍 40/35/10/15；T10 仍叫「杠铃再平衡（失衡）」。是否把内容标题也改成「杠铃」前缀，用户未要求。

**审计**：`_audit_plan_merge_v895.py` A01 改 v1173 文案，并断言 `>杠铃资产配置</button>` 存在、`>四桶资产配置</button>` 清零；A01 45/45 PASS。

**实测**：538 `ver=v1173 docW=529 innerW=538 errs=[]`，首枚 125×44、8 枚 4×2；1440 首枚 98×34、8 枚单行，无溢出。

**边界**：只改可见文案，不回测、不写持仓、不生成买卖指令；工具视图刷新仍回默认「杠铃资产配置」，持久化未做。

**发布闸门**：`verify_macro` 首跑因 amtD 2026-11-27 单日跳变 53.96% 判 FAIL；新浪 hq 当日沪深合计 19,997.94 亿 vs macro 20,176 亿，偏差 0.88%，属真实放量。已把 `amtD_series` 盲区末点改为优先用新浪 hq 独立核对（1.5% 容差，取不到/日期不符才退回单期跳变≤30%），`MACROCHECK=PASS`。已发布 GitHub `caifu/index.html` 5,738,300 B / master `d005b557bb42`。

**别碰**：不要连面板内「四桶」标题一起替换；不要把首颗 `data-st` 从 `alloc` 改掉；不要恢复旧页签；不要新增 `window` 顶层键。

## §10.50d 研究工具归位：参数母版回回测页，等权基准回择时页（v1174，2026-11-30）

**用户口径**：v1173 截图里只圈「等权基准（对照）」「参数母版」、没圈「策略复盘」，问「这俩个是不是不应该放在这里？」。判断依据：参数母版是回测参数的写入口，等权基准是择时策略的不择时对照组，都不是「研究复盘」；只有策略复盘该占研究工具条。

**改动**：①`#stratToolBar` 只留 `<button class="st-tool" data-tool="review" data-st="review">策略复盘</button>`；`data-tool="port"` / `data-tool="param"` 从工具条删除。②新增 `btAuxHtml()`，在 `renderBacktest()` 的卡片头之后输出 `.bt-aux` 行：`回测配套` + `参数母版`（`data-strat-jump="param"`）+ 说明「配置回测 / 自选回测只跑数，改口径从这里进」；配置回测 / 自选回测 / 持仓回测骨架都出现。③`sfShellHtml(mode)` 在「波动率目标 / 趋势跟踪 / 动量轮动」页标题下加 `等权基准（对照）`（`data-strat-jump="port"`）；`port` 页自身不放该按钮。④`bindStratTabs()` 在 `#view-strategy` 上挂一次性委托处理 `[data-strat-jump]`：`param → switchStratTab('param', null, null, 'param')`，`port → switchStratTab('sf', null, 'port', 'port')`；用 `host.__stratJumpBound` 防重绑，不新增 `window` 顶层键。⑤`window.btCfgGo` 旧逻辑点 `#view-strategy [data-st="param"]`，该按钮已删；改为直接 `switchStratTab('param', null, null, 'param')`，失败才回退 `renderBtParamPane()`。⑥新增 CSS `.bt-aux / .bt-aux-btn / .bt-aux-note` 与 `#stp-sf .sf-peer`。

**实测（线上，2026-11-30）**：538 `ver=v1174 docW=529 innerW=538 errs=[]`，页签 8 枚 4×2、`tabsH=91`、`toolsH=30.5`，工具条 `["策略复盘"]`；配置回测「回测配套」参数母版按钮 62×24，点击后 `dataTool=param`、`#stp-param display:block`、`#stp-bt display:none`；趋势跟踪「等权基准（对照）」106×24，点击后 `dataTool=sf:port`、`#stp-sf` 标题「等权基准 只做研究」；策略复盘点击后 `dataTool=review`、`#stp-review display:block`。1440 页签单行、`tabsH=34`、`toolsH=33.94`，两个入口位置与点击路径一致，`errs=[]`。

**审计**：`_audit_plan_merge_v895.py` A01f 改为「工具条只剩 `data-tool="review"`，`data-tool="port"` / `"param"` 不存在，且存在 `data-strat-jump="param"` / `"port"`」；A01 45/45 PASS。

**边界**：只调整入口位置，8 页签、四档 40/35/10/15、T10「杠铃再平衡（失衡）」、回测引擎、阈值与结果全部不变；等权基准仍只做对照，不生成买卖指令。

**发布**：`push_gh_v39.py`（`SKIP_GATE=1`）master `75ee71725eb7`，`caifu/index.html` 5,740,917 B / SHA256 `5DA0382AE0BEBA7C251CB03A98BA7B86A73357D051E58482984A16D03FD853F8`；`verify_sync --gh-only` PASS 六文件字节一致，Pages 200。**注意**：`gate.py --check` 在 `fund_monthly` 报 FAIL，根因是 10 只 QDII 的 2026-11 不完整月停在 11-26（发布文件 2.98 / 缓存 11-27 3.0408 等），非本轮前端代码；尚未重跑月频。

**别碰**：不要把「参数母版」「等权基准」放回 `#stratToolBar`；不要把 `btCfgGo` 退回点按钮的旧实现；不要新增 `window` 顶层键；不要改 8 页签与四档。

## §10.50e 策略复盘升第 2 个一级页签，研究工具条退役（v1175，2026-11-30）

**用户口径**：v1174 截图红框圈住「研究工具 / 策略复盘」，要求「策略复盘作为单独一个子模块展示，放在杠铃资产配置后面」。它本来就是月度复盘页（月份下拉 + 月度结论 + 四表），应是一级页签，不是工具条里的附属入口。

**改动**：①`#stratTabs` 在 `alloc` 后插入 `data-st="review">策略复盘`，8→9 页签：杠铃资产配置 / 策略复盘 / 配置回测 / 自选回测 / 深跌买入 / 赔率狙击 / 波动率目标 / 趋势跟踪 / 动量轮动。②`#stratToolBar` 整条删除（唯一工具已进页签），`.st-tools-lbl` / `.st-tool` CSS、`bindStratTools()` 及初始化调用一并删；`switchStratTab` 的 `isTool` 改为 `!!tool || name === 'param'`，复盘按普通页签走 `data-st`，`data-tool` 只记 `param` / `sf:port`。③「回测配套 / 参数母版」`data-strat-jump="param"` 与「等权基准（对照）」`data-strat-jump="port"` 保留；点击仍分别 `switchStratTab('param',null,null,'param')` / `switchStratTab('sf',null,'port','port')`。

**538 布局**：`#stratTabs` 媒体查询 `repeat(4)` → `repeat(5)`，9 项排 5+4，每枚 99×44，`tabsH=91`、`overflow=false`；1440 单行 9 枚、`tabsH=34`。

**复盘表 538 破版修复（同轮顺手）**：表 1 固定列 120 + 160×3 = 600px、容器仅 475px，第 5 列「判语」被压成 0 宽，行高从 60 涨到 200+；表 2 同样末列 0 宽；表 3 七列自然宽 809px 被 `.rev-sec{overflow:hidden}` 裁到只剩前四列。修法：①`renderStratReview` 新增 `_wrapRev(scope)`，给 `#revBody` 内每张 `table.rev-tbl` 外包 `div.rev-scroll{overflow-x:auto}`；②`_rerender`、回执/核对点击、`loadSigHist` 回调每次重写 `#revBody` 后都调 `_wrapRev`，防包裹层被 `innerHTML` 冲掉；③≤600px 表 1 压成「指标 84 + 本月/上月/变化各 104 + 判语余宽」，表 2 隐藏 `.rev-spacer`、标的 170 + 净盈亏/占比各 100，表 3 保留横向滑动。移动端列宽覆盖必须写在 `@media(max-width:1150)` 的 160px 数字列规则之后，否则被后者反压。

**验收**：本地 1440 点复盘 `dataTool=""`、`active=策略复盘`、`#stp-review block`、`#stp-alloc none`、`errs=[]`；538 `tabsH=91`、5+4、复盘表 1 五列同屏、`maxRowH=60`、`errs=[]`；点「配置回测」后的参数母版仍 `dataTool=param`、`#stp-param block`。线上 200 / 5,742,580 B / `v1175` 11 次 / `data-st="review"` 1 次 / `stratToolBar` 0 次；`verify_sync --gh-only` PASS。

**审计**：`_audit_plan_merge_v895.py` A01 改 `['alloc','review','bt','bt','dd','v11','sf','sf','sf']`；A01f 改「`data-st="review">策略复盘` 存在、`id="stratToolBar"` 0 次、`data-tool="review"` 0 次、两条 `data-strat-jump` 仍在」；A01j 去掉 `bindStratTools` 与工具条选择器断言。当前 45/45 PASS。

**发布**：master `1876831ae45d`，`caifu/index.html` 5,742,580 B / SHA256 `EE57B58A6475FF4326A2CA70A2AD889BB129BDF25198D76694A4ED914D2CD3DB` / 纯 LF。UI 用 `SKIP_GATE=1` 发布；`fund_monthly` 的 10 只 QDII 2026-11 仍停 11-26，gate 未通过，与前端无关。

**别碰**：不要把复盘放回 `#stratToolBar` 或另加一个第 10 页签；不要恢复 `bindStratTools`；不要用 `review` 再走 `isTool`；不要在 `#revBody` 重写后漏掉 `_wrapRev`；不要把移动端列宽写在 1150px 规则之前；不要动 9 页签顺序与四档 40/35/10/15。

## §10.50f 策略执行 P0：统一策略头 + 统一回测入口 + 统一验证面板（v1176，2026-12-01）

**用户口径**：策略执行模块的 9 个页签本身就是策略目录；**不要再新增「策略目录」，也不要让「配置回测」承担目录职责**。每个策略页要有自己的身份与参数摘要；四个 SF 策略（波动率目标 / 趋势跟踪 / 动量轮动 / 等权基准）要用同一套验证面板，避免一个策略一套说法。

**入口纠偏**：`#stratTabs` 仍 9 个（杠铃资产配置 / 策略复盘 / 配置回测 / 自选回测 / 深跌买入 / 赔率狙击 / 波动率目标 / 趋势跟踪 / 动量轮动），顺序未改；没有新增「策略目录」组件，也没有恢复旧「策略工厂」下拉。`#stratHead` 紧跟在 `#stratTabs` 后（约 L2017），只显示当前策略身份/区间/最近运行/参数/KPI，不承担导航。

**统一回测入口**：`SF_VER='v1176'`、`SF_CONTRACT` 约 L25754；`sfRunBacktest(D,cfg)` 约 L25762 是唯一分派入口：`vol/trend → sfBacktest`，`mom/port → sfPortBacktest`；成功结果补 `engine:'sf-unified-v1'` 与 `contract` 元数据。`sfRun`、`sfSens` 的扫描、`sfRender` 的恢复路径都改走该入口。**边界：底层仍是两套数值内核，只统一了入口与合同元数据，不能对外宣称「数值内核已合并」**。`SF_CONTRACT` 用户可见文案避免裸 `t-1/t`：`前一交易日收盘信号 · 当日收盘成交 · 单边 0.05% · 现金 2.25%/年 · 基准 … · 引擎 统一回测引擎（sf-unified-v1）`。

**统一策略头**：`renderStratHead()` 约 L34645，按 `__stratActiveTab()` 生成 6 个 chip（`sh-name` / `sh-tag` / 三个 `sh-meta` / `sh-kpi`）：
- `alloc`：杠铃资产配置 / 配置 / 当前持仓·四桶 / 随持仓数据 / 四档 40/35/10/15 / 见配置表。
- `review`：策略复盘 / 复盘工具 / 月报·信号历史 / 按所选月份 / 月份选择。
- `bt`：配置回测或自选回测 / 回测 / `start→end` / 未运行 / 本金（未填则写「未填」）+ 标的池；字段取 `btCfg()`，不读 `window.__BT_POOL_MODE` 的瞬时值。
- `dd`：深跌买入 / 反转·分批 / 区间 / 研究页 / 起始 70%、间距 5pp、每档金额。
- `v11`：V11 赔率狙击 / 反转·赔率 / 区间（`2021-01-01 → 数据末`）/ 未运行 / 本金、门限、每注。
- `sf`：按模式显示波动率目标/趋势跟踪/动量轮动/等权基准，区间、最近运行、参数、年化/MDD/Calmar。
- `param`：参数母版 / 回测工具 / 参数层·三组模板 / 参数只读 / 全量·覆盖。
调用点接在 `switchStratTab` 末尾、`renderStrategyView`、`bindStratTabs` 初始化、`sfRender`、`sfRun`、`sfSens`、`sfClear`。**`renderStratHead` 保持 IIFE 内部函数、不挂 `window`**（避免 `check_globals` 新增顶层键）；它所在脚本块必须与 SF 函数同一作用域，否则会 `ReferenceError`。

**统一验证面板**：`sfDateOf / sfYmOf / sfRets / sfCorr / sfSegStat / sfRetMap / sfCrossCorrHtml / sfValidHtml`（`sfValidHtml` 约 L25919）只消费已有的 `eq/bench/tms`，**不重跑引擎**。面板包含：全样本策略/基准、末段 30% 留出（明确标注「非滚动重估」）、早/中/近三段、与基准日收益相关性 ρ 与样本数 n、相对基准累计/年化超额、回撤改善、参数敏感性（已扫组数 + 最佳 Calmar，★ 只代表本组最高）、多重检验静态提示、本机已保存策略的两两日收益相关性（≥2 个才显示）。`sfResultHtml` 约 L26152 拼合同条 + 验证面板；`sfSens` 扫描后重绘 `sfResult`，让面板立即看到 `SF_SENS`；`sfRun` 新跑时清空 `SF_SENS`。

**顺带修复**：①`sfNow()` 改本地时间（此前 UTC 把 11:23 显示成 03:23）；`sfSaved()` 对 v1176 前旧存档做 UTC→本地迁移，`sfExport.exportedAt` 同；②`sfSave` 的 `ver` 改 `SF_VER`、`savedAt` 用 `sfNow()`；③`pp(st.cagr - bm.cagr)` 任一侧为 null 时会显示伪 `+0.00pp`，改为显式 null 判断；④结果表 `table-layout:fixed`、首列 34%、末列 `padding-right:18px`，修 1440/538 末列「年化波动」贴边/裁切；⑤策略头移除 `sh-note`（「9 个页签即策略目录…」），538 从 69px 三行降到 51px 两行。

**CSS**：`#view-strategy .strat-head`、`#stp-sf .sf-contract`、`#stp-sf .sf-val*` 约 L34930；538 媒体查询含 `#stp-sf .sf-cmp table`。验证面板 `sf-val-scroll` 内部可横向滑动，外层卡片不溢出。

**验收（本地真渲染，非仅读代码）**：`check_js` 22 块 ALL OK；`check_html_comments` 401 处 0 隐患；`check_globals` 283 键 / 基线 283 PASS（新增 0 / 消失 0）；`_audit_plan_merge_v895` 45/45 PASS（A01 文案已改为「v1175 · v1176 保持」，断言未变）。1440：SF 波动率目标 `errs=[]`、策略头 1158×33、结果表 1128×86、验证 1128×377（年化 3.07% / MDD −40.89% / Calmar 0.08）；趋势跟踪 + 敏感性 8 组、最佳 Calmar 0.33；动量轮动 4.38% / −32.02% / 0.14、等权基准 9.51% / −21.96% / 0.43，两者统一验证面板均 `errs=[]`；复盘/参数母版/深跌买入/赔率狙击/配置回测策略头均正常。538：`docW=529 / innerW=538` 无横向溢出；SF 策略头 509×51 两行、6 列结果表全可见；复盘/参数母版策略头 509×31 单行；`maxRowH` 正常。线上 200 / 5,758,891 B / 徽标 v1176 / `id="stratHead"` 1 次 / `sfRunBacktest` 4 次。

**发布**：master `c8e80751de09`，`caifu/index.html` 5,758,891 B / SHA256 `74BFD466819A22049390ADCEA6905B5AF8145588AEB1F22DDF0A00A300768EEE` / 纯 LF。gate PASS；`_audit_holdings_linkage` 2 条 WARN（ledger-import 缺 16 只现金流、FUND_LX_RAW 缺 020097/023422），不阻断。

**别碰**：不要把「策略目录」塞进配置回测；不要恢复旧「策略工厂」下拉；不要声称 `sfBacktest` / `sfPortBacktest` 已合并；不要让统一验证面板重跑引擎；不要把深跌买入/V11 的样本外/情景模块删掉换成 `sfValidHtml`（本轮只覆盖 SF 四策略）；不要把 `renderStratHead` 挂 `window`；不要把 538 的两行策略头再加回 `sh-note`。

## §10.50g 策略执行 P1-A：SF 四策略纸面组合（v1178，2026-12-01）

**用户口径**：每个 SF 策略（波动率目标 / 趋势跟踪 / 动量轮动 / 等权基准）要有一个可保存的模拟账户，能看到起点、期末资产、相对基准、回撤与数据末日目标持仓；**不新增页签、不接实盘、不下单**。

**引擎补字段（v1178 时点）**：`sfBacktest` 返回新增 `lastExpo`（期末实际仓位）与 `lastTarget`（期末规则目标）；`sfPortBacktest` 返回新增 `lastCashW`（期末现金权重），原 `lastW` 继续给各标的权重。**v1179 已把 `sfPortBacktest` 的权重口径改为逐只份额/现金、按实际市值算收益、月度真实换手并返回 `lastTargetW/lastTargetCashW/fees/turnover`（见 §10.50h）；本段只保留 v1178 当时字段。** `sfBacktest` 的信号、成交时点、费率、现金收益与基准未改；`sfBacktest` 仅在 v1179 把起始日由 `warm` 改为 `warm+1`，避免首日使用未算完的指标。

**UI 与存储**：`sfShellHtml` 在 `#sfResult`、`#sfSens` 后新增 `<div id="sfPaper"></div>`；不新增页签，9 页签顺序不变。存储键 `SF_PAPER_LS='fw2_sf_paper_v1'`，按 mode 拆成 `fw2_sf_paper_v1_vol/trend/mom/port`，每份只写本机 localStorage；**不写持仓、不写交易台账、不跨设备同步**。

**函数**：`sfPaperLoad / sfPaperSave / sfPaperDefaultFrom / sfPaperBody / sfPaperHtml / sfPaperRender / sfPaperPreset / sfPaperBuild / sfPaperClear / sfPaperExport`（约 L26261 起）。`SF_PAPER_DEFAULT_YEARS=5`，默认起点＝数据 `meta.asOf` 前 5 年（实测输入 `2021-11-25`，数据末 `2026-11-25`，1,212 个交易日；首个实际交易日由引擎过滤）。`sfPaperDefaultFrom(years)` 支持传 1–10 年，未传时用 5 年；`sfPaperPreset(3/5)` 把日期写回 `<input type="date">` 后直接 `sfPaperBuild`。用户仍可手改日期后点「按此起点重建」，`sfPaperBuild` 以当前表单参数重跑一次 `sfRunBacktest`，把 `R + cfg + ver + builtAt` 存进本机；`sfPaperExport` 只导出本机纸面 JSON。

**面板**：纸面起点 / 「近 3 年」「近 5 年」快捷重建 / 纸面资产 / 起点本金 / 区间收益、年化、最大回撤（均并列基准）/ 累计超额、年化超额、回撤改善（v1178 起统一 `%`，用局部 `dif()`，不是 `pp`）/ 数据末日目标持仓表 / 非实盘口径 / 「重建 / 更新到日线包末」「导出纸面 JSON」「清除纸面」。单标的页显示「规则目标 / 期末实际 / 现金」；组合页 v1179 起显示「期末实际 / 最后调仓目标」两列、现金与合计（旧 v1178 结果没有 `lastTargetW`，只显示目标列并置 `actual=0`）。面板明写「不代表真实成交」「不是今日建议」。**旧纸面兼容**：v1179 起用 `sfPaperWindowYears(p)` 按 `windowYears` 或起止日天数识别 1/3/5 年，不再用 `cfg.from == sfPaperDefaultFrom(1)`（数据 `asOf` 更新后会失配）；若识别为 1 年，控件行显示黄底提示「本机旧纸面仍按 1 年窗口保存；点「近 3 年」或「近 5 年」重建」，不自动覆盖旧结果。

**交互**：`sfBind` 新增 `data-sf-paper-preset`（取 `parseInt` 年份→`sfPaperPreset`）、`data-sf-paper-build`、`data-sf-paper-export`、`data-sf-paper-clear` 四个点击分支；`sfRun` 结束与 `sfRender` 恢复旧结果后都调用 `sfPaperRender(mode)`；页签切换后纸面按 mode 恢复；`sfClear` 只清本次回测结果，**不清纸面**。v1179 起 `sfPaperClear` 先 `window.confirm`，无纸面时直接提示；`sfPaperBuild` 保存失败会明确提示「刷新后会丢失」，不再说「只存本机」。

**CSS**：`#stp-sf .sf-paper` 系列约 L35082，4 列 KPI、≤538 两列、持仓表横向滚动、按钮组；`.sf-paper-preset` 用 `white-space:nowrap`，避免 538 下「近 3 年」被压成两行；`.sf-paper-old` 为旧 1 年窗口的黄底提示。538 实测 `docW=529 / innerW=538` 无横向溢出。

**验收（本地真渲染）**：`check_js` 22 块 ALL OK；`check_html_comments` 402 处 0 隐患；`check_globals` 283 键 / 基线 283 PASS（新增 0 / 消失 0，22 条读取变化仅提示）；`_audit_plan_merge_v895` 47/47 PASS（A01k 扩预设按钮，新增 A01l 单位守卫）。1440 波动率目标纸面 1128×358：起点输入 `2021-11-25`、实际 `2021-11-25 → 2026-11-25`、1,212 日、调仓 482 次、平均仓位 87.6%，纸面 ¥39,114 / 区间 −21.77%（基准 −12.96%）/ 年化 −4.79%（基准 −2.74%）/ MDD −37.25%（基准 −37.18%）/ 累计超额 −8.81% / 年化超额 −2.05% / 回撤改善 −0.07%；当前 100% 沪深300ETF（510300）。3 年预设 `2023-11-25`（实际 2023-11-27 起）→ 726 日 / 调仓 261 次 / 平均 88.0% / 累计超额 −12.86% / 年化 −3.94% / 回撤改善 +2.60%。5 年趋势跟踪累计超额 +25.23% / 年化 +5.08% / 回撤改善 +19.02% / 调仓 6 次 / 平均仓位 50.7%；5 年动量轮动 −56.74% / −13.29% / −23.40 / 调仓 49 次 / 平均 100%。538 波动率目标纸面 479×490、KPI 2×2、`docW=529 / innerW=538` 无横溢；预设按钮 49×45 单行（`white-space:nowrap` 后不再断字）；旧 1 年窗口提示 457×19 单行。全部探针 `errs=[]`。**补充实测（v1178 收尾）**：等权基准 `port` 经「等权基准（对照）」入口进入，5 年纸面 1440 `1128×696`、538 `479×828`，13 只 ETF 各 7.7%＋现金 0.0%，`docW=529 / innerW=538` 无横溢；「导出纸面 JSON」点击已捕获 `sf-paper-port-20261125.json` 与 `blob:` 地址，并出现「已导出纸面组合 JSON」提示，JSON 序列化未抛错；仍未检查落地文件内容与浏览器下载路径。

**发布**：master `ad8c46afabcd`，`caifu/index.html` 5,772,878 B / SHA256 `F56089C75FE4286AD054DBA98F394C5C501960D06AE2E72613EC23BA1B15A7C8` / 纯 LF；线上 `?view=strategy&t=v1178live1&final=1` 200，下载 SHA256 与本地一致；`verify_sync.py --gh-only` PASS（GitHub 六文件字节一致，资料库轨 SKIP）。**闸门**：发布时 `gate.py --check` 曾因 `verify_nky` 实时源不可达 / `macro.nky.val` 滞后用 `SKIP_GATE=1`；2026-12-01 16:54 全量复核 13 组全 PASS（fund_monthly / fund_daily / watchlist / fund_basic / macro / nky / hold_consistency / manifest / macro_extra / amt_consistency / gold / logic_state / index_term）；nky 本轮实时源不可达（新浪/东财 RemoteDisconnected），按校验器降级到本地基线 PASS，未获当日双源确认；代码/数据未变，不补发。

**别碰**：不要把纸面接真实下单 / 持仓 / 交易台账；不要把期末目标持仓说成「今日建议」；不要把历史推演说成「未来样本外」；不要新增第 10 页签或策略目录；不要改 `sfBacktest` / `sfPortBacktest` 的成交规则、费率与基准；不要把 `SF_PAPER_LS` 做成跨 mode 共用一个键。

## §10.50h 策略执行 v1179：组合回测权重漂移与纸面期末实际/目标（2026-12-01）

**问题（P0 口径）**：旧 `sfPortBacktest` 每日直接用目标权重 `w * 标的收益` 加权，两次月度调仓之间假设权重不变；等权 `port` 5 年因此只记「调仓 1 次」，与「每月首个交易日再平衡」矛盾。策略等价于每日按目标权重零成本再平衡，而基准是起点等权买入持有、权重随市值漂移，两者比较口径不一致；旧 `lastW` 被当作期末实际，实际只是最后调仓目标。

**新内核**：逐只记 `units[c]` 与 `cash`；每日 `equity = cash + Σ units[c] × last[c]`；每月首个交易日（及起点）按 `actualW[c] = units[c] × price / equity` 与 `targetW[c]` 的差额先卖后买，成交价用当日收盘/最近可得价，费用 `amt × SF_FEE` 从现金或卖出款扣除；换手 `Σ|targetW − actualW| + |targetCashW − actualCashW|`，>0.5% 才计一次 `trades`；现金仍按 2.25%/年计息。返回新增 `lastTargetW`、`lastTargetCashW`、`fees`、`turnover`、`rebalN`、`holdN`；`lastW` 改为**期末实际**权重，`lastCashW` 改为**期末实际**现金权重。基准仍是起点可用标的等权买入持有、不再平衡。信号仍用 t−1、t 日收盘成交，未改。

**展示与兼容**：新增 `sfPortHoldRows(R)`，新结果给「期末实际 / 最后调仓目标」两组，旧 v1178 结果没有 `lastTargetW` 时把 `lastW` 当目标、`actual=0`，只显示目标列；`sfResultHtml` 与 `sfPaperBody` 均接入，组合表增加现金、合计行，合计按未舍入权重求和。`sfPaperParamText` 显示 `tvol/vwin`、`fast/slow`、`topn/look`、`poolmode`；`sfPaperWindowYears` 按 `windowYears` 或起止天数识别 1/3/5 年，旧 1 年不再依赖 `sfPaperDefaultFrom(1)`；`sfPaperBuild` 写入 `windowYears`，保存失败明确提示会丢；`sfRun` 完成后提示「纸面未随本次回测更新」；`sfSens` 改为每批 2 组、`setTimeout` 续跑；两个导出共用 `sfDownloadJson`；`sfCfgProblem` 统一 `sfRun`/`sfPaperBuild` 校验。

**v1179 读数（本地真渲染，数据末 2026-11-25）**：

- 等权 `port` 5 年：`2021-11-25 → 2026-11-25`，1,212 日，调仓 **61 次**、平均仓位 100.0%；期末 ¥57,123；区间 **+14.25%**（基准 +13.41%）；年化 2.70%（基准 2.55%）；MDD −23.62%（基准 −23.45%）；累计/年化超额 **+0.84% / +0.15%**，回撤改善 −0.18%；13 只 ETF 期末实际 7.29%–8.28%、最后调仓目标 7.69%、现金 0.00%、合计 100.00%。
- 等权 `port` 3 年：`2023-11-27 → 2026-11-25`，726 日，调仓 37 次；期末 ¥67,204；区间 +34.41%（基准 27.65%）；年化 10.38%（8.49%）；MDD −22.19%（−24.43%）；累计/年化超额 +6.76% / +1.88%，回撤改善 +2.24%。
- 波动率目标 5 年：期末 ¥39,114 / −21.77%（基准 −12.96%）/ 年化 −4.79%（−2.74%）/ MDD −37.25%（−37.18%）/ 超额 −8.81% / −2.05% / 回撤改善 −0.07%；当前 100% 沪深300ETF（510300）。默认 5 年起点远晚于预热，v1179 的 `warm+1` 不改变该组读数。
- 趋势跟踪 5 年：区间 +12.27%（基准 −12.96%）/ 年化 +2.34%（−2.74%）/ MDD −18.16%（−37.18%）/ 累计/年化超额 +25.23% / +5.08% / 回撤改善 +19.02%；调仓 6 次、平均仓位 50.7%。
- 动量轮动 5 年：区间 −43.63%（基准 +13.41%）/ 年化 −10.83%（2.55%）/ MDD −47.44%（−23.45%）/ 累计/年化超额 −57.04% / −13.38% / 回撤改善 −23.99%；调仓 60 次、平均 100%。

**验收**：`check_js` 22 块 ALL OK；`check_html_comments` 403 处 0 隐患；`check_globals` 283 键 / 基线 283 PASS；`_audit_plan_merge_v895` 48/48 PASS（新增 A01m：`sfPortHoldRows`、`lastTargetW`、`units[c] * last[c]`、`期末实际/最后调仓目标/合计`、`sfPaperParamText`、`sfPaperWindowYears`、`a >= warm + 1`）。1440 等权 port 纸面卡 `1128×764`；538 等权 port 纸面 `479×913`、`docW=529 / innerW=538` 无横溢；旧 1 年注入测试 `oldShown=true`；波动率目标 538 纸面 `479×510`；动量 1440 纸面 `1128×504`；全部探针 `errs=[]`。

**别碰**：不要把 `lastW` 再当目标权重；不要让组合表把「期末实际」和「最后调仓目标」合并成一列；不要把 `port` 说成「每日再平衡」；不要给纸面接真实下单/持仓/交易台账；不要新增页签或策略目录。

## §10.51 P2 组合风险闸门（v1144–v1151 当前态）

**位置**：`#hdP2Gate` 在 `#hdRecon` 后、`#hdTermGate` 前；`renderHoldP2Gate()` 由 `renderHoldings()` 在 `renderHoldRecon()` 后调用。四格＝单只 / 压力 / 实际回撤 / 回撤账本；≤980px 两列、≤520px 单列。`.hold-p2 .hr-grid` 必须自带 `display:grid`（只写 `.hold-recon .hr-grid` 不命中）。

**单只与压力**：`P2_GATE_CFG = {singleCap:20, stressPct:44.6, stressCap:20, ddFreeze:15, ddReview:20}`；`holdP2GateData()` 取最大非现金持仓（排除 `assetType='cash'`），集中度分母为确认份额×净值的决策权重。`p2BuyBlockOf(d,code)` 只在 `code === d.top.code` 且 `conc>20` 或 `stressPp>20` 时冻结该只买入，返回 `{conc,stressPp,flags}`；**只冻最大单只，不扩全组合**。函数必须挂 `window.SIGNALS_CFG.p2GateData / p2BuyBlockOf`，跨 IIFE 裸调用会被 try/catch 吞成静默 false。

**实际回撤 A+**：`P2_DD_CFG={minDays:20,key:'fw2_p2_dd_v1',flowKey:'fw2_p2_dd_flows_v1'}`；`_p2AsOfDate()` 取 `state._pfAt`（不是系统日期）；`_p2DdState` 按数据日去重、首日建基准；`_p2DdRecalc` 按日期升序算 `HWM=max(HWM_prev+净出入金, 总资产)`、`dd=总资产/HWM−1`；基准日不应用当日出入金。前 20 个数据日只读；满 20 后 −15% 全组合新增买入冻结、−20% 减仓评估。账本只存本机 localStorage，只记银行卡↔账户，基金内部申赎/转换不算外部现金流。补记只允许 `baseDate < date <= 今天`，同日覆盖；导入 `fw2_p2_portfolio_risk_v1`，基准日不后移、基准日前快照忽略、出入金按 id 去重。

**信号页表现**：`_p2Gate()` 整页缓存一次，`_p2blk` 命中时执行列 disabled「开始」+ `.sig-exe-wait`「买入冻结」+ `.sig-cap-freeze` 徽标；`_waitTxt` 用「；」拼 P2-9 与 P2-11，双命中显示「2 条闸门」；`actPlan` 统一「【不动】买入冻结 · 不买入（原因）；卖出/拦截不碰」。**只提示/冻结买入，不自动卖、不写交易状态、不改 `signalEvalAll` 判定/阈值/三态。**

## §10.52 v1157 网格已用接流水 + 发现层六源 + 策略工厂 v2（2026-11-27）

**网格已用金额**：`edit_work/gen_grid_usage.py` 复用 `refresh_holdings_ttskill.ttskill_trade`，窗口 `2024-01-01` 起、`busType=1`、`statu=2`、`pageSize=500`；`totalCount>=500` 视为可能截断，保留旧值并 `ok=false`。只保留持仓内非现金基金，写入 `holdings-data.json` 顶层 `gridUsage={asOf,windowStart,source,ok,error,queryCount,skippedNoAmount,funds:{code:{buyCount,buyAmt,lastBuyDate}}}`，再调 `_sync_holdings_inline.py` 带入 `window.HOLDINGS_SEED`。不存 tradeId、卡号、token，不写下单或交易状态。2026-11-27 实跑 23 只 / 169 笔；012920 17 笔 ¥8,700，最近 2026-03-06。

**前端网格**：`gdUsage(code)` 优先读 `window.HOLDINGS_SEED.gridUsage`；`gdCardsHtml()` 的 `used/left`、可买档数、脚注全部按流水现算；脚注格式「已用 ¥x / 上限 ¥y · 剩余/已超 · 累计 N 笔、至日期」。

**T13 未纳入行（v1167，v1168 已改为全持仓 + 同指数去重）**：v1167 时未纳入逐只网格配置的持仓仍 push 一行 `T13 网格跟踪（网格买入）`，`cur:'已关闭 · 不生成网格买入'`、`curSub:'未纳入逐只网格配置'`。v1168 起 `_gOn` 恒 true、全部非现金持仓纳入，同指数只留市值最大的一只，旧未纳入文案不再显示；逐只配置仍只从 `localStorage.fw2_grid_plan_v1` 与默认预设/自动预算读取。

**T2b/T17 定稿**：分母统一单只决策权重；超配先 T17 削峰再 T2b；T2b −10% 卖半、−15% 清剩余、破 MA200 也清剩余（不再「再卖半留 1/4」）；`SIGNAL_REGISTRY` 同步。

**发现层六源**：`gen_discovery.py` 新增持仓（`hold`，过滤货币/活期宝/现金，当前 24 只，含黄金 000307）与策略工厂候选（`sf`，`v11-bt-data.series` 15 只）。持仓 note 写明「已持有不重复买入；网格/止盈在交易信号页处理，份额市值仍计入所在桶」；工厂 note 写明「只做研究，不生成买卖指令」。`counts` 增 `hold/sf`，`meta.asOf` 取六源最大；2026-11-27 输出 160 条 / 去重 137 / 跨源 23。前端 chips 与脚注同步六源。

**自动链**：`refresh_all.py` 的 `SERIAL_AFTER` 在 `holdings` 后加 `('grid-usage', ['gen_grid_usage.py'])`，在 `hold-xmod` 后加 `('discovery', ['gen_discovery.py'])`。

**策略工厂 v2**：新增 `mom` 动量轮动（全池 Top N，`topn/look`）与 `port` 等权组合（全池月度再平衡）；`sfPortBacktest(D,cfg)` 用全池日线并集日历、t−1 信号、t 收盘成交、现金 2.25%/年、单边费 0.05%，基准为起点可用标的等权买入持有、不再平衡；`sfRun` 分派 `sfBacktest / sfPortBacktest`；`sfResultHtml` 组合级 KPI 8 项 + 曲线 + 对比表 + 期末权重 + 结论；`sfSens()` 扫 vol 3×3 / trend 3×3（fast<slow 过滤后 8 组）/ mom 3×3，按 Calmar 排序；`sfSave/sfSaved/sfApplyCfg/sfClear` 用 `localStorage.fw2_sf_last_v1` 存 `{savedAt,cfg,R}`，重载只恢复不重跑；`sfExport()` 下载 `sf-result-<strategy>-<to>.json`（只含 cfg/result/stats/benchmark）。

**实测**：动量 Top3/60 期末 ¥37,709 / −24.58% / MDD −56.66% / 107 次；等权组合 ¥98,512 / +97.02% / MDD −26.52% / 9 次；基准 +185.69% / 10.12% / −21.54%。敏感性 mom 最高 Top5/20 +127.34% / Calmar 0.26；trend 最高 fast20/slow300 +94.28% / Calmar 0.33。导出文件 191,818 B，`strategy=port`、`eq=2646`、`total=0.970246`。

**别碰**：`v11-bt-data` 的 `day` 换算与 `t−1/t` 成交时点；组合基准不是再平衡组合；localStorage 只存上次结果，不当跨设备同步；不接实盘/下单；发现层不接预算。

## §10.53 v1158 网格逐只起算日 + 策略工厂去前视（2026-11-27）

**网格起算日**：`GD_PLAN_START='2026-11-27'`（计划上线日）；`gdCfgOf(code).since` 优先读 `localStorage.fw2_grid_plan_v1.funds[code].since`，缺省用计划上线日。`gdUsage(code, since)` 只统计 `window.HOLDINGS_SEED.gridUsage.funds[code].buys` 中日期 ≥ since 的成功买入；没有 `buys` 的旧数据回退 `buyAmt/buyCount` 全窗并标 `approx=true`。卡片脚注「已用 / 上限 / 剩余 / 累计 N 笔 / 自 YYYY-MM-DD」全部按起算日现算；`data-gd-rebase` 按钮把该只 since 改成 `gdToday()`，只写配置、不动持仓/流水；`gdSave` 规则：从关闭重新打开且从未记过 since 才用今天，已有 since 不重置。012920 在默认起算日下应显示「¥0 / ¥10,000 / 0 笔 / 自 2026-11-27」，把 since 设到 2025-01-01 才显示 17 笔 ¥8,700（2026-03-06 止）。

**策略工厂去前视**：`sfPortBacktest` 的动量打分固定 `ii-1` 为前一交易日收盘、`ii-1-look` 为回看起点，当日收盘调仓；`ym=year*12+month` 防跨年同月误判。v1158 引入 `poolmode`；v1159 起默认 `fixed`：`fixed` 用 `startAvail`（起点已有价格的标的）；`pit` 仍可手动切，用 `allCodes`、标的上市后满足 `look+1` 根才可入选。基准始终是 `startAvail` 等权买入持有、不再平衡。结果头显示「池 N 只 · 固定起点池/当时可用池」。`sfSens` 原样继承 `poolmode`。

**v1158 实测（本地与线上同口径）**：动量 Top3/60 期末 ¥40,072 / −19.86% / 年化 −2.01% / MDD −55.77% / Calmar −0.04 / 均仓 99.2% / 106 次；基准 +185.69% / 10.12% / −21.54%。固定起点池（7 只）Top3/60 +59.52% / 4.38% / MDD −32.02% / Calmar 0.14 / 101 次。敏感性 9 组最高为 Top5/回看120日 +160.70% / 9.20% / MDD −29.87% / Calmar 0.31；Top3/60 仍为 −19.86%。旧 v1157 的 −24.58% / 107 次含同日收盘前视，不得再用。

**两处真 bug（v1156 遗留）**：①`switchStratTab` 的懒渲染白名单漏了 `gd`，点「网格计划」只切 `display` 不调 `gdRender`，面板高度 0；已补 `name === 'gd'`。②`?view=strategy` 首屏在策略脚本尚未执行时调用 `renderStrategyView()`，控制台报 `ReferenceError`；已在分派处 guard `typeof window.renderStrategyView === 'function'`，否则挂 `load` 一次性补渲染。

**别碰**：起算日只影响「已用」统计，不改历史成本、份额、T13 判定；`buys` 是逐笔日期/金额，不要再退回只有聚合字段；`pit/fixed` 只改候选池，不改基准；改 `sf-note` 文案前先确认所在函数作用域（该段在 `sfShellHtml`，不是 `sfResultHtml`，不能引用 `cfg`）。

## §10.54 v1159 策略工厂默认固定起点池（2026-11-27）

**默认**：`sfCfg` 的 `poolmode` 缺省由 `pit` 改 `fixed`；`sfShellHtml` 的 `data-sf="poolmode"` 选项 fixed 在前并 `selected`，文案「固定起点池（起点已有，默认）」，pit 仍可选。结果头 `sfResultHtml` 的 `poolTxt` 输出「池 N只 · 固定起点池/当时可用池」。

**旧缓存迁移**：`sfSave` 的 payload 增 `ver:'v1159'`；`sfRender` 恢复时，若旧缓存 `saved.ver !== 'v1159'` 且 `poolmode` 为 pit/缺省，则把 cfg 的 poolmode 改 fixed，并按同一组参数 `sfRun()` 重算一次，避免「表单默认 fixed、结果仍是当时可用池」；已带 ver 的手选 pit 结果正常恢复，不再被迁移。迁移只针对旧缓存，不删本机结果。

**口径未动**：`sfPortBacktest` 的 t−1 信号、当日收盘成交、费率 0.05%、现金 2.25%、基准 startAvail 等权买入持有、`sfSens` 继承 poolmode 全部保持 v1158 口径。fixed 池 7 只 Top3/60：¥79,758 / +59.52% / 年化 4.38% / MDD −32.02% / Calmar 0.14 / 101 次；pit 池 15 只仍 −19.86% / MDD −55.77%。fixed 仍取自当前候选池，存在幸存者偏差，页脚已写明。

**验收**：本地与线上 538 真渲染，表单默认「固定起点池（起点已有，默认）」、结果「池 7只 · 固定起点池」；手选 pit 后重载仍保留，证明迁移只针对旧缓存。

**别碰**：不要删 `ver` 条件（否则手选 pit 每次重载会被改回 fixed）；不要把 fixed 的 +59.52% 当无偏全样本；不要改 `sfPortBacktest` 的成交时点。

## §10.55 v1160 网格预算 A 保守方案 + 卡片过滤修复（2026-11-27）

**默认预设**：`GD_PRESET_MARK='fw2_grid_budget_6000_v1'`、`GD_PRESET` 七只——`012920:1,500`、`001015 / 160422 / 000307:1,000`、`022438 / 012761 / 023917:500`；step 3、amt 500、src 0（预算内）。其余持仓默认 `on:false`，卡上显示「默认关闭」。合计上限 6,000，一次全触发 7×500＝3,500；`gdCashSum()` 从 `HOLDINGS_SEED.holdings` 的 `assetType='cash'` 汇总现金，当前 7,720.80。

**迁移**：`gdHydrate()` 先 `gdMigratePreset(gdRead())`；标记不存在时把七只写入 `fw2_grid_plan_v1.funds`（已有 `since` 保留，否则 `GD_PLAN_START=2026-11-27`），其余已有配置 `on:false` 且 `cap` 清 0，然后写标记。只改配置，不动持仓/流水/交易状态；「全部恢复默认」清空 `funds` 后，`gdCfgOf` 仍按预设返回，页面保持 7 只 / 6,000。

**读取**：`gdCfgOf(code)` 先读 `localStorage.funds[code]`，缺省按 `GD_PRESET`；未知标的 `on:false`、`cap:0`；返回 `preset/custom` 供脚注显示「= 默认配置 / = 默认关闭」。`window.SIGNALS_CFG.gridCfgOf = gdCfgOf` 不新增顶层键；T13 段 `_gCfgR` 优先读它，避免「网格页关闭、信号页仍按全局 10,000 生成」。

**卡片过滤（本轮修复）**：旧 `gdCardsHtml`/`gdRender` 用 `/货币|活期宝|现金/` 与 `status==='off'`，导致两个真持仓被吞——023917 名称「华夏国证自由现金流」被「现金」命中；012761/023917 台账 `status=off` 但账户镜像仍有份额，被整卡隐藏，页面只剩 5/22、5,000。新增 `gdIsCashRow(r)`：现金只认 `r.assetType`/`r._h.assetType==='cash'` 或 `cat==='现金'`，名称只认「活期宝 / 货币基金 / 现金宝」；`gdIsGridRow(r)`：`status==='off'` 仅当份额与市值都为 0 才排除。两个函数在 `gdCardsHtml` 与 `gdRender` 共用；页面 24 卡、7 启用。

**KPI/文案**：第 3 格「一次全触发」＝启用只 `Σ min(amt,cap)`；第 4 格「计划外标的」按角色统计；页头写「默认只开 7 只、合计上限 ¥6,000；其余默认关闭。当前启用 N 只，一次全触发 ¥X；现金 ¥Y。上限不是预算，执行前按现金复核。」「全部恢复默认」确认文案改为「默认预设（7 只 / 合计上限 ¥6,000，其余关闭）」。

**实测**：本地/线上 538 均「7 / 24」「¥6,000」「¥3,500」「计划外 14」，7 个勾选码与预设一致；012920 取消勾选→6 / ¥4,500，再勾→7 / ¥6,000；「全部恢复默认」后仍 7 / ¥6,000；T13 线上 7 只带「预算内（逐只计划）」，4 只「已关闭」，012761/023917 有行。`check_js` 22 块 ALL OK、`check_html_comments` 379 处 0 隐患、`check_globals` PASS（282 键 / 434 赋值点）、`verify_sync --gh-only` PASS（5,626,939 B）。

## §10.56 v1161 波动率只读监控 + 首屏预警（2026-11-27）

**位置与入口**：`#volCard`（约 L1974）保留 v699 的 20 日滚动组合 vs 沪深300，新增 `#volKpi`（60/120/250 日 KPI + 参考带）、`#volRisk`（120 日风险贡献 Top5）、`#volFoot`；`#hdSummary` 之后新增 `#volTopAlert`，仅当任一窗口 ≥`VOL_WARN=10` 显示，点击平滑滚到 `#volCard`。徽标 `v1161`，tags `fw2_v1161_vol_monitor` / `fw2_v1161_vol_top`。

**参数**：`WIN=20`、`WINS=[60,120,250]`、`VOL_WARN=10`、`VOL_HIGH=15`、`RC_WIN=120`；`annVolOf(rmap,win)` 取最后 N 个日收益样本 std × √252；`band(v)` 返回「正常/预警/高位」，`bandColor(v)` 只用于着色。10%/15% 是监控参考带，不是交易阈值。

**总资产口径（本版关键修正）**：`portWeights` 每行增 `isCash=h.assetType==='cash'`；`portReturns` 先收集所有净值日，现金行在每个净值日加 `w*0` 与 `w`，非现金仍按自身日历加收益/权重，最后按 `a.w` 归一。这样 37.6% 现金不再被漏掉，60/120/250 是「总资产」年化波动，不是「非现金部分」波动。`pr` 用于 KPI 与 20 日曲线；另有 `prNC=portReturns(非现金)` 只供风险贡献。

**风险贡献**：`riskContribs(wrows, serMap, prNC)` 用 120 日协方差近似，`贡献_i = w_i·cov(r_i,r_p)/(var_p·Σw)`，`wrows` 只传非现金、`Σw` 为非现金权重和，贡献合计 100%；按绝对值降序取 Top5。当前 012920 63.6%（权重 26.1%、单只波动 45.1%），160422 14.1%、001015 10.7%、022438 2.3%、022676 2.1%。

**覆盖率**：`CACHE.meta.cov = inc/ncTotal`，`inc` 为有 ≥2 点净值序列的非现金市值，`ncTotal` 为非现金总市值；`cashW` 为现金/总资产。**不要再用 `inc/W.total`**：现金有序列时会把覆盖率抬到 100%，没序列时又只剩 62.4%，且会把「非现金覆盖」误标成总覆盖。页脚固定写「非现金净值覆盖 X%；现金 Y% 按 0 波动计入」。

**实测（本地/线上 538）**：20 日组合 13.03% vs 沪深300 14.36%；60/120/250＝12.00% / 17.98% / 15.31%；非现金净值覆盖 100%；现金 37.6%；净值截至 2026-11-25、沪深300 截至 2026-11-25、权重快照 2026-11-26 22:05。首屏预警与页底三格一致；538 无横向溢出，参考带换行完整。

**闸门**：`check_js` 22 块 ALL OK、`check_html_comments` 382 处 0 隐患、`check_globals` PASS（282 键 / 434 赋值点、新增 0/消失 0）、`check_hold_consistency` PASS=9 WARN=2 FAIL=0、`verify_manifest` PASS（43 数据集 / 1 项 W2）、`_audit_plan_merge_v895` 42/42 PASS；`push_gh_v39.py`（`SKIP_GATE=1`）只 `[200] caifu/index.html`（5,635,501 B）。

**别碰**：`assetType==='cash'` 的 0 波动总资产口径；`riskContribs` 的非现金分母；10%/15% 只展示语义；不要接 P2-9/P2-11、网格或任何交易冻结；不要把非现金波动 0.624 倍后的数当总资产波动，也不要把总资产波动再乘 0.624。

## §10.57 v1162 012920 减仓 what-if（2026-11-27）

**位置**：`#volCard` 内 `#volRisk` 与 `#volFoot` 之间新增 `#volWhatIf`（约 L1982）；标题「012920 易方达全球成长精选混合(QDII)人民币A · 减仓 what-if（按总资产权重含现金；只算不改仓）」。徽标 `v1162`，tag `fw2_v1162_vol_whatif`（内部修正 `v1162b`）。

**函数**：`volWhatIf(W, ser)` 在 `riskContribs` 之后，复用 `portReturns` / `annVolOf`；目标 `[0.20,0.15,0]`，`delta=curW-t`，`sell=delta*W.total`，克隆 `W.rows` 后把 012920 权重设为 `t`、把卖出权重加到第一条现金行；不写死金额。`CACHE.wi` 在 `loadData` 的 `done` 内赋值；`draw()` 在 `#volRisk` 后渲染三行，每行 `display:flex;flex-wrap:wrap`，每个窗口一个 `white-space:nowrap` span，防 538 视口单字断行。

**口径**：卖出款全部转现金、不买入、不改其他仓位；目标是**总资产权重（含现金）**，不是决策权重。当前权重 26.1%：降到 20% 卖约 ¥1,252、15% 约 ¥2,279、清仓约 ¥5,361；对应 60/120/250 日年化 10.52/15.33/13.10、9.34/13.19/11.32、6.15/7.20/6.51；当前 KPI 仍 12.00/17.98/15.31。

**v1162b 修正**：`portReturns` 的 `allDs` 跳过 `isCash` 行，估值日只取非现金净值日；现金在这些日期按 0 波动计入。若把货币基金自身日历（000912 含周末 4,114 个日期）并入 `allDs`，清仓 what-if 会从 6.15/7.20/6.51 变成 5.69/5.09/5.80，线上与本地读数分叉；20%/15% 两档因 012920 仍有收益，差异被掩盖。

**实测（线上 538）**：`#volWhatIf` 483×129、`scrollWidth=483`；`body 529/529`、`vw=538`，无横向溢出；标题两行完整、无单字断行；页脚「假设卖出款全部转现金、不买入、不改其他仓位；只用于风险测算，不构成卖出建议」可见。

**闸门**：`check_js` 22 块 ALL OK、`check_html_comments` 383 处 0 隐患、`check_globals` PASS（282 键 / 434 赋值点、新增 0/消失 0）、`check_hold_consistency` PASS=9 WARN=2 FAIL=0、`verify_manifest` PASS（43 数据集 / 1 项 W2）、`_audit_plan_merge_v895` 42/42 PASS；`push_gh_v39.py`（`SKIP_GATE=1`）只 `[200] caifu/index.html`（5,639,329 B），master `5cbe34f51827`。

**别碰**：不要改回并入现金日历的 `allDs`；不要把 what-if 说成卖出建议或自动减仓；10%/15% 仍只展示；不要接 P2-9/P2-11、网格、回测或任何交易冻结；`riskContribs` 仍是非现金方差近似，不是严格风险分解。

## §10.58 v1163 波动率上限 20% + 收益目标 10%（2026-11-27）

**背景**：用户把风险口径说清——「年化收益率目标 10%，波动率 20% 以内」。v1161 的 10%/15% 原本只是展示参考带，不是收益目标；本版把卡内阈值改成 **20% 监控上限**，并把 10% 明确归到投资总纲收益目标，不再混作波动率线。徽标 `v1163`，tag `fw2_v1163_vol_cap20`。

**参数**：`WINS=[60,120,250]`、`VOL_CAP=20`、`RC_WIN=120`（约 L38757）；`VOL_WARN=10` / `VOL_HIGH=15` 删除。`band(v)` / `bandColor(v)` / `chip(v)` 改二元：`v>=VOL_CAP` → 「超上限」红色，否则「正常」绿色。

**首屏**：`#volTopAlert` 仅当 `Math.max(vol60,vol120,vol250)>=VOL_CAP` 时 `display:flex`，文案「组合波动率超 20% 上限」；当前最高 17.98%，因此隐藏。

**KPI / 页脚**：`#volKpi` 底部动态行由 `window.tgThesis()` 的 `tgtAnn`（默认 10）拼出「年化收益目标 10%（投资总纲，非本卡指标）」；前半句按最高窗口实时算「20% 上限内，最高 120日 17.98%（距上限 2.02pct）」。`#volFoot` 固定写「波动率上限 20%（用户 2026-11-27 设定，只读监控，不冻结买入）；年化收益目标 10%（投资总纲，非本卡指标）……20% 是监控上限，未接买入冻结/交易闸门」。

**未改**：`volWhatIf` 三档目标 `[0.20,0.15,0]` 与卖出额现算逻辑不变；`portReturns` 估值日仍只取非现金净值日、现金按 0 波动；`riskContribs` 仍以非现金方差为分母；what-if 三档只是颜色改按 20% 判断，数值仍 10.52/15.33/13.10、9.34/13.19/11.32、6.15/7.20/6.51。

**实测（线上 538）**：徽标 v1163；60/120/250＝12.00/17.98/15.31，三格全绿「正常」；20 日 13.03 vs 沪深300 14.36；Top5 012920 63.6% / 160422 14.1% / 001015 10.7%；首屏超限条 `display:none`；KPI 两行完整、页脚完整；`body 529/529`、无横向溢出。

**闸门**：`check_js` 22 块 ALL OK、`check_html_comments` 385 处 0 隐患、`check_globals` PASS（282 键 / 435 赋值点）、`check_hold_consistency` PASS=9 WARN=2 FAIL=0、`verify_manifest` PASS（43 数据集 / 1 项 W2）、`_audit_plan_merge_v895` 42/42 PASS；`push_gh_v39.py`（`SKIP_GATE=1`）只 `[200] caifu/index.html`（5,640,791 B），master `deb8fd924458`，raw 与本地 SHA256 逐字节一致 `6A21EF32DBC545D57F325EFEC684027B2E3E9E8A3FB81DA8185417AE39BEDF96`。

**别碰**：20% 只是监控上限，不要当买入冻结；10% 是投资总纲收益目标，不要写成波动率线；`tgThesis` 的 `ddBudget=20` 是回撤预算，不要和波动率上限合并；`VOL_CAP` 仍是前端常量，未进 `fw2_tg_thesis`。

## §10.59 v1164 20% 进总纲 + 波动率卡展示实际年化（2026-11-27）

**背景**：用户对 v1163 的三个待决项逐项选择「1、暂时只监控 2、放入总纲 3、展示组合实际年化收益」。本版不接买入冻结，只把 20% 变成投资总纲可编辑配置，并把卡首行从「只显示 10% 目标」改成「账户实际年化 + 目标对比」。

**上限配置化**：`VOL_CAP` 硬编码改为 `VOL_CAP_DEF=20`（约 L38777），实际值在 `draw()` 内直接读 `localStorage.fw2_tg_thesis.volCap`（默认 20），不依赖 `window.tgThesis`——总纲模块在持仓视图未渲染时不会挂全局；坏 JSON/缺字段回退 20。`#volTopAlert`、三格 `band/chip`、`#volKpi` 的 capTxt 与 `#volFoot` 全部改用这个 `volCap`，不再读常量。

**总纲四键**：`TG_THESIS_DEF` 由 `{tgtAnn:10, ddBudget:20, rf:1.59}` 改为 `{tgtAnn:10, ddBudget:20, volCap:20, rf:1.59}`；`tgThesis()` 白名单加 `volCap`；`tgMigrateOnce()` 对已有 `fw2_tg_thesis` 缺 `volCap` 幂等回填 20，旧 `fw2_bt_plan` 迁移也写入 `volCap:20`；`tgPlanEdit` 允许 `volCap`，范围 **1–80**，改动后 `setTimeout(window.__vol699Render,0)` 触发波动率卡重绘。总纲阈值表 `TGT.n` 4→5、`sub` 3→4，`_tgtRows` 在回撤预算与无风险利率之间新增「波动率上限 / volCap / 20 / 1–80」；表头「26 项可改 + 1 项已下线 · 28 行」、第 1 组「4 项」、数据管理「27 项 / 4 目标 / 四键」、总纲卡「波动率上限 ≤N%」chip、按钮「这四个数」、规则表脚注同步。

**实际年化口径**：新增 `actualRetOf(W, asOf)`（约 L38893），用账户权威 `holdProfit` / `cost`，`cum = ΣholdProfit / Σcost`，按首笔买入到最新净值的日历天 `365.25/days` 折算；`portWeights` 增 `cost/profit/firstBuyDate` 汇总；`CACHE.meta.act` 存实际，`CACHE.meta.ann` 保留 `annRetOf(pr)` 的当前权重回溯收益。当前 `holdProfit=1,398.45`、`cost=18,032.94`、首笔 2025-11-05、末 2026-11-25（385 天），累计 +7.75498%、年化 **+7.34%**，低于 10% 目标 **2.66pct**。卡首行显示「组合实际年化收益 +7.34%（账户持有收益/成本 …） · 目标 10% · 低于目标 2.66pct」；页脚写「含已实现盈亏与现金 0 收益；是成本口径简单年化，不是资金加权 IRR——外部现金流台账 0 笔，暂不可算」，并保留「当前配置回溯 +6.44%（2016-05-27→2026-11-25，历史权重按当时可用净值归一，不是账户实际持仓）」作参考。

**实测（本地 538 真渲染）**：`#volKpi` 首行 +7.34%、三格 12.00/17.98/15.31 全绿「正常」、第二行「20% 上限内，最高 120日 17.98%（距上限 2.02pct） · 年化收益目标 10%（投资总纲，非本卡指标） · 只监控，不冻结买入」；页脚实际/回溯两套口径完整，无重叠/溢出。真实 UI 总纲编辑：`#tgIn_volCap` 输入 22 + Tab → 输入框 22、`#tgGoalTxt` 变「10% 年化 / ≤20% 回撤 / ≤22% 波动」、`localStorage.fw2_tg_thesis` 变 `{"tgtAnn":10,"ddBudget":20,"volCap":22,"rf":1.59}`；切持仓页 `#volKpi` 显示「22% 上限内，最高 120日 17.98%（距上限 4.02pct）」、页脚「波动率上限 22%」；再改回 20 全部恢复。

**闸门与发布**：`check_js` 22 块 ALL OK、`check_html_comments` 387 处 0 隐患、`check_globals` PASS（282 键 / 基线 282，新增 0 / 消失 0 / 变化 17）、`check_hold_consistency` PASS=9 WARN=2 FAIL=0、`verify_manifest` PASS（43 数据集 / 1 项 W2）、`_audit_plan_merge_v895` 42/42；`push_gh_v39.py`（`SKIP_GATE=1`）`[200] caifu/index.html`（5,648,673 B），其余发布文件 `[SKIP] unchanged`，master `384c4e8cd640`；脚本随后 GitHub API 回读 `IncompleteRead` 崩，但 raw SHA256 `BECB316E…E15584` 与本地逐字节一致。**GitHub Pages 已恢复**：status 200，线上 v1164 持仓页 DOM 已见首行 +7.34%、三格 12.00/17.98/15.31、20% 上限说明；总纲页线上因 BU 视口 0×0 未触发懒渲染，总纲 UI 以本地真实 UI 验收为准；raw 已验收。

**别碰**：20% 仍只监控，不接 P2-9/P2-11/网格/回测/交易闸门；+7.34% 是成本口径简单年化，不是 IRR、不是已实现收益；`+6.44%` 是当前权重回溯、非账户实际持仓；`volCap` 与 `ddBudget=20` 不是同一个 20%；`portReturns` 只取非现金净值日、现金 0 波动、`riskContribs` 非现金分母均未改。

## §10.60 v1165 实际年化改为资金加权 XIRR（2026-11-28）

**背景**：用户不接受 v1164 的「持有收益 ÷ 成本」成本口径简单年化 +7.34%，明确要求「需要加权」，即账户资金加权年化（XIRR）。本版不改三格与 20% 上限，只换实际年化口径。

**外部现金流口径**：只认银行与账户之间的资金流——外部充值＝「活期宝充值 / 智能充值多基金」；外部取现＝「活期宝快速取现 / 活期宝普通取现」。账户内「卖出回活期宝 / 卖出投顾充值活期宝 / 份额调增 / 活期宝转基金」一律不计，**基金买卖不是外部现金流**（把 191 条基金买卖当流水会得 −89.71% 或 500% 上限，已证伪）。

**期初反推**：用 `TRADE_QUERY tradeType=hqb` 拉活期宝全历史外部流水，用 `ACCOUNT_PROFIT period_profit dateType=1` 拉 2018-01→2026-11 共 107 个月月度收益、`total_profit period=ITD` 得累计收益 11,505.69。以 `A0 = 期末总资产 20,541.42 + 累计取现 343,111.69 − 累计充值 151,960.00 − 累计收益 11,505.69` 得 2018-01 期初 200,187.42；月度收益合计只有 5,970.16，与 ITD 差 5,535.53（视为 2018 年前累计收益），加回期初得 **205,722.95**，使 2026-11 期末精确回到 20,541.42。再逐月 `A_end = A_begin + 月度收益 − 净外部流`（取现为正、充值为负），得 2025-10-31 期初 **75,267.90**、2026-11 末 **20,541.42**。

**XIRR 结果**：2025-10-31→2026-11-25 共 **22 笔**外部流水（累计充值 101,960.00、累计取现 156,888.85、净流出 54,928.85），XIRR **+0.5201%**；账户利润 20,541.42 − 75,267.90 + 54,928.85 = **202.37**，与月度收益合计逐分对齐。其他窗口：2025-11 末起 +3.1436%、2026-03 末起 +9.7244%、2018-01→2026-11 全期约 +1.78%（仅背景）。

**前端**：`window.ACCOUNT_XIRR` 内嵌快照（约 L2532，紧邻 `HOLDINGS_SEED`），含 `from/to/opening/terminal/pct/flows/deposit/withdraw/net/nFlows` 与口径 note；`actualRetOf(W,asOf)`（约 L38893）优先返回 `{mode:'xirr',pct,...}`，无快照才回退 v1164 成本口径 `{mode:'cost'}`；`CACHE.meta.act` 约 L39026。`#volKpi` 首行「组合实际年化收益（资金加权 XIRR） +0.52%（期初 ¥75,268 → 期末 ¥20,541，22 笔外部流水净流出 ¥54,929（2025-10-31→2026-11-25）） · 目标 10% · 低于目标 9.48pct」；`#volFoot` 写累计充值/取现/净流出与「账户内卖出回活期宝、活期宝转基金不计」。

**生成器**：`edit_work/gen_account_xirr.py`（只读）→ `edit_work/data/account-xirr.json`；手工轨，未挂 `refresh_all`。源码 `window.ACCOUNT_XIRR` 是内嵌快照，页面不 fetch 该 JSON。

**实测与发布**：本地 538 真渲染 `#volKpi` 483×125、首行 +0.52%、页脚完整、三格 12.00/17.98/15.31、无重叠/溢出；`check_js` 22 块 ALL OK、`check_html_comments` 388 处 0 隐患、`check_globals` PASS（283 键 / 基线 283，`ACCOUNT_XIRR` 已登记进 `_globals_baseline.json`）、`_audit_alloc_cols` 60/60、`verify_manifest` PASS（44 数据集 / 1 项 W2）。`push_gh_v39.py`（`SKIP_GATE=1`）`[200] caifu/index.html`（5,652,851 B），master `b7f179ed3504`，remote raw SHA256 `E55A1B6B...577A4` 与本地逐字节一致；Pages status 200，HTML 含 v1165/+0.52%/ACCOUNT_XIRR。BU 仍 `window binding timed out`，线上 DOM 真渲染未单独采到。

**别碰**：基金买卖不得当外部现金流；XIRR 是账户级、含全部外部资金，不是 23 只当前持仓收益；+0.52% ≠ +7.34% 成本口径 ≠ +6.44% 回溯；期初是反推值，页面只展示 2025-10-31 期初；内嵌紧凑 JSON 的 `:-100` 会误触 `_audit_alloc_cols` A07 全局扫描，负十万/负一千保留冒号后空格。

## 10.61 v1166 网格计划同指数去重（2026-11-28，UI 已随 v1167 退役）

**需求**：策略执行 → 网格计划里，同一跟踪指数的多只基金只显示一只，保留持仓金额最大的。

**实现**：`gdIndexKey(r)`（约 L26256）先读 `_h.peBench`，映射 `SH000300/000300→CSI300`、`SH000015/000015→SSE_DIV`、`399673→CYB50`、`NDX→NDX`、`SP500→SP500`、`000852→CSI1000`；非空未映射的 `peBench` 返回 `BENCH:<bench>`；`peBench` 为空时按基金名识别纳指100 / 标普500 / 沪深300 / 创业板50 / 中证A500 / 上证红利 / 日经225 / 国证自由现金流 / 黄金；识别不了返回 `CODE:<code>`，即不参与跨基金合并。`gdDedupeRows(rows)`（约 L26279）按 key 分组，每组按 `mv` 降序保留第一条，其余进 `hidden`，并返回 `{rows,hidden,groups}`。`gdRender`（约 L26457）先 `rows.filter(gdIsGridRow)`，再 `gdDedupeRows`，KPI 与卡片都用去重后 rows；`gdCardsHtml(rows)`（约 L26406）接收同一批 rows，无参时自行 holdRows + 去重。

**文案**：`gd-sub` 增加「同一跟踪指数只显示持仓金额最大的一只：已隐藏 N 只同指数基金（只影响显示，逐只配置与 T13 网格跟踪（网格买入）判定仍保留）」。KPI 的「已启用 7 / 11」分母是可见卡片数，不是原持仓数。

**实测**：24 只网格行 → 11 张卡、隐藏 13 只。纳指100 只留 019441 ¥97.63；016452 的 `holdings-data.json marketValue=252.71` 与 `26.56 份 × 2.0127 = 53.46` 不符，`holdRows` 实际 mv 53.46，按页面统一口径排在其后并隐藏。中证A500 只留 022438 ¥444.91；标普500 只留 096001 ¥9.90（017641 ¥9.32）。

**边界**：只影响显示；不删 `fw2_grid_plan_v1` 配置、不合并预算、不改持仓/流水/信号阈值。被隐藏的同指数基金若已有启用配置，T13 网格跟踪（网格买入）仍按逐只配置判定。标普500等权重与标普500当前同归 `SP500`，是否拆开待用户拍板。

**验证与发布**：本地 538（`D:\Temp\probeui_nln5xqbe\v1166_gd_538.png`）与 1440（`D:\Temp\probeui_lqz0uwul\v1166_gd_1440.png`）真渲染，无重叠/溢出；`check_js` 22 块 ALL OK、`check_html_comments` 389 处 0 隐患、`check_globals` PASS（283 键/基线 283）、`check_hold_consistency` PASS=9 WARN=2 FAIL=0、`_audit_alloc_cols` 60/60、`_audit_plan_merge_v895` 42/42、`verify_manifest` PASS（44 数据集/1 项 W2）。`push_gh_v39.py` `[200] caifu/index.html`（5,655,655 B），master `66899cb54dd8`，remote raw SHA256 `67680D21...CB59B` 与本地一致；Pages 200。



**v1167 状态**：`data-st="gd"` 与 `#stp-gd` 已删除，上述去重展示在 UI 不再可见；`gdDedupeRows / gdCardsHtml / gdRender` 暂留为死代码，但 `gdIndexKey` 在 v1168 被 T13 去重通过 `SIGNALS_CFG.t13IndexKey` 复用，**不能当死代码删**。T13 提示与逐只配置读取链保留。
## 10.63 v1168 全部非现金持仓纳入 T13 + 同指数只留市值最大（2026-11-28）

**需求**：用户 2026-11-28「全部持仓都纳入 T13 提示。但是如果是同一个指数，信号还是只显示一个标的即金额最大的」。不再有「未纳入逐只网格配置」的持仓；同指数组内只出市值最大的一只。

**改动**：
- `gdCfgOf(code, mv)` 的 `on` 改为恒 `true`，旧 v1160 迁移留下的 `on=false` 不再作为 T13 排除条件；`gdMigratePreset` 仍会写 `on=false/cap=0`，但 T13 读取层忽略。
- 未配置/无预设持仓新增自动预算：`cap = mv × 10%`，按 100 元取整、最低 ¥100、最高 ¥1,500；`amt = min(¥500, cap)`。`GD_PRESET` 七只仍优先用原预设 cap/amt（012920 1500、001015/160422/000307 1000、022438/012761/023917 500）。
- `signalEvalAll` 在 `holdCodes` 之后新增 `_t13Hide` 与 `_t13MvByCode`：用 `window.holdRows()` 的 `mv` 按 `C.t13IndexKey` 分组，`mv` 降序，每组只保留第一只，其余代码写 `_t13Hide`；T13 段 `_t13Show = (!_t13Hide || !_t13Hide[code6])`，被隐藏的同指数持仓**不生成 T13 行**。
- 跨 script 块取值：`gdInstance` 段导出 `window.SIGNALS_CFG.t13IndexKey = gdIndexKey`，`signalEvalAll` 只用 `C.t13IndexKey`，不新增 window 顶层键。第一次实现用 `typeof gdIndexKey === 'function'` 判断失败，导致 24 行全出；**不要改回裸函数判断**。
- `_gOn = true`；旧 `else` 关闭分支不可达但保留。T13 正常行文案不变：「网格买入 ¥xxx/档 · 上限 ¥xxx · 预算内（逐只计划）」。

**实测（本地 538 / 1440 真渲染）**：24 只非现金持仓 → T13 **11 行**，隐藏 13 只：中证A500 `022438` 保留、`022676` 隐藏；纳指100 `019441` 保留，`016452/539001/012752/019173/019737/019172/019736/016453/008971/000834/023422` 隐藏；标普500 `096001` 保留、`017641` 隐藏。11 行为 `012920/001015/160422/022438/000307/023917/012761/000746/020712/019441/096001`；`body.innerText` 无「未纳入逐只网格配置」、无「已关闭 · 不生成网格买入」。预算：012920 ¥500/档 × 上限 ¥1,500；001015/160422/000307 ¥500 × ¥1,000；022438/023917/012761 ¥500 × ¥500；000746/020712/019441/096001 自动档 ¥100 × ¥100。`ver=v1168 docH=4797 docW=529 innerW=538 errs=[]`。

**发布**：`push_gh_v39.py`（`SKIP_GATE=1`）尾部仍 `IncompleteRead` 退出 1；回读 remote raw `5,658,702 B / SHA256 DAFD47800F6A1A4B5D35083B96F7B127ACD0B0ACAAFF8C41AD48825DBB00946A` 与本地逐字节一致，HTML 含 `fw2_v1168_t13_all_holdings` 与 `_t13Hide`。

**边界**：自动预算 `mv×10%` 是助手新引入的保守口径，用户尚未确认；`on` 恒 true 后无法在 UI 排除某只（独立配置页已退役）；`step/amt/cap/since` 仍只能读 localStorage 与默认/自动预算，没有 UI 调参入口。

**闸门**：`_audit_plan_merge_v895.py` 新增 A01h（`fw2_v1168_t13_all_holdings` / `_t13Hide` / `_t13MvByCode` / `window.SIGNALS_CFG.t13IndexKey = gdIndexKey` / `C.t13IndexKey` / `gdCfgOf(code, mv)` / `_autoCap` / `var _gOn = true`），汇总 **43/43 PASS**。

**别碰**：不要用 `holdings-data.json` 的 `marketValue` 代替 `holdRows().mv`；不要把同指数 loser 显示成「未纳入」行；不要删 `gdIndexKey`；不要新增 window 顶层键；不要改 T13 阈值/上次买入口径。
## 10.62 v1167 网格计划独立页签退役（2026-11-28）

**改动**：删除 `#stratTabs` 的 `data-st="gd">网格计划` 按钮与其前置 `fw2_v1156_grid_indep` 展示注释，替换为 `fw2_v1167_grid_tab_retire` 说明注释；删除 `<div class="st-pane" id="stp-gd" ...></div>`；窄屏 `#stratTabs` 由 `repeat(9,minmax(0,1fr))` 改 `repeat(8,minmax(0,1fr))`。`__stratActiveTab` 白名单、`__stratPaneRender` 的 `gd` 分支、`switchStratTab` 重画名单三处同步删除；`renderStrategyView()` 仍保留 `gdHydrate()`。

**保留**：`gdHydrate / gdCfgOf / gdRead / gdWrite / GD_PRESET` 与 `window.SIGNALS_CFG.gridCfgOf` 全部保留，T13 仍按逐只 `on/step/amt/cap/since` 判定；预算与上限口径未动。未纳入行文案见 §10.52。

**闸门**：`edit_work/_audit_plan_merge_v895.py` 的 A01 期望 8 tab：`['alloc','bt','bt','param','dd','v11','sf','review']`；A01g 断言「无 `data-st="gd"` / 无 `id="stp-gd"` / 无 `"name === 'gd') {"`」且 `function gdHydrate` / `gridCfgOf` / `fw2_grid_plan_v1` 仍存在。**不要**把 A01g 写成裸 `"name === 'gd'" not in s`：页面顶部历史 changelog 注释仍含该串，会假 FAIL。

**验证**：本地 538 策略页 `ver=v1167 docH=4282 docW=529 innerW=538`、8 页签单行、`errs=[]`；1440 同序 8 页签、无「网格计划」；538 交易信号页「持仓信号」仍有 T13 行（160422 / 022438）。`check_js` 22 块 ALL OK、`check_html_comments` 390 处 0 隐患、`check_globals` 283 键 / 基线 283、`_audit_plan_merge_v895` 42/42、`check_hold_consistency` PASS=9 WARN=2 FAIL=0、`_audit_alloc_cols` 60/60、`verify_manifest` PASS（44 数据集 / 1 项 W2）。

**发布**：`push_gh_v39.py`（`SKIP_GATE=1`）`[200] caifu/index.html`（5,655,983 B），尾部 `IncompleteRead` 退出 1；回读 remote raw SHA256 `E0F7DA4BED3AF895C1E1743F6A65E21CB9281BF658773A185A02044DC8C8403A` 与本地逐字节一致，master `74cad67ddcb7`，Pages 200、HTML 含 v1167 且无 `data-st="gd"`。

**边界**：没有独立配置页后，用户没有 UI 改 `step/amt/cap/since`；当前仅默认 7 只启用，其余 17 只显示「未纳入逐只网格配置」。死代码暂留。

**别碰**：不要恢复独立页签；不要动 T13 预算/上限/上次买入口径；不要用裸 `name === 'gd'` 全文断言；不要用 `holdings-data.json` 的 `marketValue` 替代 `holdRows.mv`。

## 10.64 v1180 参数母版 A/B/C 三档对照（2026-12-02）

**位置与结构**：`edit_work/index.html` 徽标 `v1180`，tag `fw2_v1180_bt_scope_matrix`，新块约 L31357，位于 `btParamTabsHtml()` 之前。`renderBtParamPane()` 输出顺序固定为 `页签 + info bar + btScopeOverviewHtml() + btScopeMatrixHtml() + #btCfgHost + #btParamSaveMsg`；编辑仍走原页签与 `btCfgHost`，**不复制第二套 `btIn_*` 同 id 控件**。

**常显概述表**：`btScopeOverviewHtml()` 输出 `#btScopeOverview`，4 列「维度 / ⑧-A / ⑧-B / ⑧-C」、15 行：页面角色 / 适用标的池 / 默认关系 / 写入位置 / 存储内容 / 读取顺序 / 覆盖项 / 覆盖标记 / 可改范围 / 锁定项 / 重置动作 / 跑数行为 / 结果影响 / 典型用途 / 风险边界。表头三枚是 `<button data-bt-scope="...">`，点击调 `window.btParamTab(scope)` 切到对应编辑档；**按钮不写 localStorage、不改参数**。`min-width:860px`，表内横滑，窄屏页面不横溢。

**全量矩阵**：`btScopeMatrixHtml()` 输出默认折叠的 `<details>`，summary 为「展开全部参数对照（49 项 · 只读）」。49 个 `BT_CMP_DEFS` 行按 7 组排列（运行区间与资金 / 资金与建仓 / 市况联动 / 纪律开关 / 实验口径 / 成本 / 标的池与口径），表尾另有 1 个「⑧-C 专属逐只参数」组和 1 行「逐只 5 项」，tbody 合计 58 行。第一列 176px、`min-width:820px`。展开态由 `#stp-param[data-cmp-open]` 记住：`ontoggle` 写 `'1'`，`renderBtParamPane()` 重建时读回并设 `open`。

**值渲染口径**：`btCmpVal(key,val,scope)` 负责单位/枚举中文与特殊值；`btCmpCell(scope,key,val)` 负责覆盖徽标。A 固定 `{}`；B 读 `fw2_bt_hold` 的 diff；C 读 `fw2_bt_custom` 的 diff；覆盖判断统一走 `btScopeDiff(scope)`，与编辑区橙色边框/「覆盖」标签同源。覆盖项 `color:#B45309 / background:#FFF7ED / border:#E8C9A0`，未覆盖 `color:#71717A / background:#FAFAF9 / border:#E4E4E7`。B 的 `customWMode` / `watchW` 显示「不适用（池固定）」，B/C 的 `pool` 显示固定池说明；⑧-C 逐只 5 项不塞进 49 行，单列一行。

**已修问题**：①用户截图写 ③-A/B/C，源码页签与页面新表统一 ⑧-A/B/C，避免同页两套编号；②`bkCoolN` 不要进 `BT_CMP_UNIT`，0 由特殊逻辑显示「不冷却」、20 显示「20 个交易日」，否则出现「不冷却 个交易日」；③存储键 `fw2_bt_plan / fw2_bt_hold / fw2_bt_custom` 用纯文本，不用反引号包裹；④`renderBtParamPane()` 每次重建整页，必须保留 `data-cmp-open`。

**验收（真渲染，非仅读代码）**：`check_js` 22 块 ALL OK；`check_html_comments` 404 处 0 隐患；`check_globals` 283/283 PASS；`_audit_plan_merge_v895` 48/48 PASS。1440 `ver=v1180 docH=1600 docW=1440 innerW=1440 errs=[]`，概述表 1158×530、全表展开 1158×2429、`#btCfgHost` y=3364；模拟 B `{sl:10,tgtAnn:12,feeBps:5}` / C `{v11Pct:8,tgtAnn:12,feeBps:5}` 后覆盖项各 3 项，B 的 R6 止损 10%、C 的狙击池占预算 8%、两档目标年化 12% 均橙字。538 `ver=v1180 docH=5504 docW=529 innerW=538 errs=[]`，概述容器可视宽约 487、表内容 860 由表内横滑承接。点 ⑧-C 表头后 `scope=custom`、`open=true`、`data-cmp-open='1'`。

**边界**：只读，不能逐行「恢复继承 / 删除单项 diff」，也不能点任意行进入编辑；没有独立「覆盖明细表」，覆盖信息由概述表「覆盖项」行动态列名 + 全表徽标承担；B/C 仍只存 diff。`SF_VER` 仍 v1179（策略回测缓存标识，引擎未改，故意不升）。**发布**：GitHub master `90b8a618c6dc`，线上 `PAGE_VER=v1180`，`verify_sync.py --gh-only` PASS；纯前端、数据未变，发布用 `SKIP_GATE=1`，不等于全量 gate 通过。

**别碰**：不要把只读表改成第二套可编辑控件；不要把 B/C 的「继承 ⑧-A」显示成 A 的数值；不要让表头按钮改 localStorage；不要动 `btCfg / btScopeDiff / btSave`；不要给 `bkCoolN` 加单位表；不要新增页签或策略目录。

> **v1182 变更（2026-12-02）**：本节 `btScopeOverviewHtml()` 与常显 15 行表已删除，仅作历史存档；`btScopeMatrixHtml()` 与折叠 49 项表保留。见 §10.66。

## 10.65 v1181 参数母版可编辑参数区显式表格化（2026-12-02）

**位置**：`edit_work/index.html`，徽标 `v1181`，tag `fw2_v1181_bt_param_table_ui`。仅改 `btParamsHtml(cfg)` 的展示层（约 L30662 起）：`_btScopeLbl` 按 `window.__btCfgScope` 现算「⑧-A 回测参数 / ⑧-B 配置回测参数 / ⑧-C 自选回测参数」；`_pg` 分组行、`_pd` 参数行、`btIn_*` 控件 id、`btSave`、`btCfgScope`、`btParamTab`、三个 localStorage 键均未动。

**视觉表格化**：标题「参数表 · 当前档」，说明「3 列：参数 / 当前值 / 说明；可直接改，改完即存；要出数字去『配置回测 / 自选回测』点运行」。外层 `overflow-x:auto` 容器加 `border:1px solid #E8E6DF; border-radius:8px; background:#fff`；`<table class="bt-param-tbl">` 表头底色 `#F7FBF9`、表头下边线 `#D9D6CC`、表头竖线 `#E8E6DF`、正文竖线 `#F1F0EC`、行 hover `#FCFDFB`、分组行背景 `#F7FBF9` 且无竖线；`colgroup` 定宽 210 / 210 / auto，表头 `padding:7px 9px`、`font-weight:700`，单元格内边距 9px。

**为什么只做视觉层**：用户红框圈的是已有可编辑参数区；区里原本就是 `<table>`，但列间无竖线、外层无框，看起来像表单。重排结构会牵动 `btIn_*` 控件、保存与 A/B/C 作用域，风险大于收益。因此保留列与行顺序，只把「可编辑参数区」变成一眼可辨的表格。

**验收（真渲染，非仅读代码）**：`check_js` 22 块 ALL OK；`check_html_comments` 404 处 0 隐患；`check_globals` 283/283 PASS；`_audit_plan_merge_v895` 48/48 PASS。1440 `ver=v1181 docH=1600 docW=1440 innerW=1440 errs=[]`，表格 1130×2250、48 行，表头/首行三列 x=270/480/690；538 `ver=v1181 docH=5504 docW=529 innerW=538 errs=[]`，表格 780 在 509 容器内由表内横滑承接，页面无横溢。截图 `D:\Temp\probeui_ixq9x2_d\v1181_param_table_1440.png` / `D:\Temp\probeui_23ataokm\v1181_param_table_538.png`。

**边界**：只做视觉表格化，不改参数含义、默认值、保存口径、回测结果；不新增「序号 / 组」列，不把 A/B/C 三套同时渲染成可编辑；`SF_VER` 仍 v1179（策略回测缓存标识，引擎未改，故意不升）。

**发布**：GitHub master `688c60a8fd97`，`[200] caifu/index.html`，5,799,235 B / SHA256 `843AF7DF30E71F432D8484EC939DC5A1C43EAE67C2719DFFAAFC9CA84B8F2305` / 纯 LF / 41,422 行；线上 `PAGE_VER=v1181`，`verify_sync.py --gh-only` PASS，线上下载与本地 SHA256 逐字节一致。纯前端、数据未变，发布用 `SKIP_GATE=1`，不等于全量数据 gate 通过。

**别碰**：不要把编辑表改成只读；不要复制第二套 `btIn_*` 同名控件；不要给表加排序 / 筛选改变参数顺序；不要把「参数表 · 当前档」写成静态 A 档；不要动 `btSave` / `btScopeDiff` / 参数引擎。

> **v1182 后续（2026-12-02）**：本节 v1181 上方常显的 15 行「三档参数对照」表已按用户「这个是不是删除更好」删除；保留折叠 49 项矩阵与本节编辑表。详见 §10.66。

## 10.66 v1182 参数母版删除常显 15 行三档职责表（2026-12-02）

**位置**：`edit_work/index.html`，徽标 `v1182`，tag `fw2_v1182_bt_scope_overview_del`。删除 `btScopeOverviewHtml()` 整函数（原约 L31501–31557）及 `renderBtParamPane()` 内的调用；`#btScopeOverview` 全文 0 次。

**保留**：`BT_CMP_DEFS`（49 项 / 7 组 + 表尾 ⑧-C 逐只 5 项）、`btCmpVal` / `btCmpCell` / `btScopeMatrixHtml()`（默认折叠「展开全部参数对照（49 项 · 只读）」）、`btParamTabsHtml()`（⑧-A/⑧-B/⑧-C 页签 + 唯一写入口说明）、`#btCfgHost`、`#btParamSaveMsg`、`btSave`、`btCfgScope`、`btParamTab`、`fw2_bt_plan` / `fw2_bt_hold` / `fw2_bt_custom`。`renderBtParamPane()` 现输出：页签 + 档位说明条 + 折叠 49 项矩阵 + 编辑表 + 保存提示。

**为什么删**：15 行表同时承担「A/B/C 页面角色 / 存储 / 继承 / 覆盖 / 风险边界」说明，但上方已有档位说明、下方有可编辑参数表、折叠表已有 49 项逐项值与继承/覆盖徽标，三处重复；且 15 行表把编辑区往下推。A/B/C 关系仍由 tabs 旁说明、矩阵表头、矩阵表脚承担，未丢失写入口径。

**真渲染（非仅读代码）**：1440 `ver=v1182 docH=1600 docW=1440 innerW=1440 errs=[]`，`overview=false` / `matrix=true` / 48 行 / 表格 1130×2250；538 `ver=v1182 docH=4290 docW=529 innerW=538 errs=[]`，`overview=false` / `matrix=true` / 48 行 / 表格 780×2447，表内横滑，页面无横溢；538 页面高度由 v1181 的 5,504 降到 4,290。截图 `D:\Temp\probeui_6y11eflo\v1182_param_1440.png` / `D:\Temp\probeui_605x79d_\v1182_param_538.png`。

**闸门**：`check_js` 22 块 ALL OK；`check_html_comments` 404 处 0 隐患；`check_globals` PASS（283 键，新增 0 / 消失 0 / 变化 22）；`_audit_plan_merge_v895` 48/48 PASS。

**边界**：只删重复展示，不改参数含义、默认值、保存口径、回测结果；折叠 49 项表仍默认折叠；`SF_VER` 仍 v1179（引擎未改，故意不升）。

**发布**：GitHub master `181c6b8ffb25`，`[200] caifu/index.html`，5,794,258 B / SHA256 `D01C9503EF8B6D6B385EC1F2764405C0E4AAE061124A81FEEDFDAED8C8D4F536` / 纯 LF / 41,365 行；线上 `PAGE_VER=v1182`，`verify_sync.py --gh-only` PASS，线上下载与本地 SHA256 逐字节一致。纯前端、数据未变，发布用 `SKIP_GATE=1`，不等于全量数据 gate 通过。

**别碰**：不要恢复 `btScopeOverviewHtml()` / `#btScopeOverview`；不要连折叠 49 项表一起删；不要把页面变短说成参数变少；不要动 `btSave` / `btCfgScope` / `btParamTab` / 三个 localStorage 键；不要改参数引擎。

## 10.67 v1183 参数母版 49 项对照默认展开并移到编辑表之后（2026-12-02）

**位置**：`edit_work/index.html`，徽标 `v1183`，tag `fw2_v1183_bt_scope_matrix_visible`。

**原来为什么默认藏**：v1180 为避免 48 行可编辑参数表被 49 项只读表推到第二屏，把 `#btAllCmpBox` 设为默认折叠；展开态只认 `#stp-param[data-cmp-open]=='1'`，无状态也被当成关闭，所以首次进入总是收起。

**改法**：①`btScopeMatrixHtml()` 约 L31463：`var isOpen = !(_cmpState === '0');`，无状态或 `'1'` 默认展开，只有用户主动收起写的 `'0'` 才关闭；`ontoggle` 由写 `''` 改为写 `'0'`，`renderBtParamPane()` 整页重建后仍保持用户收起。②`renderBtParamPane()` 约 L31519–31536：拼接顺序改为 `btParamTabsHtml() + 档位说明 + #btCfgHost + #btParamSaveMsg + btScopeMatrixHtml()`，编辑表回到首屏、49 项表作为只读参考跟在后面。③`btParamTabsHtml()` 约 L31504–31513：页签行右侧新增 `<a href="#btAllCmpBox" ...>参数对照（49 项 · 只读）↓</a>`，点击 `scrollIntoView`，弥补表下移后的可发现性。④summary 文案去掉「展开」；表内「改值在上方…」与 ⑧-C 行「见上方逐只表」同步修正，表已不再位于编辑区上方。

**真渲染（非仅读代码）**：1440 `ver=v1183 docH=1600 docW=1440 innerW=1440 errs=[]`，编辑表 48 行先出，49 项表 `open=true` / tbody 58 行 / 1158×2446；538 通过真实点击「配置回测 → 参数母版」进入，`ver=v1183 docH=6202 docW=529 innerW=538 errs=[]`，`#stp-param 509×5657`、`#btAllCmpBox 509×2491`、`open=true`，表内横滑、页面无横溢。截图 `D:\Temp\probeui_1amnojda\v1183_param_1440_js.png` / `D:\Temp\probeui_hq6hsf_t\v1183_matrix_1440_final.png` / `D:\Temp\probeui_szablvn0\v1183_param_538_click.png`。

**闸门**：`check_js` 22 块 ALL OK；`check_html_comments` 404 处 0 隐患；`check_globals` PASS（283 键，新增 0 / 消失 0 / 变化 22）；`_audit_plan_merge_v895` 48/48 PASS。

**边界**：只改可见性与顺序，不改 `BT_CMP_DEFS` / 默认值 / `btSave` / `btCfgScope` / `btParamTab` / 三个 localStorage 键 / 回测引擎；`SF_VER` 仍 v1179（故意不升，避免清空策略回测缓存）。

**发布**：GitHub master `a4efd282ea58`，线上徽标 `v1183`，5,794,626 B / SHA256 `3B6039B0CBAA524B4E23B9513A6DAA85168959BA37A06F55C70E8B87E8E90327` / 纯 LF / 41,368 行；`verify_sync.py --gh-only` PASS，线上下载与本地 SHA256 逐字节一致。纯前端、数据未变，发布用 `SKIP_GATE=1`。

**别碰**：不要把默认展开改回只认 `'1'`；不要把表移回上方却不改「上方/下方」文案；不要连 49 项表删掉；不要改参数默认值与保存口径。

## 10.68 v1184 参数母版分组标题改左侧导航 + 右侧当前组 6 列明细（2026-12-02）

**位置**：`edit_work/index.html`，徽标 `v1184`，tag `fw2_v1184_bt_param_master_detail`。

**问题**：截图红框圈出 `资金与建仓`、`市况联动（勾本项时以本项为准）`、`纪律开关（括号内为默认态）` 三行。它们由 `_pg(t)` 生成，是 `colspan=6` 的整行 `<tr class="bt-param-group">`，横在表格左侧、右侧大片空白；用户要求「红框的内容放左边，右边展示它的明细」，字段至少「参数 / 当前取值 / 取值参照 / 可选值说明」。

**改法（纯 DOM 后处理，不重构大段拼接）**：①`btParamMdBuild(host)` 在 `renderBtCfgHost()` 的 `host.innerHTML = btParamsHtml(cfg) + _extra` 之后执行；找出 `table.bt-param-tbl` 的 tbody 行，按 `.bt-param-group` 分组、收集 `.bt-param-row`；原分组行 `display:none`。②新建 `.bt-md`（grid：`154px minmax(0,1fr)`）：左栏 `.bt-md-nav` 生成 6 个 `.bt-md-btn`（组名 + 行数），右侧 `.bt-md-title` 显示当前组名 + 项数 + 「当前档可直接改，改完即存」；固定口径组（`rows` 内无 `input/select`）标题自动改为「固定口径 · 只读」。③点击左栏只切 `display`，不重渲染；`BT_MD_ACTIVE` 记住当前组名，重建后恢复。④**所有参数行仍保留在 DOM**（只是 `display:none`），`btCollectDom` 仍能收全 47 个 `[id^="btIn_"]` 控件，`btSave` / 三档 diff / 三个 localStorage 键零改动。⑤`_pd` 从 3 列改 6 列：参数（中文名/代码）、当前取值（原控件）、**取值参照**、**默认值（标准口径）**、**生效方式**、可选值 · 说明。新增 2 个字段即「默认值」「生效方式」，加上用户点名的「取值参照」共 6 列。

**字段口径**：**取值参照**：`⑧-A 母版（fw2_bt_plan · 全量）` / `继承 ⑧-A（母版改则跟随）` / `覆盖 ⑧-A（⑧-B · fw2_bt_hold 或 ⑧-C · fw2_bt_custom）` / `固定口径（不写入存储）`，由 `_scDiff = btScopeDiff(_bsc)` 现算，与页面橙色「覆盖」标签同源。**默认值**读 `BT_DEFAULTS[code]`，用 `_btFmt` 把布尔显示开/关、枚举用 `BT_CMP_ENUM`、单位用 `BT_CMP_UNIT`、budget 显示 `¥` 千分位；无默认值显示 `—`。**生效方式**：`写母版 · 改完即存`（⑧-A）/ `写本档 · 不改母版`（⑧-B/⑧-C）/ `仅本次回测 · 不改策略`（实验口径组）/ `固定 · 只读`（无 code 的固定行）。

**真渲染（非仅读代码）**：1440 `ver=v1184 docH=1600 docW=1440 innerW=1440 errs=[]`，`#btDrawer 1158×388`、`.bt-md 1132×313`、左栏「参数分组 · 6 组 / 42 项」、右侧「资金与建仓 3」三行完整；截图 `D:\Temp\v1184_param_1440_final.png.png`。538 `ver=v1184 docH=4151 docW=529 innerW=538 errs=[]`，`#btDrawer 509×547`、`.bt-md 483×390`，≤700px 左栏横向滚动、右表表内横滑、页面无横溢；截图 `D:\Temp\v1184_param_538.png.png`。纪律开关组截图 `D:\Temp\v1184_discipline_1440.png.png`（16 行、右表 1158×1438 视觉正常）。

**交互回归**：点左栏「纪律开关」→ 16 个可见 `.bt-param-row`，active 标题「纪律开关（括号内为默认态）16 项」；⑧-B 注入 `fw2_bt_hold={v11Pct:8,feeBps:3}` 后，`v11Gate` 显示「继承 ⑧-A」、`feeBps` 显示「覆盖 ⑧-A / ⑧-B 配置回测 · fw2_bt_hold」，生效方式均「写本档 / 不改母版」；改 `btIn_baseRatio=31` 触发 change 后 `fw2_bt_plan.baseRatio=31`，切到「成本」组后仍为 31；⑧-C 的「标的池与口径」3 项标题为「固定口径 · 只读」。

**闸门**：`check_js` 22 块 ALL OK；`check_html_comments` 405 处 0 隐患；`check_globals` PASS（283 键，新增 0 / 消失 0 / 变化 22）；`_audit_plan_merge_v895` 48/48 PASS。

**边界**：只改展示层，不改参数默认值、`btSave` / `btScopeDiff` / `btCfgScope` / `btParamTab` / 三个 localStorage 键 / 回测引擎；`SF_VER` 仍 v1179（故意不升，避免清空策略回测缓存）。

**发布**：GitHub master `6c39262c3a27`，线上徽标 `v1184`，5,804,370 B / SHA256 `4CD59EEBA26EB3ACCDA79E18C5E45A03E5F3305245E699CEF4656BE1B2F8D02F` / 纯 LF / 41,467 行；`verify_sync.py --gh-only` PASS，线上回读 200 / 字节 / SHA256 逐字节一致。纯前端、数据未变，发布用 `SKIP_GATE=1`。

**别碰**：不要只渲染当前组而把隐藏行从 DOM 删除（`btCollectDom` 依赖全量收参）；不要给 ⑧-B/⑧-C 复制第二套同名 `btIn_*` 控件；不要动 `btSave` / `btScopeDiff` / `btCfgScope` / 三个 localStorage 键；不要把固定口径行写成可编辑；不要把 `SKIP_GATE=1` 说成全量 gate 通过。

## 10.69 v1185 参数母版 6 组全量直接展示（2026-12-02）

**位置**：`edit_work/index.html`，徽标 `v1185`，tag `fw2_v1185_bt_param_all_groups`。

**触发**：v1184 上线后用户明确「不需要点击展示，直接展示即可」——取消左侧 6 个分组按钮的主从切换，6 组、42 行参数一次性铺开，仍然「左边是组、右边是该组明细」。

**改法（单表 7 列，分组列 `rowspan`）**：①`btParamsHtml(cfg)` 的表头从 6 列改 7 列，首列新增「参数分组」；`colgroup` 改为 `154 / 190 / 200 / 130 / 100 / 120 / auto`，表 `min-width:1040px`；`_pg(t)` 的 `colspan` 从 6 改 7。标题改为「7 列：分组 / 参数 / 当前取值 / 取值参照 / 默认值 / 生效方式 / 说明；6 组直接展示，不用点组；改完即存」。②`btParamMdBuild(host)` 重写：按 `.bt-param-group` 收集 6 组，给每组第一行插入一个 `td.bt-md-glabel`，`rowSpan = 本组行数`，内容为组名 + `N 项`（固定口径组追加 `· 只读`）；每组第一行所有单元格加 2px 顶部分隔线；原分组标题行仍 `display:none`，但不删除 DOM。③不再有 `.bt-md` 容器、`.bt-md-nav` 按钮或 `BT_MD_ACTIVE`；所有 42 行始终可见，点击切换路径整体移除。④新增 CSS `.bt-md-glabel`（浅绿底、右 / 顶 / 底边框、顶对齐）、`.bt-md-gname`、`.bt-md-gcnt` / `.ro`；v1184 的 `.bt-md` / `.bt-md-nav` / `.bt-md-btn` CSS 仍留在 `<style>` 中但已无元素使用（死 CSS，未清理）。

**列口径**（与 v1184 相同，仅从“右侧 6 列”变成“整表第 2–7 列”）：参数（中文名 / 代码）、当前取值（原 `btIn_*` 控件）、**取值参照**（`⑧-A 母版（fw2_bt_plan · 全量）` / `继承 ⑧-A（母版改则跟随）` / `覆盖 ⑧-A（⑧-B · fw2_bt_hold 或 ⑧-C · fw2_bt_custom）` / `固定口径（不写入存储）`，由 `btScopeDiff` 现算）、**默认值（标准口径）**（读 `BT_DEFAULTS`，布尔开/关、枚举 `BT_CMP_ENUM`、单位 `BT_CMP_UNIT`、budget `¥` 千分位）、**生效方式**（`写母版 · 改完即存` / `写本档 · 不改母版` / `仅本次回测 · 不改策略` / `固定 · 只读`）、可选值 · 说明。

**关键约束**：分组行只隐藏、42 行全部留在 DOM，`btCollectDom` 仍收全 47 个 `[id^="btIn_"]` 控件；`btSave` / `btScopeDiff` / `btCfgScope` / `btParamTab` / `fw2_bt_plan` / `fw2_bt_hold` / `fw2_bt_custom` / 回测引擎零改动。`SF_VER` 仍 v1179。

**真渲染（非仅读代码）**：1440 `ver=v1185 docH=1600 docW=1440 innerW=1440 errs=[]`，`#btDrawer 1158×2754`、表格 1130×2678、7 个表头 / 7 个 `colgroup` / 6 个 `.bt-md-glabel` / 42 个 `.bt-param-row` 全部 visible；分组标签：资金与建仓 3 / 市况联动 2 / 纪律开关 16 / 实验口径 6 / 成本 1 / 标的池与口径 14。538 `ver=v1185 docH=7448 docW=529 innerW=538 errs=[]`，`#btDrawer 509×3844`、表格外部容器 483 内表内横滑，页面级无横向溢出。截图 `D:\Temp\v1185_param_1440.png.png` / `D:\Temp\v1185_group6.png.png` / `D:\Temp\v1185_param_538.png.png` / `D:\Temp\v1185_param_tail.png.png`。

**交互回归**：将 `btIn_baseRatio` 改为 `31` 并触发 change，`fw2_bt_plan.baseRatio=31`；全页 `[id^=btIn_]` 47 个、`#btDrawer` 内 43 个，说明隐藏行未丢、`btCollectDom` 仍全量收参。

**闸门**：`check_js` 22 块 ALL OK；`check_html_comments` 405 处 0 隐患；`check_globals` PASS（283 键，新增 0 / 消失 0 / 变化 22）；`_audit_plan_merge_v895` PASS=48 / FAIL=0。

**发布**：GitHub master `2401e12dcd11`，线上徽标 `v1185`，5,804,210 B / SHA256 `03A636D2046DCE5A4E5442E37AF24A97E212295DA2CE9F5442BBE368C622ABBD` / 纯 LF / 41,450 行；`verify_sync.py --gh-only` PASS，线上回读 200 / 字节 / SHA256 与本地逐字节一致。纯前端、数据未变，发布用 `SKIP_GATE=1`。

**已知取舍**：长组（纪律开关 16 行、标的池与口径 14 行）的左侧 `td.bt-md-glabel` 会随组高形成纵向空白带；这是「左侧分组、右侧明细」在单表里的直接结果。曾试 `position:sticky`，真渲染未吸顶，未采用。538 仍需表内横向滚动看全 7 列。

**别碰**：不要为了减少 DOM 只渲染当前组或删除隐藏行（`btCollectDom` 依赖全量收参）；不要动 `btSave` / `btScopeDiff` / `btCfgScope` / 三个 localStorage 键；不要给 ⑧-B/⑧-C 复制第二套同名 `btIn_*` 控件；不要把固定口径行写成可编辑；不要把 `SKIP_GATE=1` 说成全量 gate 通过。

## 10.70 v1186 配置回测页 ⑧-B 参数内联展开，不再跳转（2026-12-02）

**位置**：`edit_work/index.html`，徽标 `v1186`，tag `fw2_v1186_bt_inline_params`。

**触发**：用户截图红框圈住配置回测页顶部「修改参数 → 配置回测参数」，明确要求「红框不在链接，而是直接显示配置回测参数。点击直接显示。不再跳转」。

**改法（复用参数表渲染，独立前缀）**：①`btParamsHtml(cfg,opt)` 增加可选参数：`opt.prefix`（控件 id 前缀，默认 `btIn_`）、`opt.scope`（默认 `window.__btCfgScope`）、`opt.noRunBar`、`opt.noExtra`、`opt.noLcp`；默认调用路径、`#btDrawer`、47 个 `btIn_*` 完全不变。②`btSumHtml(cfg)` 内按钮改 `id="btInlineBtn"`、文案「配置回测参数（点开）」、`onclick="window.btCfgGo.inline('hold')"`；同处新增 `<div id="btInlineCfg" data-open="0" data-scope="hold"></div>` 与 `<div id="btInlineMsg"></div>`，默认收起，不改变页面初始高度。③新增 `btInlineToggle(sc)`：展开时用 `btCfg(sc)` 取全量配置，调 `btParamsHtml(cfg,{prefix:'btInl_',scope:sc,noRunBar:true,noExtra:true,noLcp:true})`；把返回串中的 `id="btDrawer"` / `#btDrawer` 替换为 `btInlineDrawer`，写入 `#btInlineCfg`，再 `btParamMdBuild(host)`，绑定内联 `change`；收起时清空、`data-open=0`。函数挂到 `window.btCfgGo.inline`，不新增 window 顶层键。④新增 `btInlineCollect(sc)`：以 `btCfg(sc)` 全量配置为底，扫描 `[id^="btInl_"]` 覆盖，保留起止日 / 本金等未放进内联表的字段。⑤新增 `btInlineSave(sc)`：调 `btSave(c, sc)` 显式传 scope，⑧-B 写 `fw2_bt_hold`、⑧-C 写 `fw2_bt_custom`，不使用全局 `__btCfgScope`，不写 `fw2_bt_plan`；成功后 `#btInlineMsg` 显示「已保存到 ⑧-B / ⑧-C：覆盖 N 项或全部继承」。

**布局与边界**：内联表复用原 7 列样式与 6 组 `rowspan`，标题「参数表 · ⑧-B 配置回测参数」；不含起止日 / 本金运行条，仍由页面运行条控制；内联控件前缀 `btInl_`、母版控件前缀 `btIn_`，不会同 id；`btCollectDom` / `btBindAuto` / `btSave` / `btScopeDiff` / 三个 localStorage 键 / 回测引擎零改动；参数母版默认路径零改动。

**真渲染（非仅读代码）**：1440 `ver=v1186 docH=1600 docW=1440 innerW=1440 errs=[]`；点击后 `#btInlineCfg data-open=1`、`btInl_*` 43 个 / `btIn_*` 0 个、6 组全部显示；真实点击 `#btInlineBtn` 可展开，按钮变「配置回测参数（收起）」；改 `btInl_baseRatio=31` 并触发 `change` 后 `fw2_bt_hold={"baseRatio":31}`、`fw2_bt_plan=null`、`btCfg('hold').baseRatio=31`。538 `ver=v1186 docW=529 innerW=538 errs=[]`，`#btInlineCfg` 宽 509，内表在容器内横滑，页面级无横溢。参数母版回归：执行 `window.btCfgGo('plan')` 后 `#btDrawer` 1 个 / `btIn_*` 47 个 / `btInl_*` 0 个。截图 `D:\Temp\v1186_before.png` / `D:\Temp\v1186_expand.png` / `D:\Temp\v1186_click.png` / `D:\Temp\v1186_538.png` / `D:\Temp\v1186_param_after.png`。

**闸门**：`check_js` 22 块 ALL OK；`check_html_comments` 405 处 0 隐患；`check_globals` PASS（283 键，新增 0 / 消失 0 / 变化 23；`btCfgGo` 读取 6→7 属提示）；`_audit_plan_merge_v895` PASS=48 / FAIL=0。

**发布**：GitHub master `66d5737d64c4`，线上徽标 `v1186`，5,808,289 B / SHA256 `0BA5358D2AA01421ED7C8166149F16587917937FB43F718C554F4E21E989B193` / 纯 LF / 41,522 行；`verify_sync.py --gh-only` PASS，线上回读 200 / 字节 / SHA256 与本地逐字节一致。纯前端、数据未变，发布用 `SKIP_GATE=1`。

**已知取舍**：①内联表监听 `change`，改数值需失焦 / 回车才保存，与原参数页一致。②538 下仍需内表横滑看全 7 列。③⑧-C 内联面板可展开，但尚未完整验收其与逐只基金宽表的布局关系。④⑧-A 归属仍未定：建议 A 只留参数母版作唯一可编辑入口，B/C 内联只写覆盖项；若 A 也要上配置回测页，只放只读折叠块，不放第二套输入框。

**别碰**：不要恢复 `window.btCfgGo('hold')` 跳转；不要给内联表用 `btIn_` 前缀；不要把内联表做成第二套可编辑 ⑧-A；不要动 `btSave` / `btScopeDiff` / `btCfgScope` / 三个 localStorage 键；不要把 `SKIP_GATE=1` 说成全量 gate 通过。

## 10.71 v1187 我的持仓份额/成本重建 + 账户/份额/净值日期拆分（2026-12-02）

**位置**：`edit_work/index.html`，徽标 `v1187`，tag `fw2_v1187_hold_rebuild`；数据 `edit_work/holdings-data.json`；根因脚本 `edit_work/refresh_holdings_ttskill.py` / `refresh_holdings_group.py`。

**症状与根因**：黄金 000307 行显示 `140.14 份 / ¥360.19`，而 12/01 账户该只市值约 ¥1,111.59；多只基金份额/成本停在 10/29 对账单。不是单一数据错，而是三层错位叠加：①账户 `marketValue` 是 12/01 快照；②`shares / cost` 仍是 10/29 对账单基准；③前端 `holdRows()` 只读 `qty`，`mv = shares × nav`，`buildRows` 又把 `qty × nav` 放在 `marketValue` 之前，所以 140.14 × 2.5702 = 360.19 长期压住账户市值。旧 `pendingBuy=751.40` 是「已确认但未重建份额」的市值差额，不是真在途现金。

**P0 重建口径**：非现金逐只 `truePending` = 该代码 `TRADE_QUERY statu=1` 申请金额合计；`shares=(marketValue−truePending)/nav`；`cost=marketValue−truePending−constantProfit`；`unitCost=cost/shares`；`pendingBuy=truePending`。现金 `shares=marketValue / cost=marketValue / nav=1`。重建只用账户权威市值、当前净值、`constantProfit` 与真实在途，不依赖逐笔 85 条成交。000307 四笔 confirmed 合计 432.49 份 / 成本 1,200.00；全组合 12/01 口径闭合 `total=21,189.90 / Σshares×nav=21,159.93 / pending=30.00`，12/02 刷新后 `total=21,278.33 / Σshares×nav=21,248.33 / pending=30.00`。

**P1/P2 前端**：`applySeed` 透传 `pendingBuy / sharesAsOf / sharesSrc`；新增 `state._pfSharesAt / _pfPendingAt / _pfTotal`；`buildRows` 返回 `pendingBuy / sharesAsOf`；持仓 KPI 拆成「持仓市值（确认份额）/ 账户市值（含在途）/ 账户快照 / 份额基准 / 净值区间」；名称行显示「份/股」与「基准 12-02」；有在途的行显示「在途 ¥10.00 · 账户 ¥376.44」；合计行显示「¥21,248.33＋在途 ¥30.00＝账户 ¥21,278.33」；`holdRows()` 的 `shares×nav` 仍是唯一真源，`marketValue` 不放回第一优先。

**根因修复**：`refresh_holdings_ttskill.py` 新增 `_pending_from_trades / _load_pending_cache / fetch_pending_buys / rebuild_shares_from_account`，每轮先查真实在途再重建；旧「`total−Σshares×nav` 差额写 pendingBuy」逻辑删除，只打印诊断。`accountSyncedAt` 在 `total` 查询后立即写，避免在途查询失败时账户时间滞后。`refresh_holdings_group.py` 改为新对账单先 `rebuild_holdings.py`、随后**必跑** `refresh_holdings_ttskill.py` 对账，失败才退回公开净值兜底。TRADE_QUERY 每日限额触发 `HTTP 429` 时，读 `data/tt_pending_YYYYMMDD.json` 当日缓存继续重建；无缓存则保留旧 `pendingBuy` 并跳过重建。

**别碰**：不要把 `pendingBuy` 改回「账户总额 − 份额市值」的差额；不要在 `refresh_holdings_group.py` 的新对账单分支只跑 rebuild、不跑 ttskill 对账；不要把 `holdRows()` 的市值来源改成优先 `marketValue`；不要把「账户市值」与「确认份额市值」合并成一个 KPI；不要把 0.02 元成本四舍五入残差写成数据错误。

## 10.72 资产配置「累计应投」去掉底仓首笔（2026-12-03，已发布）

**需求**：用户截图红框「累计应投」并要求「不算底仓，就按照第一期起定投到最新月份的累计」。原公式把首笔底仓（目标 × 底仓比例）并入累计，目标 5,000 行显示 2,376（1,500 底仓 + 3×292），会高估已完成投入，使「进度滞后」被低估。

**口径**：`累计应投 = 月投 × 已过定投期数`，不含底仓首笔。底仓仍保留在建仓口径和首笔计划中，只不再并入本列。期数沿用 `_ME`（自 `S.start` 首投起，固定 12 期，当月 20 日后计入），本次为 2026-09/10/11 三期。目标 5,000 / 月投 292 → 876；目标 2,500 / 月投 146 → 438；合计 2,920×3 = 8,760。「进度滞后 = 实际市值 − 累计应投」随列值同步变为更负，这是口径修正后的预期结果。

**落点**：`edit_work/index.html`，徽标 `v1188`，tag `fw2_v1188_alloc_prog_no_base`。`_dcaProg(code)` 约 L33670、`_rowProgT(tgtS)` 约 L33706 均改为 `月投 × _ME`；主表逐只 / 同指数家族 / `sumProg` / `_totProg` 同源，指数家族行不再另加底仓；表头口径说明约 L33791 与表尾 `alloc-plan-note` 约 L33990 均改为「不含底仓首笔」。

**验收**：1440 真渲染展开 14 列，表头「累计应投」；5,000 行 876、2,500 行 438、合计 8,760；表尾显示「累计应投 = 月投 × 已过 3 期，不含底仓首笔」，不再出现「首笔已计入」。`check_js` 22 块 ALL OK、`check_html_comments` 406 处 0 隐患、`check_globals` PASS、`_audit_alloc_cols` 60/60 PASS；1440 `errs=[]`。**发布**：master `c6f595dea291`，5,815,834 B / SHA256 `D0D241E799B918A810C7C1A07D4DBA42DFE56F2BB523711B0CA74670243C5074` / 纯 LF / 41,544 行；`verify_sync --gh-only` PASS，线上字节一致。全量 `gate.py --check` 在 `fund_monthly` 的 `verify_dual_source` 报 `DUALSOURCE=FAIL`，属数据双源对比，与本轮前端无关，发布用 `SKIP_GATE=1`。

**别碰**：不要把底仓加回本列；不要把「建仓口径」里的首笔底仓一起删掉（它仍是建仓计划的一部分）；不要改月投计算、目标金额、实际市值、调仓金额、目标偏移、信号阈值与回测引擎；不要只改逐行不改 `_totProg` 或表尾，否则列值与说明会互相矛盾。

## 10.73 资产配置建仓底仓 30%→20%（2026-12-03，已发布）

**需求**：用户「按照底仓20%，定投12期建仓调整看看」。只改建仓底仓比例与由此重算的首笔/月投，不改 v1188 已定的「累计应投不含底仓」口径，也不改目标金额、实际市值、调仓金额、目标偏移、信号阈值、回测底仓 30%。

**改法**：①`SIG_THR_DEF.baseRatio` 约 L4256 由 30 改 20，注释「v1189：建仓底仓由 30% 改 20%，定投仍 12 期」。②`_planCfg()` 兜底 `var d = { mode: 'drip', base: 20 };` 约 L24344，避免 `sigThr()` 失败时回落旧 30%。③新增 `sigThrMigrateBase20()` 约 L4341–4357，在 `sigThrApply()` 前执行一次：读 `SIG_THR_KEY='fw2_sig_thr'`；若 `baseRatio` 恰为 30 则改 20 并写标记 `fw2_v1189_base20_mig='1'`；标记存在则直接 return，用户之后自设 30% 不会被再次覆盖。④徽标 v1188→v1189，插 tag `fw2_v1189_alloc_base20`。⑤`_dcaFirst` 保留：base 模式=目标×底仓比例，用于建仓首笔；`_dcaProg` / `_rowProgT` 仍是 `月投 × _ME`，不因底仓变 20 而加回底仓（v1190 已按用户要求恢复含底仓，见 §10.74）。

**数值**：目标 50,000 / 11 只 / 12 期；首笔底仓合计 10,000；月投合计 3,331。逐只：5,000 行 333、2,500 行 167。已过 3 期（2026-09/10/11）累计应投 999 / 501，合计 9,993（不含底仓）。进度滞后 = 实际市值 21,248 − 9,993 = +11,255。

**验收**：1440 展开 14 列 `ver=v1189`、`errs=[]`，合计行 50,000 / 3,331 / 9,993 / 21,248 / +11,255，表尾「首笔底仓 20%」；538 `docW=529 / innerW=538` 无横溢；`check_js` 22 块 ALL OK、`check_html_comments` 407 处 0 隐患、`check_globals` PASS、`_audit_alloc_cols` 60/60 PASS。迁移测试：预置 `{investMode:'base',baseRatio:30}` 后加载，存储变 20、标记 `1`。截图 `D:\Temp\probeui_0opwcmu5\v1189_base20_1440.png` / `D:\Temp\probeui_1dyelv6c\v1189_footer.png` / `D:\Temp\probeui_itpkyt4g\v1189_538.png`。

**发布 / 边界**：GitHub master `a3b69d93ffbe`，线上 5,817,277 B / SHA256 `D3CCABBF18A6BC721ADB551353EC5E30A64C4BE248F4088B2A1BFBE1314F480B` / 纯 LF / 41,560 行；线上 `?t=v1189live1&final=1` 返回 200、徽标 v1189，`verify_sync --gh-only` 字节一致 PASS。一次性迁移只针对「恰好 30%」的旧存档；若用户旧存档是其它值则不迁移。

**别碰**：不要把底仓加回 `_dcaProg` / `_rowProgT`；不要把 `_BP_TOTAL` 的 12 期改掉；不要改 `BT_DEFAULTS` 的回测底仓 30%；不要把 `_dcaFirst` 删掉（建仓首笔仍需要）；不要只改逐只不改合计 / 表尾。

## 10.74 资产配置「累计应投」恢复含底仓首笔（2026-12-03，已发布）

**需求**：用户看 v1189 截图红框「累计应投 9,993」问「累计应投不是19993吗？」，随后明确「改回含底仓并发布」。最新指令覆盖 v1188 的「不含底仓」旧口径。

**口径**：`累计应投 = 首笔底仓（目标 × 底仓比例）＋ 月投 × 已过定投期数`。仅底仓+定投模式有首笔；每月定投模式无首笔；一次性模式为 0。首笔按**计划口径**算，不读当前持仓缺口，故 012920 等已超目标行仍显示计划应投，不被缺口压成 0。

**改法**：①`_dcaProg` 恢复 `_dcaFirst(code) + _dcaMonthly(code) * _ME`；②新增 `_rowFirstT(tgtS)`：`c.plan === 'base'` 时返回 `Math.round(tgtS * (c.base || 0) / 100)`，其它模式 0；③`_rowProgT` 改为 `_rowFirstT(tgtS) + _rowMonthlyT(tgtS) * _ME`；④表头说明、`sumProg` / `_totProg` 注释、表尾 `alloc-plan-note` 改为「含底仓首笔」；⑤徽标 v1189→v1190，tag `fw2_v1190_alloc_prog_with_base`。`_audit_alloc_cols.py` D02/D15/E07 由 v1188 断言改为 v1190，D08 增加 `_rowFirstT` 唯一性。

**数值**：目标 50,000 / 底仓 20% / 12 期 / 已过 3 期。首笔合计 10,000、月投合计 3,331；5,000 行 1,999（1,000＋999）、2,500 行 1,001（500＋501）、合计 19,993。实际市值 21,248，进度滞后 +1,255（v1189 为 +11,255）。

**验收**：1440 展开 14 列 `ver=v1190`、`errs=[]`，合计行 50,000 / 3,331 / 19,993 / 21,248 / +1,255；表尾「累计应投 = 首笔底仓 + 月投 × 已过 3 期（含底仓首笔）」；538 `docW=529 / innerW=538` 无页面横溢；`check_js` 22 块 ALL OK、`check_html_comments` 408 处 0 隐患、`check_globals` PASS、`_audit_alloc_cols` 60/60 PASS。截图 `D:\Temp\probeui_q2xqafzp\v1190_prog_with_base_1440.png` / `D:\Temp\probeui_mp6bb5hx\v1190_prog_538.png`。

**发布 / 边界**：GitHub master `02ecac551524`，线上 5,818,227 B / SHA256 `1A85CFDDFCB77D4F7DD12AC6A1943E5461738DFFAC65AA22C7C504D545240EEA` / 纯 LF / 41,568 行；线上 `?t=v1190live1&final=1` 返回 200、徽标 v1190，`verify_sync --gh-only` PASS。未动目标金额、实际市值、调仓金额、目标偏移、信号阈值与回测引擎；`BT_DEFAULTS` 回测底仓仍 30%。

