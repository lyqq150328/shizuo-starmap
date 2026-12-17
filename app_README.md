# output/app 应用成果包说明（app_README.md）

- 版本：v2.1-aurora（界面：一卷诗史星图 · 配色精修 + 卷间衔接动效 + 双 Canvas；数据层仍为 v1.1-spec，未改动）｜ 锁定时间：2026-12-17 21:53:19 ｜ 生成时间：2026-12-17 21:56:02
- 封版状态：MANIFEST.sha256 已生成（成品文件逐文件 SHA-256，文件数与总大小见清单头部）；交付说明：`output/app/交付说明_v1.2.md`（保留）
- 生成脚本：`scripts/make_app.py`（模板 `scripts/app_template_v2.html`）；冒烟：`scripts/app_smoke_stars.mjs`。只读 `output/final` 封版成品派生，不重跑 poems/relations、不改数值、不新增外部数据、不编造坐标/外部 ID。
- 复现命令：`python scripts/make_app.py`（预期：原 41 项 + 星图静态 36 项全 PASS）；`node scripts/app_smoke_stars.mjs`（需本地服务）→ `python scripts/make_app.py --gate-only` 写入运行态门禁；`python scripts/make_manifest.py` 重建清单。
- 打开方式：
  1. 本地预览（推荐）：在工作区根目录执行 `python -m http.server 8787 --directory output/app`，浏览器打开 `http://127.0.0.1:8787/index.html`；
  2. 直接双击 `output/app/index.html`（file://）也可用，但部分浏览器会拦截 `fetch` 读 JSON，页面会给出切换到本地服务的提示；
  3. 页面不依赖任何外部 CDN / 字体 / 图片 / 地图 SDK，断网可运行；字体使用系统回退栈（Noto Serif SC / Songti SC / STSong / SimSun 与 STKaiti / KaiTi）。

## 一、文件清单（文件名 / 大小 / 行数 / 生成时间 / 字段）

| 文件 | 大小 | 行数/记录数 | 生成时间 | 字段（主字段） | 说明 |
|---|---|---|---|---|---|
| index.html | 135534 B | 2055 行 | 2026-12-17 21:56:02 | — | 单页应用（纯 HTML/CSS/JS，无 CDN；v2.1-aurora 星图卷：封面 + 卷首语 + 五卷 + 检索面板 + 人物卷宗抽屉；配色精修与卷间衔接动效） |
| data/persons_index.json | 8411198 B | 47573 条（+meta/fields） | 2026-12-17 21:56:02 | person_id, name, dynasty, dynasty_raw, poem_total, tier_counts(T1/T2/T3/T4/T0), genre_raw | 全量人物索引：卷一星图 47,573 星、亮星录、检索、朝代筛选、抽屉的数据底座 |
| data/network_t1_sample.json | 2593984 B | 节点 300 / 子图边 1703 / 扩展边 10457 / 卡边索引 10 人 | 2026-12-17 21:56:02 | nodes[]: person_id,name,dynasty,degree,weighted_degree,betweenness,eigenvector,is_isolated; edges[]: id,source,target,relation_type,weight,evidence,evidence_relation_id,rule,confidence; ext_edges[]; person_cards_relations | T1 核心网络子图：度最高 300 节点 + 两端均在其中的 1,703 条聚合边（卷三弦歌） |
| data/person_cards.json | 10383 B | 10 张 | 2026-12-17 21:56:02 | card_no, person_id, name, dynasty, poem_total, genre_raw, tier_counts, network{degree_weighted,centrality}, rep_works[], relations_sample[], time_place_sample[] | 10 张人物卡样例（卷四“其一”十张卡 + 抽屉） |
| data/four_dim_sample.json | 50693 B | 100 条 | 2026-12-17 21:56:02 | sample_id, person_id, person_name, dynasty, poem_title, genre_raw, tier, relation_type, to_person_id, to_person_name, evidence_title, evidence_rule, clue_time, clue_place, clue_kind, clue_value | 人物—作品—关系—时空四维联动样例 100 条（卷四“其二”，分页 25 条） |
| data/dynasty_summary.json | 20095 B | 224 条 | 2026-12-17 21:56:02 | dynasty_raw, normalized_dynasty, persons, entries | 朝代汇总（卷二纪年条形图 + 卷一/卷三朝代筛选） |
| data/genres_summary.json | 5061 B | 26 条 | 2026-12-17 21:56:02 | genre_raw, normalized_genre, tier, entries, persons | 体裁汇总（卷二“四种亮度”体裁分层卡片） |
| data/time_place_sample.json | 41922 B | 137 条（源表 1,083,805 行） | 2026-12-17 21:56:02 | clue_id, person_id, name, poem_title, genre_raw, tier, clue_type, clue_kind, clue_value, coords(恒空), time_type, place_type, place_raw, place_norm, qu_type | 时空文本线索样例（卷四“其三”137 张线索卡 + 抽屉）；coords 全为空串，显示“坐标未提供” |
| app_README.md | 17835 B | 99 行 | 2026-12-17 21:56:02 | — | 本文件 |
| app_gate.md | 11227 B | 137 行 | 2026-12-17 21:56:02 | — | 应用层门禁记录（原 41 项 + 星图静态/运行态 + 版本记录） |
| 交付说明_v1.2.md | 10666 B | 113 行 | 2026-12-17 10:45:59（v1.2-app 归档时生成，保留） | — | v1.2-app 封版交付说明（打开方式/文件清单/关键数字/功能/口径/复现） |
| MANIFEST.sha256 | 1357 B | 16 行 | 2026-12-17 21:56:02（v2.1-aurora 重建） | sha256、相对路径 | 成品 SHA-256 清单（11 个成品文件，不含清单自身；`cd output/app && grep -v "^#" MANIFEST.sha256 \| sha256sum -c -` 校验） |

