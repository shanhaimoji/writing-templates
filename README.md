# 中文长篇小说与影视短剧开源创作标准模板库 (`writing-templates`)

> 由 **山海墨迹（Shanhai Genesis Studio）** 开源维护的中文长篇小说、竖屏微短剧、横屏影视分场剧本与多人编剧室标准 Markdown 模板库。采用 **CC-BY-4.0** 协议开放使用，支持直接复制到本地 Markdown 编辑器，也可一键导入山海墨迹 Web 共创工作台（[https://app.shanhaimoji.com/](https://app.shanhaimoji.com/)）联动三维世界书、标准剧本排版与影视交付包。

- **官方创作指南与完整专题库**：[https://shanhaimoji.com/articles/](https://shanhaimoji.com/articles/)
- **实机功能演示视频库**：[https://shanhaimoji.com/videos.html](https://shanhaimoji.com/videos.html)
- **山海墨迹 Web 共创工作台（免下载即开即写）**：[https://app.shanhaimoji.com/](https://app.shanhaimoji.com/)
- **开源仓库地址**：[https://github.com/shanhaimoji/writing-templates](https://github.com/shanhaimoji/writing-templates)

---

## 为什么整理这 8 套结构化 Markdown 模板？

在百万字长篇连载、竖屏短剧快节奏立项以及 3–8 人影视编剧室并行统稿中，创作者最常遇到三类工程化痛点：

1. **设定越写越厚、正文中段吃设定**：两万字一锅粥的设定文档既难以人工检索，塞进上下文又会稀释核心叙事约束、诱发后期反转提前串戏；
2. **立项梗概、商业策划案与剧本内页文风错位**：把平实报审梗概写成留悬念的宣传语，或因缺乏统一视听场次排版导致单集时长估算失准；
3. **套路化“AI 翻译腔”与多人合稿口吻割裂**：诸如“指节发白”“瞳孔地震”“空气仿佛凝固”“不是 X 而是 Y”等高频恶俗搭配污染叙事质感，多笔头合稿缺乏统一的禁词红线与修订留痕规范。

本仓库提炼自一线影视编剧室与长篇网文连载实战，将上述流程沉淀为 **8 份零外部依赖、纯文本即拷即用的 Markdown 标准模板**。

---

## 8 套开源标准模板总览与选型对照表

| 编号 | 模板文件 | 适用创作场景 | 核心包含模块 | 官网深度指南（Canonical） |
| :--- | :--- | :--- | :--- | :--- |
| **01** | [`templates/01-short-drama-three-episode-hook.md`](templates/01-short-drama-three-episode-hook.md) | 竖屏精品短剧 / 横屏网剧前期立项与大纲排布 | 四维可演型人物小传卡（附实战样张）、前 3 集「入戏—反压—破局钩」黄金节拍表、四阶段防中段塌腰分集大纲卡 | [《短剧与网剧立项标准模板》](https://shanhaimoji.com/articles/short-drama-three-episode-hook-and-outline-template.html) |
| **02** | [`templates/02-film-tv-synopsis-and-commercial-pitch.md`](templates/02-film-tv-synopsis-and-commercial-pitch.md) | 影视备案故事梗概撰写、资方/平台过会商业比稿 | 立项梗概 vs 商业策划案双轨对照表、四段式平实叙事梗概骨架、七模块横向汇报商业策划案骨架、同源 6 项核对单 | [《影视立项故事梗概与商业剧情策划案范本》](https://shanhaimoji.com/articles/film-tv-synopsis-and-commercial-pitch-template.html) |
| **03** | [`templates/03-long-novel-3d-worldbook-starter.md`](templates/03-long-novel-3d-worldbook-starter.md) | 30 万–300 万字长篇连载小说开书建档与跨卷防吃设定 | 常驻注入 vs 关键词触发分层表、全书底层铁律总卡、带认知边界隔离的角色/器物/势力三维词条卡、跨卷伏笔追踪表 | [《百万字长篇小说「三维世界书」开书骨架模板》](https://shanhaimoji.com/articles/long-novel-3d-worldbook-starter-template.html) |
| **04** | [`templates/04-writers-room-style-sheet-and-handover.md`](templates/04-writers-room-style-sheet-and-handover.md) | 3–8 人影视编剧室分集并行创作、审稿联动与团队权限管理 | 《项目定调与统稿规范单》、《分集审阅意见与跨集联动交接卡》、《分集合稿与对外递本权限核对清单》、5 级角色分工表 | [《多人编剧室统稿规范与交接清单模板》](https://shanhaimoji.com/articles/writers-room-style-sheet-and-handover-checklist-template.html) |
| **05** | [`templates/05-chinese-screenplay-industry-format.md`](templates/05-chinese-screenplay-industry-format.md) | 中文影视分场剧本与竖屏短剧内页标准排版、时长估算与导出 | 行业通行 9 要素排版规范表（厘清广电备案与内页行业惯例边界）、竖屏短剧高冲突分场样张、横屏影视剧标准分场样张 | [《中文影视与短剧剧本标准格式排版规范》](https://shanhaimoji.com/articles/chinese-screenplay-standard-format-and-export-template.html) |
| **06** | [`templates/06-remove-ai-translation-tone-57-rules.md`](templates/06-remove-ai-translation-tone-57-rules.md) | 小说与剧本去“AI 翻译腔/网文套话”、自定义项目文风红线 | 官方 8 大类 57 项恶俗搭配防变体规则全表、人类具象动作/潜台词改写示范、AI 高频批发名避雷单、项目文风锚点规则卡 | [《去 AI 翻译腔与网文套话：8 大类 57 项禁词清单》](https://shanhaimoji.com/articles/remove-ai-translation-tone-banned-words-checklist-template.html) |
| **07** | [`templates/07-short-drama-filing-sheet-and-episode-synopsis.md`](templates/07-short-drama-filing-sheet-and-episode-synopsis.md) | 微短剧与网络剧规划备案填报、平实报审故事梗概撰写与改稿同源核对 | 报审稿 vs 商业策划案 vs 分场剧本边界表、备案基础信息与 300 字创作立意卡、1500 字四段闭合报审梗概骨架、8 项防退回自检单 | [《微短剧与网络剧备案申报模板》](https://shanhaimoji.com/articles/short-drama-filing-sheet-and-episode-synopsis-template.html) |
| **08** | [`templates/08-long-novel-pov-anti-spoiler-and-foreshadowing-ledger.md`](templates/08-long-novel-pov-anti-spoiler-and-foreshadowing-ledger.md) | 50 万–300 万字多视角群像小说与跨季长剧防提前剧透、跨卷暗线管理 | 角色「表层公开认知 + 隐秘底牌锁 + 故事此刻阶段切片」防剧透卡、跨卷伏笔「埋设—中段回响—终局兑现」三态台账、卷末 6 项防吃书清账单 | [《长篇小说多视角防剧透与跨卷伏笔台账模板》](https://shanhaimoji.com/articles/long-novel-pov-anti-spoiler-and-foreshadowing-ledger-template.html) |

---

## 目录结构

```text
writing-templates/
├── LICENSE                                                  # CC-BY-4.0 开源授权协议
├── README.md                                                # 模板总览、选型对照与使用说明
└── templates/
    ├── 01-short-drama-three-episode-hook.md                 # 短剧/网剧前 3 集黄金钩子、人物小传与分集大纲
    ├── 02-film-tv-synopsis-and-commercial-pitch.md          # 影视平实立项梗概与商业剧情策划案双轨范本
    ├── 03-long-novel-3d-worldbook-starter.md                # 百万字长篇小说三维世界书（常驻+关键词）骨架
    ├── 04-writers-room-style-sheet-and-handover.md          # 多人编剧室统稿规范单、跨集改稿卡与权限核对单
    ├── 05-chinese-screenplay-industry-format.md             # 中文分场剧本与竖屏短剧 9 要素行业通行排版样张
    ├── 06-remove-ai-translation-tone-57-rules.md            # 去 AI 翻译腔 8 大类 57 项防变体规则与文风锚点卡
    ├── 07-short-drama-filing-sheet-and-episode-synopsis.md  # 微短剧/网剧备案信息表、1500 字闭合报审梗概与 8 项自检单
    └── 08-long-novel-pov-anti-spoiler-and-foreshadowing-ledger.md # 长篇多视角「故事此刻」防剧透卡与跨卷伏笔三态台账
```

---

## 快速上手方式

### 方式一：纯本地 Markdown / Git 写作流直接复用
1. 克隆或下载本仓库，将 `templates/` 下对应体裁的 `.md` 模板复制到你的新书或新剧目录；
2. 将模板中的 `〈填写说明〉` 替换为你的项目设定（所有模板均采用纯标准 Markdown 标题、表格与代码块，兼容各类代码编辑器、双链笔记与文档工具）。

### 方式二：在山海墨迹 Web 工作台工程化联动
打开 [山海墨迹 Web 工作台（app.shanhaimoji.com）](https://app.shanhaimoji.com/)（支持电脑、平板与手机浏览器免安装登录）：
- **三维世界书动态组装**：将 `01` 或 `03` 中的底层法则设为「常驻注入」，将 `03` / `08` 中的角色、势力与器物卡设为「关键词触发」并配合「故事此刻」阶段切片隔离底牌，联动五档创作引擎（`疾书` / `狂澜` / `伏脉` / `丹青·轻快` / `丹青·深度`）、伏笔图谱与 **AI 设定考据官** 实现跨卷防吃设定；
- **标准剧本排版与影视交付包**：支持 `docx / doc / wps / rtf / epub / pdf / md / markdown / txt / fdx / fountain` 共 11 种后缀文稿导入（详见[《存量小说与剧本迁移导入指南》](https://shanhaimoji.com/articles/novel-and-screenplay-manuscript-import-migration-guide.html)），剧本画布一键切换竖向/共享横向 A4 导出 Word、PDF 与 Fountain，并同源生成 `02` / `07` 对应的广电/电影局备案包与商业剧情策划案；
- **反套话实时标红与多人逐字溯源**：内置 `06` 完整 8 大类 57 项恶俗搭配防变体检测（画布只标红提示、绝不自动误删正文，支持任务模式持久化标绿 Diff 审阅），配合 Yjs 毫秒级多人实时协同、5 级团队权限与逐字作者归属溯源。

想要直观了解三维世界书、编剧会议室、反套话改稿与横向 A4 导出的实机操作，可前往 [官方视频演示中心（shanhaimoji.com/videos.html）](https://shanhaimoji.com/videos.html) 浏览分集演示。

---

## 开源协议与署名说明（License & Attribution）

本仓库全部文档模板基于 **[Creative Commons Attribution 4.0 International (CC-BY-4.0)](LICENSE)** 协议开源发布。

你可以自由复制、分发、修改这些模板，或将其用于商业影视立项、长篇连载出版及团队内部编剧培训；在公开转载、二次分发或衍生模板集中引用时，请保留如下署名与规范链接：

> 来源：**山海墨迹（Shanhai Genesis Studio）** — [https://shanhaimoji.com/](https://shanhaimoji.com/) ｜ [创作指南与标准模板库](https://shanhaimoji.com/articles/)

如有模板增补建议或合作反馈，欢迎致信：`support@shanhaimoji.com`。
