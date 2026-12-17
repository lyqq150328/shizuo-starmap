# 应用层门禁记录 app_gate.md

- 生成时间：2026-12-17 21:57:02
- 版本：v2.1-aurora（界面：一卷诗史星图 · 配色精修 + 卷间衔接动效 + 星图/弦歌双 Canvas；数据层仍为 v1.1-spec，只读 output/final 已封版成品，不重跑 poems/relations，不改数值）
- 断言总数：93，通过：93，失败：0
- 构成：原应用层 41 项（v1.2-app 保留）+ 星图静态 36 项 + 星图运行态 16 项
- 原有门禁复核：30 项（quality_gate.md）+ 23 项（gate_spec.md）全部 PASS
- 结论：全部 PASS

## 一、原有应用层门禁（41 项，v1.2-app 保留）

| # | 断言 | 结果 | 详情 |
|---|---|---|---|
| 1 | app:json_valid:persons_index.json | PASS | 8411198 bytes |
| 2 | app:no_empty_pk:persons_index.json | PASS | records=47573; empty_pk=0 |
| 3 | app:json_valid:network_t1_sample.json | PASS | 2593984 bytes |
| 4 | app:no_empty_pk:network_t1_sample.json | PASS | nodes=300;edges=1703; empty=0 |
| 5 | app:json_valid:person_cards.json | PASS | 10383 bytes |
| 6 | app:no_empty_pk:person_cards.json | PASS | cards=10; empty=0 |
| 7 | app:json_valid:four_dim_sample.json | PASS | 50693 bytes |
| 8 | app:no_empty_pk:four_dim_sample.json | PASS | rows=100; empty=0 |
| 9 | app:json_valid:dynasty_summary.json | PASS | 20095 bytes |
| 10 | app:no_empty_pk:dynasty_summary.json | PASS | rows=224; empty=0 |
| 11 | app:json_valid:genres_summary.json | PASS | 5061 bytes |
| 12 | app:no_empty_pk:genres_summary.json | PASS | rows=26; empty=0 |
| 13 | app:json_valid:time_place_sample.json | PASS | 41922 bytes |
| 14 | app:no_empty_pk:time_place_sample.json | PASS | rows=137; empty=0 |
| 15 | app:index_html:no_external_cdn | PASS | ext_refs=0 |
| 16 | app:index_html:local_data_only | PASS | uses fetch ./data/*.json |
| 17 | app:index_html:has_features | PASS | six feature anchors present |
| 18 | app:index_html:size | PASS | 135534 bytes |
| 19 | app:network:nodes_le_300 | PASS | 300 |
| 20 | app:network:nodes_unique | PASS | 300 |
| 21 | app:network:edges_1703_both_in_top300 | PASS | 1703 |
| 22 | app:network:edges_match_csv | PASS | app=1703 csv=1703 rowcnt=1703 |
| 23 | app:network:edge_fields | PASS | relation_type/evidence present |
| 24 | app:network:node_fields | PASS | ok |
| 25 | app:person_cards:10 | PASS | 10 |
| 26 | app:person_cards:ids_match_md | PASS | 100545,16932,47581,47659,87998,15188,73668,47417,101206,16781 |
| 27 | app:four_dim:100 | PASS | 100 |
| 28 | app:four_dim:tier_all_T1 | PASS | Counter({'T1': 100}) |
| 29 | app:time_place:nonempty | PASS | 137 |
| 30 | app:time_place:coords_all_empty | PASS | rows=137 |
| 31 | app:no_fake_coords_in_html | PASS | no map SDK / no coord literals |
| 32 | app:no_external_id | PASS | extra_id_keys=[] |
| 33 | app:no_external_id_fields | PASS | no external id field names |
| 34 | app:no_cbdb_fields | PASS | none |
| 35 | app:scope_note | PASS | meta.scope_note ok |
| 36 | app:gate_30_still_pass | PASS | {'pass': 30, 'fail': 0, 'all_pass': True} |
| 37 | app:gate_23_still_pass | PASS | {'total': 23, 'pass': 23, 'fail': 0, 'all_pass': True} |
| 38 | app:spec_gate_items_still_pass | PASS | 23/23 |
| 39 | app:persons_count_47573 | PASS | 47573 |
| 40 | app:dynasty_rows_224 | PASS | 224 |
| 41 | app:genres_rows_26 | PASS | 26 |

## 二、星图门禁（v2.0-starmap 起，v2.1-aurora 扩充）

### 2.1 静态门禁（构建期，scripts/make_app.py）

| # | 断言 | 结果 | 详情 |
|---|---|---|---|
| 42 | stars:css_vars_defined | PASS | missing=[] fonts_ok=True |
| 43 | stars:css_vars_used | PASS | unused=[] |
| 44 | stars:key_surfaces_use_tokens | PASS | bad=[] |
| 45 | stars:palette_confined_in_js | PASS | palette=True hex_outside=[] |
| 46 | stars:no_img_no_url | PASS | img=0 css_url=0 |
| 47 | stars:title | PASS | title + lang |
| 48 | stars:five_juan_and_preface | PASS | juan-0..5 present |
| 49 | stars:hero_fullscreen | PASS | hero 100svh + 星空 canvas + 标题印章 |
| 50 | stars:canvases | PASS | sky/atlas/atlasFx/net |
| 51 | stars:atlas_log_radius | PASS | 半径按 log10(1+诗作总数) 映射；颜色按主导体裁分层 |
| 52 | stars:atlas_hover_click | PASS | 悬停读出人物 + 点击打开卷宗 |
| 53 | stars:network_frame | PASS | 网络大卡片 + 右侧观星手记 |
| 54 | stars:search_palette | PASS | 检索面板 + placeholder |
| 55 | stars:search_debounce_chunk | PASS | 防抖 150ms + 6000/块 + 简体/原文双路匹配 |
| 56 | stars:drawer_3_tabs | PASS | 概览/关系/时空 |
| 57 | stars:dyn_chips_224 | PASS | 朝代胶囊 + 224 全量下拉（卷一/卷三联动） |
| 58 | stars:fd_pagination_25 | PASS | 四维 25 条/页 |
| 59 | stars:fd_table_style | PASS | 粘性表头 + 斑马纹 |
| 60 | stars:clue_coords_empty_note | PASS | coords 恒显示“坐标未提供” |
| 61 | stars:t2s_map_injected | PASS | map chars=1716 -> 1716 bmp=True |
| 62 | stars:ui_copy_simplified | PASS | template traditional chars=[] |
| 63 | stars:script_toggle | PASS | 右上角 原文 / 简体 切换 |
| 64 | stars:scope_phrases | PASS | 五条口径 + “口径提示” |
| 65 | stars:ext_default_off | PASS | 扩展边默认关闭 |
| 66 | stars:no_fabricated_claim | PASS | 外部数据缺失声明 + 待确认表述 |
| 67 | stars:reduced_motion | PASS | prefers-reduced-motion 关动效 |
| 68 | stars:keyboard_a11y | PASS | / 聚焦检索；Esc 关抽屉；焦点环 |
| 69 | stars:typography_scale | PASS | 标题 clamp + 平衡换行 + 等宽数字 |
| 70 | stars:reveal_animation | PASS | 滚动显现 |
| 71 | stars:seam_gradients | PASS | 六卷顶部“前卷底色→透明”渐变雾带 + 卷五底部回收页脚 |
| 72 | stars:hero_stagger | PASS | 首屏分段上浮入场 + 印章落印 |
| 73 | stars:header_tone_switch | PASS | 顶栏/书签随夜-昼卷平滑换色（tone-dark） |
| 74 | stars:reveal_stagger | PASS | 同组 .rv 交错 70ms + .stg 子项 8 级递进 |
| 75 | stars:bar_grow | PASS | 朝代条形与体裁条从 0 生长（交错 34ms / 60ms） |
| 76 | stars:canvas_fade | PASS | 星图/网络双 Canvas 随卷淡入（reduced-motion 不隐藏） |
| 77 | stars:html_size | PASS | 135534 bytes |

### 2.2 运行态门禁（浏览器实测，scripts/app_smoke_stars.mjs → output/_work/stars_smoke.json）

| # | 断言 | 结果 | 详情 |
|---|---|---|---|
| 78 | stars:no_hscroll_5_widths | PASS | {'375': False, '768': False, '1024': False, '1280': False, '1440': False} |
| 79 | stars:screenshots_5 | PASS | {'375': 'output/_work/stars_375.png (196823 B)', '768': 'output/_work/stars_768.png (344299 B)', '1024': 'output/_work/stars_1024.png (432262 B)', '1280': 'output/_work/stars_1280.png (508589 B)', '1440': 'output/_work/stars_1440.png (554612 B)'} |
| 80 | stars:hero_title_visible | PASS | {'titleOk': True, 'text': '人类群星闪耀时诗作篇', 'rect': [93, 239, 1240, 140]} |
| 81 | stars:atlas_47573_drawn | PASS | {'count': 47573, 'drawn': True} |
| 82 | stars:network_300_1703 | PASS | {'nodes': 300, 'edges': 1703, 'extCount': 0, 'k': 1.12, 'extChecked': False, 'labelsChecked': True} |
| 83 | stars:search_libai | PASS | {'hits': 1, 'sel': '15188', 'drawerHasName': True, 'drawerOpen': True} |
| 84 | stars:search_15188 | PASS | {'hits': 1, 'sel': '15188'} |
| 85 | stars:dyn_tang_netstat_32 | PASS | {'active': '唐', 'netStat': '当前可见：节点 32 ｜ 边 1,703（唐 高亮）｜ 子图 300 节点 · 1,703 聚合边'} |
| 86 | stars:network_edge_evidence | PASS | {'hit': True, 'panel': '证据诗题《送人还关中》两端李梦阳（明） → 关中（北宋）关系类型同代交游social聚合条数weight=2weight 为聚合条数抽取规则rule=title_name置信度co'} |
| 87 | stars:four_dim_100 | PASS | {'total': 100, 'of': 100, 'pages': 4, 'page': '第 1 / 4 页 · 每页 25 条', 'stat': '共 100 / 100 条', 'rows': 25, 'rows2': 25, 'rows4': 25, 'page4': '第 4 / 4 页 · 每页 25 条'} |
| 88 | stars:person_cards_10 | PASS | {'boxes': 10, 'stat': '共 10 张人物卡样例（person_cards.json）· 点击任一张，在右侧展开“概览 / 关系 / 时空”。'} |
| 89 | stars:time_place_137_coords_empty | PASS | {'rows': 137, 'coordsCells': 137, 'coordsAllEmpty': True, 'stat': '共 137 条 · 当前：全部'} |
| 90 | stars:drawer_esc_close | PASS | {'closed': True} |
| 91 | stars:script_toggle_orig_simp | PASS | {'simpBtn': '原文', 'origBtn': '简体', 'backBtn': '原文', 'origScript': 'orig', 'backScript': 'simp', 'simpText': '弘历', 'origText': '弘曆', 'backText': '弘历', 'origOk': True, 'backOk': True} |
| 92 | stars:header_tone_runtime | PASS | {'top': 'dark', 'star': 'dark', 'year': 'light'} |
| 93 | stars:smoke_console_clean | PASS | {'consoleErrors': 0, 'exceptions': 0, 'logErrors': 0, 'netFails': 0, 'externalRequests': 0} |

- 5 张截图存档：`output/_work/stars_1440.png`、`stars_1280.png`、`stars_1024.png`、`stars_768.png`、`stars_375.png`；另附分卷截图 `output/_work/stars_section_*.png`。

## 三、口径与限制（与 app_README.md 一致）

- 坐标全空，不做地图打点（time_place_sample.json 的 coords 字段 137/137 为空串；界面显示“坐标未提供”）。
- T4 文不进核心网络；核心网络仅 T1 核心诗体（律诗/绝句/古风/排律/四言诗/六言诗/五言/七言）；T2 词曲仅扩展层；T3 赋骚联、T4 文章文献单列。
- 聚合边 ≠ 原始关系条数：全量 24,933 条聚合边 ≠ 40,747 条原始 T1 已匹配关系；应用子图 1,703 条聚合边 weight 合计 3,505。
- 中介中心性为近似值：network_metrics_t1.csv 采用 300 源点抽样 Brandes，非精确全源计算。
- 扩展边默认关闭：ext_edges（10,457 条）默认不显示；勾选“显示扩展边”并选定朝代后，以虚线显示该朝代与图外的连接。
- 星图坐标为人物编号散列，不含地理与先后含义；星等只表达记录条数，不表达文学评价。界面默认简体显示数据原文（zhconv 字级映射，仅显示层），可切回原文，不改写 data/*.json。
- T3 赋骚联、T4 文章文献作为扩展/托名层单列；集句/步韵列为稀疏列，空值不等于“无此关系”；不编造外部 ID 与坐标。

## 四、版本记录

- v2.1-aurora（本次）：配色精修（夜空/宣纸/朱砂/鎏金与画布星等、关系、朝代色板同步调校）+ 卷间衔接动效（六卷渐变雾带、首屏分段入场与印章落印、同组交错显现、顶栏与书签随夜/昼卷换色、条形生长、Canvas 淡入）。只改 UI 层：data/*.json 数值与口径未改，未增删数据；锁定时间 2026-12-17 21:53:19。
- v2.0-starmap（历史）：推翻 v1.3 瀑布流布局，重做为“一卷诗史星图”：封面星空 → 卷首语 → 卷一星野（47,573 人星图）→ 卷二纪年（朝代/体裁分层）→ 卷三弦歌（300 人网络）→ 卷四诗心（人物卡/四维/时空）→ 卷五校勘（口径）。
- v1.3-masonry（历史，保留脚本 scripts/app_template_v13_masonry.html）：StyleKit masonry-flow 瀑布流 + 古风视觉。
- v1.2-app（历史，保留）：应用层封版归档，41 项门禁 + 原 30 + 新 23 项全部 PASS；MANIFEST.sha256 与 交付说明_v1.2.md 见 output/app/。