### 1.1 v2.0–v2.1 新增 / 修改文件登记

| 文件 | 类型 | 说明 |
|---|---|---|
| scripts/app_template_v2.html | 新增 / 修改 | 全新星图卷模板：设计变量、封面星空 Canvas、六段叙事（卷首语 + 五卷）、人物星图 Canvas、朝代条形图、体裁分层、弦歌网络 Canvas + 观星手记、十张人物卡、四维联动表、137 条时空线索、校勘九条、检索面板、人物卷宗抽屉、原文/简体显示层；v2.1-aurora 追加配色精修（--night-2/3、--head-*/--rail-* 换色变量）、六卷渐变雾带、首屏分段入场与印章落印、同组交错显现、条形生长、Canvas 淡入 |
| scripts/app_template.html | 修改 | 作为“当前模板”副本与 v2 同步（内容同 app_template_v2.html）；v1.3 旧模板备份在 `scripts/app_template_v13_masonry.html` |
| scripts/make_app.py | 修改 | `APP_VER=v2.1-aurora`；`build_html` 注入 zhconv 生成的繁→简字级映射（`__T2S_FROM__/__T2S_TO__`）；以 `stars_static_gate()`（36 项，v2.1 增 6 项配色/动效断言）替换 masonry 静态门禁；`runtime_items()` 读取 `output/_work/stars_smoke.json`；`write_gate`/`write_readme` 重写；保留 `--gate-only` |
| scripts/app_smoke_stars.mjs | 新增 | CDP 冒烟：五宽度无横向溢出与截图、首屏标题可见、星图 47,573 星已绘制、弦歌 300/1703、检索李白与 15188、朝代唐（节点 32）、点线读证据诗题、四维分页、人物卡、时空线索 coords 空、Esc、原文/简体切换、顶栏夜/昼换色（headerTone）、console/网络/外部请求统计 |
| scripts/app_smoke_masonry.mjs、scripts/app_smoke.mjs | 保留（未改） | 历史版本冒烟脚本（对应 v1.3 / v1.2 DOM），不再用于 v2.0 |
| output/_work/stars_*.png、stars_section_*.png、stars_smoke.json | 新增 | 五宽度截图、分卷截图与冒烟实测结果 |
| output/app/index.html、app_README.md、app_gate.md、MANIFEST.sha256 | 修改 | 重新生成（data/*.json 数值与口径不变，仅 `meta.at` 生成时间戳随重建刷新）；MANIFEST 重算 SHA-256 与总大小 |

## 二、v2.1-aurora 设计系统与结构

| 用途 | CSS 变量 | 值 | 落地 |
|---|---|---|---|
| 夜空底（三阶） | `--night` / `--night-2` / `--night-3` | `#081524` / `#0d2036` / `#153650` | 封面与卷一/卷三的墨蓝夜色（径向渐变：深—中—亮三阶，比 v2.0 更深、更蓝） |
| 宣纸底 | `--paper` / `--paper-2` | `#f6f1e5` / `#efe6d3` | 卷首语、卷二纪年、卷四诗心、页脚（更暖的宣纸色，减轻灰绿感） |
| 卡片 | `--card` | `#fdfaf1` | 人物卡、体裁卡、线索卡、表格、抽屉（比纸底亮一档，层级更清楚） |
| 墨色正文 | `--ink` / `--ink-soft` / `--muted` | `#1e3a35` / `#3b5751` / `#6e6959` | 标题与正文（墨绿取自古书，v2.1 加深主墨色提高对比） |
| 朱砂 | `--red` / `--red-hi` | `#b03a25` / `#c9503a` | 卷次 kicker、选中胶囊、印章、关键数字、焦点环（略提亮，暗底更醒目） |
| 描金 | `--gold` / `--gold-hi` / `--gold-soft` | `#c9a03a` / `#e7c67a` / `#d9b45a` | 星等、夜空段强调色、暗底下的导航高亮与焦点环 |
| 顶栏 / 书签换色 | `--head-bg` `--head-fg` `--head-muted` `--head-line` `--rail-bg` `--rail-fg` | 浅卷 `rgba(246,241,229,.92)` / 墨色；`body.tone-dark` 切为 `rgba(8,21,36,.8)` / 米白 | 顶栏与右侧卷次书签随当前卷的夜/昼底色平滑换色（0.5s） |
| 画布色板（JS `CANVAS_COLORS`） | 星等 T1–T0 | `#f3d89c` `#8fd3c6` `#c6b6ee` `#93b3d4` `#bdb49c` | 星图/网络/体裁条统一提亮（金 / 青 / 紫 / 灰蓝 / 灰褐），关系边与朝代色同步协调 |
| 字体 | `--font-serif` / `--font-kai` / `--font-sans` | Noto Serif SC / STKaiti / system-ui 回退栈 | 标题与正文衬线；封面副题与印章楷体；标签无衬线（全部系统回退，无外链字体） |
| 缓动 | `--ease` / `--ease-out` | `cubic-bezier(.22,.68,.16,1)` / `cubic-bezier(.16,1,.3,1)` | 状态换色用 `--ease`；入场/显现/抽屉用 `--ease-out`（收尾更缓）；`prefers-reduced-motion` 全部关闭 |

- 结构：封面（100svh 星空 Canvas + 标题 + 朱砂印章 + 三个数字）→ 卷首语（四段散文 + 四个数字 + 执笔者曰）→ 卷一·星野（全量人物星图 Canvas + 朝代胶囊 + 亮星录十二 + 执笔者曰）→ 卷二·纪年（数人/数条目切换的朝代条形图 + 四种亮度体裁分层）→ 卷三·弦歌（300 人网络 Canvas + 关系胶囊 + 观星手记 + 图例）→ 卷四·诗心（十张人物卡 / 四维联动表 / 137 条时空线索卡）→ 卷五·校勘（九条口径 + 数据/复现/打开）→ 页脚。
- 右侧卷次书签（≥1200px）+ 顶部卷次导航 + 顶部进度细线；`/` 打开检索面板，`Esc` 关闭面板或抽屉。
- v2.1 配色思路：夜更沉、纸更暖、墨更深、朱砂更亮、鎏金更稳——四组关系（夜/纸、墨/纸、朱砂/纸、金/夜）互相拉出对比，同时把画布星等与关系色一起抬亮，使卷一/卷三的夜色与纸卷读起来是一套颜色。
- v2.1 衔接动效：① 每一卷顶部有一道“前卷底色→透明”的渐变雾带（纸→夜为入暮、夜→纸为破晓，卷五底部再淡回纸色接页脚）；② 首屏 kicker → 标题 → 副题 → 数字 → 按钮分段上浮（0.12s 间隔），朱砂印章单独“落印”；③ `.rv` 同层交错 70ms、`.stg` 容器内子项 8 级 50ms 递进（人物卡、亮星录、体裁卡、线索卡、校勘九条）；④ 顶栏与右侧书签在夜/昼卷之间 0.5s 平滑换色（`body.tone-dark`）；⑤ 朝代条形从 0 交错生长（34ms/根），体裁条 60ms/张；⑥ 星图与网络 Canvas 随卷淡入 1.15s。

## 三、功能与交互（全部保留，重新表达）

| 功能 | 页面位置 / 操作 | 说明 |
|---|---|---|
| 搜人物 | 顶部“检索人物 /”按钮或按 `/`；面板内输入姓名、人物ID或朝代，防抖 150ms，6000 人/块分块扫描 | 命中后 ↑↓ 选择、Enter 或点击打开卷宗；“李白”→ 15188；简体检索也能命中繁体原名 |
| 人物卷宗（抽屉） | 右侧 470px 抽屉，`概览 / 关系 / 时空` 三栏；Esc、遮罩、× 关闭 | 概览：诗作总数、T1–T5/T0 分层条、体裁分布（原表原名）、子图网络指标（近似中介标注）、代表作；关系：子图邻边/人物卡关系/四维样例，带证据诗题、weight、rule、confidence、编号；时空：题内线索，一律“坐标未提供” |
| 人物星图（卷一） | 47,573 星全量 Canvas：半径=log10(1+诗作总数)，颜色=主导体裁（T1 金 / T2 青 / T3 紫 / T4 灰蓝 / T0 灰褐）；悬停读出“姓名·朝代·条数·主导体裁”，点击开卷宗 | 星位为人物ID散列，不含地理与先后；朝代胶囊/下拉高亮该朝代（其余降至 8% 亮度），状态行显示“当前星域：唐 · 3,273 人 · 32,118 条” |
| 亮星录 | 卷一星图下方 12 张卡：名次、姓名、朝代、诗作总数、分层条 | 点击开卷宗；诗作总数最多的十二位（如弘历 43,290、陆游 10,176） |
| 朝代筛选 | 卷一胶囊（前 12 朝代 + 全部）+ 224 全量下拉；卷三 `#netDyn` 联动同一状态 | 同时驱动星图高亮、网络高亮及状态文本；选“唐”时网络状态显示“当前可见：节点 32 ｜ 边 1,703（唐 高亮）” |
| 卷二 · 纪年 | “数人 / 数条目”分段切换，16 个朝代横向条形图（唐以朱砂标出） | 数人：清 10,940 / 明 7,474 / 南宋 5,421 … 唐第 6；数条目：清 479,672 / 明 374,125 / 明末清初 154,200 … 唐退至第 10 |
| 卷二 · 体裁分层 | 五张“亮度”卡：T1 核心诗体 / T2 词曲 / T3 赋骚联 / T4 文章文献 / T0 未分层 | 各层条目、占比与头部体裁；注明 T1 进核心网络、T4 不计为“诗”、T0 待人工确认 |
| 网络视图（卷三） | 300 节点 / 1,703 聚合边的力导向 Canvas：滚轮缩放、拖拽平移、点星开卷宗、点线读证据；关系胶囊（全部/同代交游/次韵/用韵/叠韵/步韵/和韵/集句）；“显示扩展边”默认关闭、“显示人名”、“重排布局” | 点线后右侧“观星手记”列出：证据诗题（大号衬线）、两端人物与朝代、关系类型、weight、rule、confidence、evidence_relation_id；扩展边勾选并选朝代后以虚线画出 |
| 人物卡样例（卷四其一） | 十张“档案卡”网格（其一到其十）：编号、朝代徽标三色循环、姓名、诗作总数、分层条、体裁摘要、关系摘要 | 点击或 Enter 打开卷宗；“对象未识别（待人工确认）”原文保留 |
| 四维联动（卷四其二） | 白底表格卡：粘性表头、斑马纹、分页 25 条；关系类型胶囊 + 朝代下拉筛选 | 100 条；列：# / 人物（点击开卷宗）/ 朝代 / 作品（题·体裁）/ 关系 / 对象 / 证据诗题·规则 / 时空线索；状态“共 100 / 100 条 · 第 1 / 4 页 · 每页 25 条” |
| 时空线索（卷四其三） | 137 张线索卡，按 clue_kind（山水/行旅/楼阁/都邑/寺观/关隘/干支/年号）胶囊筛选 | 卡片含 地点/时间 标、kind、诗题原字、线索值、人物、体裁；右下恒为“坐标未提供” |
| 原文 / 简体 | 右上角“原文 / 简体”按钮 | 默认简体（zhconv 字级映射，仅显示层），一键切回数据原文；统计、卡片、表格、抽屉、边面板、检索结果同步切换；不改写 data/*.json |
| 口径提示（卷五） | 校勘九条 + 数据/复现/打开；页脚口径小字 | 坐标全空不做地图打点 · T4 文不进核心网络 · 聚合边≠原始关系条数 · 中介中心性为近似值 · 扩展边默认关闭 · 稀疏列不等于没有 · 只写关联不写因果 · 外部数据未接入 · 界面与数据分开 |
| 状态与错误 | 启动“正在展开星图…”过渡；fetch 失败时给出本地服务命令；四维/线索/检索均有空态 | — |

## 四、数据口径（未改动）

- 人物：`persons_index.json` 来自 `output/final/persons.csv`（47,573 行），`tier_counts` 为该人物诗作列表按 T1–T4/T0 分层计数；**不把“文/曲/辭賦/騷/聯”默认算作诗作**。
- 规模：原表诗作总数合计 1,996,305；已解析分层条目 1,824,802（T1 1,472,153 · T2 119,192 · T3 20,150 · T4 181,180 · T0 32,127）；差额 171,503 条为体裁列表未能解析/未标注的条目，不强行归类。
- 网络：`network_t1_sample.json` 取自 `network_metrics_t1.csv`（18,298 行，含 8,447 孤立点）按 degree 降序（同度按 person_id 升序）取前 300 节点；`edges` = `network_edges_t1.csv`（24,933 行聚合边）中 source 与 target 均在 300 节点内的 1,703 条，逐字段一致。
- 聚合边 ≠ 原始关系条数：每行是同一 (source,target,relation_type) 的聚合，weight=聚合条数；300 节点子图 1,703 条聚合边 weight 合计 3,505，对应 T1 已匹配原始关系 40,747 条；全图 24,933 条聚合边。
- 中介中心性：`network_metrics_t1.csv` 为 300 源点抽样 Brandes 近似值，不是精确全源结果。
- 关系类型：social（同代交游）、ciyun（次韵）、yongyun（用韵）、heyun（和韵）、buyun（步韵）、dieyun（叠韵）、jiju（集句）。
- 时空：`time_place_sample.json` 的 `clue_value/place_raw/place_norm` 为诗题原文文本线索，`coords` 全部空字符串；不做地图打点、不编造坐标。取样口径：优先 10 位人物卡人物题内线索（每人最多 30 条），再按源表顺序补齐，共 137 条。

## 五、限制说明

1. 本包只读 v1.1-spec 封版成品派生；任何数值不改动，如与 `output/final/summary.json` 不一致，以 final 为准。v2.0-starmap / v2.1-aurora 只重做界面、配色与动效，未增删功能与数据。
2. 网络子图为 300 节点抽样展示，不是全图；扩展边为 top300 与图外的连接，非 top300 之间的边不在此展示。
3. 人物卡关系样例中“对象未识别(待人工确认)”为原始抽取状态（title_only 规则），已如实保留，不代表确定关系。
4. 集句/步韵列为稀疏列，空值不等于“无此关系”；时空线索只展示题内文本线索，时间线索中无精确公历年。
5. 星图坐标为人物ID散列，仅为排布，不含地理、年代或评价含义；亮度只表达记录条数。
6. 界面简化为显示层转换（zhconv 字级映射，1,716 个 BMP 单字；扩展区罕用字不转换，避免 JS UTF-16 码元错位），数据原文保留在 data/*.json 并可一键切回；映射不做词组消歧，学术引用请以“原文”模式为准。
7. 不编造外部 ID（CBDB/CNKGraph）；本包不含任何外部 ID 字段。
8. 本包为演示/申报素材，因果表述只应写“结构关联/时序共现/影响线索”。
