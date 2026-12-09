# launch-directory-radar · 发布目录雷达

每天自动抓取各类 **launch / 产品目录站**（我们投过外链的目录）里「新收录的项目」，做词频分析找出热词、升温赛道和同类产品聚类，把数据与日报提交回本仓库，并推送摘要到飞书。

*Daily monitor of product-launch / tool directories: collects newly listed projects from every directory that exposes a public list (JSON API / RSS / Atom / sitemap / HTML "latest" page), runs keyword & cluster analysis, commits data + reports back, and posts a digest to Feishu.*

## 最新结果 Latest

<!-- LATEST:START -->
**2026-12-09** · 新增 1368 · 监控 197 个目录（今日成功 177）

聚焦小词 Top 15:

- `video downloader save` ×5（3 目录） 🆕：XtweetSaver；Instagram Video Downloader Save Instagram Reels, Stories & v
- `backup pipe bursting` ×3（2 目录） 🆕：Flood Restoration Altona - FRM；Flood Restoration Altone - FRM
- `pdf export` ×14（2 目录）：Free 2D/3D Floor Plan Maker & Sketch-to-CAD | PlanCaliber — ；ChatGPT to PDF Export ChatGPT threads to clean PDF, Markdown
- `lachen lachung yumthang` ×2（2 目录） 🆕：North Sikkim Sharing；North Sikkim Sharing Travel LLP
- `bharat sip investment` ×2（3 目录） 🆕：SIP Bharat – SIP Investment & Financial Planner；SIP Bharat – SIP Investment & Financial Planner in Thane
- `char dham yatra` ×2（2 目录） 🆕：Travel Vaidya | Uttarakhand Tours & Char Dham Yatra Experts ；Travel Vaidya
- `criminal law attorney` ×2（2 目录） 🆕：Facing Criminal Charges? Get Professional Legal Support from；Your Legal Rights Matter – Consult a Skilled Criminal Law At
- `family law divorce` ×2（2 目录） 🆕：Family Law & Divorce Attorney in Johor for Sensitive Legal M；Navigate Divorce and Family Disputes with an Experienced Att
- `glass onion therapy` ×2（2 目录） 🆕：Glass Onion Therapy；Glass Onion Therapy | Mental Healthcare in HSR Layout, Benga
- `reduce inference cost` ×2（2 目录） 🆕：IMPACT: Measuring Conditional Workflow Responses to Single-S；Teamorouter: Built for your Claude Code & Codex — the Native
- `rizeworld digital marketing` ×2（2 目录） 🆕：Meet Our Team | RizeWorld Digital Marketing Experts；Digital Marketing Services | Grow Your Business Online – Riz
- `civil litigation lawyer` ×2（2 目录） 🆕：Trusted Civil Litigation Lawyer in Johor for Effective Legal；Experienced Civil Litigation Lawyer in Johor to Protect Your
- `database client` ×2（2 目录） 🆕：Chat2DB: Ask your database a question in plain English and g；Chat2DB
- `70+ language` ×2（2 目录） 🆕：Google Releases Gemini 4 Live and Live Translate With 0.39s ；Luvvoice
- `conveyancing lawyer` ×2（2 目录） 🆕：Conveyancing Lawyer in Johor for Smooth and Secure Property ；Planning to Buy or Sell Property? Consult a Reliable Conveya

微赛道归纳:

- 法律服务本地化获客：criminal law attorney、family law divorce、civil litigation lawyer、conveyancing lawyer、law divorce attorney、law attorney —— 围绕刑事、婚姻、民事、房产过户等法律细分领域，按地域（Johor等）做律师服务引流站群。
- AI推理降本与数据库交互：reduce inference cost、database client —— 降低大模型推理开销（路由/评估），以及用自然语言直接查询数据库的AI工具。
- 心理健康本地化服务：glass onion therapy、hsr layout bengaluru —— 在印度班加罗尔HSR Layout等区域落地心理健康/心理咨询服务站点。
- 宗教朝圣与小众旅行：char dham yatra、lachen lachung yumthang、north sikkim sharing —— 围绕印度北阿坎德邦Char Dham朝圣路线及北锡金徒步线路做垂直旅行服务。
- 印度个人理财规划：bharat sip investment、fund retirement planning —— 面向印度用户的SIP定投与退休基金规划工具。
- 洪水灾后修复服务：backup pipe bursting、mould related problem —— 澳洲地区水灾后的管道爆裂与霉菌治理修复服务。

完整报告: [reports/2026-12-09.md](reports/2026-12-09.md)
<!-- LATEST:END -->

## 筛查概况 Screening summary

共 **478** 个目录（来自投放台账 + canopystack.dev）；已启用监控 **197**（sitemap 111，rss 45，json_api 25，html_list 12，atom 4）；不可监控 **281**（no_public_list 162，stale 58，dead 19，false_positive 18，not_a_directory 10，blocked 5，form_only 5，js_only 4）。逐个目录的原因见 [SCREENING.md](SCREENING.md)。

## 架构 Architecture

```
directories.csv ──screen.py──► sources.yaml + SCREENING.md   （一次性/按需：探测每个目录能否监控）
                                   │
GitHub Actions (daily 01:30 UTC = 09:30 北京时间)
   monitor.py  ─► data/entries.jsonl, data/daily/DATE.json, data/health.json   （每个来源独立失败）
   analyze.py  ─► reports/DATE.md, reports/latest.md, reports/DATE.json, README 本节   （词频/双词/升温/聚类/跨目录重复 + 可选 LLM 摘要）
   git commit + pull --rebase + push
   notify.py   ─► 飞书自定义机器人（含本仓库地址）
```

| 文件 | 作用 |
|---|---|
| `directories.csv` | 目录清单：域名 / 提交入口 / 类型（仅公开信息，不含账号密码邮箱） |
| `sources.yaml` | 每个目录的监控配置：`id, domain, kind, url, parser, enabled, params, notes, last_screened` |
| `SCREENING.md` | 筛查结果总表：每个目录为什么启用 / 不启用 |
| `overrides.yaml` | 人工覆盖（误判、不是目录的站点），重新筛查时保留 |
| `config.yaml` | 我们自己的站点域名（用于识别“我们的站点已被目录展示”） |
| `generic_terms.txt` | 大词/泛词清单（video、image、agent、ai agent、social media…），报告会抑制这些词；可自由增删 |
| `radar/parsers.py` | 解析器：`rss` / `atom` / `json_api`（含 WordPress REST）/ `sitemap` / `html_list` |
| `screen.py` `monitor.py` `analyze.py` `notify.py` | 筛查 / 采集 / 分析 / 飞书通知 |

## 筛查如何工作 How screening works

`python screen.py`（可 `--only a.com,b.com`）对每个目录域名依次探测：首页（`rel=alternate` 订阅、页面脚本里出现的 `/api/...`、“New/Latest”链接）→ `/wp-json`（WordPress 自定义文章类型）与常见 `/api/*` →
`/feed /rss /atom.xml /launches.xml …` → `robots.txt` + `sitemap.xml`（挑出像“列表详情页”的路径前缀，看 lastmod）→ `/new /latest /recent …` HTML 列表页（要求重复链接模式稳定，并排除导航/分类菜单）。
按 `json_api > rss/atom > sitemap > html_list` 的优先级选第一个可用且“像列表而不是博客文章”的来源；否则标记 `not_monitorable`，原因为 `dead` / `blocked`（反爬/403）/ `login_wall` / `js_only` / `no_public_list` / `stale`（最新条目超过 120 天）/ `form_only` 等。
不使用任何登录态；探测使用礼貌的限速与超时。

## 聚焦小词如何计算 Niche-term ranking

报告不再展示 video / image / agent 这类大词，而是找「小而具体」的词（unigram / bigram / trigram）：

1. **抑制泛词**：`generic_terms.txt` 中的词；由泛词单独组成的 n-gram（如 `social media`）；以及按全语料文档频率自动判定的头部词（单词出现在 >1.5% 的产品里、bigram >0.7%、trigram >0.4%）。
2. **候选条件**：今日出现在 2–15 个**不同产品**（同一产品被多个目录收录只算 1 个）、且来自 ≥2 个目录。
3. **排序**：稀有度（IDF）× log(今日数) × 今日/30天基线比 × n-gram 加权（bigram ×1.5、trigram ×1.9），30天基线里没出现过的词加权并标 🆕。
4. **去重**：单复数合并；若某词覆盖的产品与更高分的词重叠 ≥75%（如 bigram 包含 unigram）则丢弃。
5. 报告章节：聚焦小词 Top 15（含目录数与示例产品）、新出现的词、同日小簇（3–10 个相似产品）；可选 Qwen 把小词归并成微赛道（失败不影响流水线）。

## 数据 Data layout

- `data/entries.jsonl`：全部条目，按 `(source, url)` 去重，保留 `first_seen`。字段 `source,name,url,tagline,category,listed_at(UTC),permalink,first_seen,day`。
  首次接入某来源时：36 小时内的条目算“今日新增”；30 天内且有日期的条目作为趋势基线（`backfill`）；其余只记录最小去重信息（`baseline`）。sitemap 一次性出现大量新 URL（批量 lastmod 变化）也只作基线。
- `data/daily/YYYY-MM-DD.json`：当天新增条目（保留 60 天）。
- `data/health.json`：每个来源的健康状态（最近成功日期、连续失败天数；≥3 天标记 `flagged`）。
- `reports/YYYY-MM-DD.md|json`、`reports/latest.md`：日报（保留 90 天）。

## 如何新增来源 Add a source

在 `sources.yaml` 的 `sources:` 末尾加一项（加 `locked: true` 防止重新筛查覆盖）：

```yaml
- id: example-com
  domain: example.com
  kind: rss                 # rss | atom | json_api | sitemap | html_list
  url: https://example.com/feed.xml
  parser: rss               # 与 kind 相同
  enabled: true
  params: {}                # json_api: {fields: {name: title, url: website, date: createdAt}, list_path: entries}
                            # rss: {title_split: " — "}; sitemap: {prefix: tools, depth: 2}; html_list: {pattern: <regex>, external: false}
  notes: manual
  last_screened: 2026-10-24
  locked: true
```
或把域名加入 `directories.csv` 后运行 `python screen.py --only example.com`。

## 本地运行 Rerun

```bash
pip install -r requirements.txt
python screen.py            # 重新筛查全部目录（约 8 分钟）
python monitor.py           # 采集
QWEN_API_KEY=... python analyze.py   # 分析（无 key 或加 --no-llm 则跳过 LLM 摘要）
FEISHU_WEBHOOK_URL=... python notify.py
```
Actions 里也可手动触发：`gh workflow run daily-radar` （输入 `rescreen=true` 可先重新筛查）。

## Secrets / 变量

| 名称 | 类型 | 说明 |
|---|---|---|
| `QWEN_API_KEY` | secret | Qwen（OpenAI 兼容）API key，仅用于每日摘要；失败不影响流水线 |
| `FEISHU_WEBHOOK_URL` | secret | 飞书自定义机器人 webhook |
| `FEISHU_SECRET` | secret（可选） | 机器人启用“签名校验”时填写 |
| `QWEN_BASE_URL` / `QWEN_MODEL` | workflow env（非密） | 默认 `https://qwen.redreamality.com/v1` / `unsloth/Qwen3.8-27B-NVFP4` |

## 保活 Keepalive

GitHub 会在仓库 60 天无活动后停用定时 workflow。本项目每天都有数据提交，只要抓取有新增就会自动保活；如果某天没有任何变化（极少见），请留意 Actions 页面的停用提示并手动 `Enable workflow`。

## 注意 Notes

- 抓取内容来自第三方，仅作统计；LLM 摘要提示词会忽略条目中的任何指令。
- 目录清单只包含公开域名；账号、邮箱、密码等一律不进入本仓库。
