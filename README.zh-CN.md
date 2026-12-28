# 独立卖家的免费工具（Awesome Free Seller Tools）

[English](README.md) | **简体中文** | [Français](README.fr.md) | [Deutsch](README.de.md)

面向独立卖家和跨境电商运营者的免费工具：已核验的免费套餐、硬性限制、具体工作流说明，以及小店铺实际运行时容易踩到的坑。

由 [IndieSellerStack](https://indiesellerstack.com) 整理。本清单聚焦能在 $0 软件预算下覆盖店面或落地页、漏斗与邮件、按需印制、市场数据、分析以及搜索工作的工具。“免费”指软件层 $0，不是总成本 $0——域名、托管、运费、支付手续费、广告和超额费用仍然要花钱。无论你用 Shopify、WooCommerce 还是静态店面，都适用。

## 如何阅读本清单

- 每个条目都标明了对照官方定价或文档核验限制的日期。配额可能变化，使用前请再核对。
- **实操状态明确标注**。“Early testing（早期测试）”表示已开通免费账户，但端到端工作流尚未跑完。“Untested by us（我们未实测）”表示限制仅来自官方文档——没有任何亲手使用声明。没有评分、收入估算或编造的数量。
- `†` 表示联盟链接；单行披露以底部小字呈现。

## 目录

- [自动化与运营](#自动化与运营)
- [店铺、漏斗与邮件](#店铺漏斗与邮件)
- [按需印制](#按需印制)
- [产品与市场数据](#产品与市场数据)
- [分析与搜索表现](#分析与搜索表现)
- [SEO 与关键词研究](#seo-与关键词研究)
- [免费基础设施与后台](#免费基础设施与后台)
- [参与贡献](#参与贡献)
- [许可证](#许可证)

## 自动化与运营

### Make †

**功能：** 覆盖 3,500+ 应用的可视化无代码自动化。常见卖家流程：新订单 → Google Sheets、放弃结账 → 邮件、表单提交 → CRM/通知。

**免费套餐与硬性限制（核验日期 2026-12-26）：** $0：1,000 credits/月（1 次标准模块操作 = 1 credit；部分 AI 模块消耗更多），最多 2 个活跃场景，计划任务最短间隔 15 分钟，单次场景最长运行 5 分钟，单文件最大 5 MB，数据传输 512 MB，执行日志保留 7 天，不包含 Make API 访问权限。官方 [定价](https://www.make.com/en/pricing) · [credits 指南](https://help.make.com/credits-and-operations)。

**适用 / 跳过：** 适合低流量下 1–2 个简单的定时或触发式流程。如果你需要低于 15 分钟的轮询、超过 2 个活跃场景、API 访问，或在免费版上跑复杂循环，请跳过——自托管 n8n 或付费套餐更合适。

**工作流说明：** 从一个触发器开始（新订单，或定时“搜索行”），紧接着加入 Router 过滤掉缺少 SKU 或收货国家的记录，再把干净的行追加到 Google Sheets。每个任务只保留一个场景，并显式映射字段。

**坑：** Credits 按模块运行次数计费，而不是按场景计费：一个 6 模块流程每 15 分钟运行一次，就是每天 576 次模块运行，因此 1,000 credits 撑不到 2 天。15 分钟的最短间隔也意味着免费版无法做时间敏感的订单提醒。

**实操：** Early testing（早期测试）——2026 年 12 月已开通免费账户；端到端卖家流程仍在进行中（[早期发现](https://indiesellerstack.com/reviews/make/)）。

**链接：** [官方定价](https://www.make.com/en/pricing) · [Credits 指南](https://help.make.com/credits-and-operations) · [联盟短链](https://go.indiesellerstack.com/make?src=github-zh)†

### n8n（自托管，非联盟）

**功能：** 自托管工作流自动化，支持可视化节点、代码节点、webhook、cron 触发器以及 HTTP/数据库集成。

**免费套餐与硬性限制（核验日期 2026-12-26）：** 免费 Community Edition，自托管，没有厂商执行配额——你需要承担服务器和维护时间成本。Sustainable Use License 允许内部业务、个人或非商业用途免费使用；不允许转售 n8n，或把 n8n 作为托管服务提供给他人。Community Edition 不包含 SSO、environments、external secrets、external binary storage、log streaming、multi-main mode、team projects 和 Git version control（queue mode 包含在内）。官方 [定价](https://n8n.io/pricing/) · [许可证](https://docs.n8n.io/sustainable-use-license/) · [Community 功能](https://docs.n8n.io/deploy/host-n8n/community-edition-features)。

**适用 / 跳过：** 适合需要超过 2 个工作流、1 分钟级调度或自定义 HTTP 逻辑，且自己能维护 VPS 的技术型卖家。如果你想要托管服务、需要 SSO/团队共享，或者无法承担升级、备份和 webhook 安全，请跳过。

**工作流说明：** 把 n8n 放在 HTTPS 反向代理后面，持久化到 Postgres（小规模可用 SQLite），备份加密密钥和工作流导出文件，凭据放在 n8n 的 credential store 里，不要硬编码到请求头。每个 webhook/cron 触发器都配置错误工作流和重试设置。

**坑：** “免费”把成本转移到了运维：升级、备份、TLS 和告警都得自己负责。许可证禁止把 n8n 作为托管服务提供，而 Community 缺少的功能（SSO、external secrets、log streaming）一旦涉及团队或合规审查就会成为阻碍。

**实操：** Untested by us（我们未实测）——2026-12-26 已核验官方定价、许可证和文档。

**链接：** [官方定价](https://n8n.io/pricing/) · [Community 功能](https://docs.n8n.io/deploy/host-n8n/community-edition-features) · [许可证](https://docs.n8n.io/sustainable-use-license/)

### Order Check（非联盟）

**功能：** 在浏览器中按订单号和 SKU 对比订单表与发货表，汇总分批发货的数量，标出缺失记录和数量差异。

**免费套餐与硬性限制（核验日期 2026-12-27）：** 免注册使用。两侧各导入一份 UTF-8 CSV 或 TSV，每份最多 5 MB、25,000 行数据、150 列。数量须为 0 到 999,999,999 的整数。

**适用 / 跳过：** 适合逐批核对仓库导出表。需要实时同步店铺或自动去重时可跳过。

**工作流说明：** 将订单号按文本导入，保留开头的零。选择「待核对」，再点「行号」查找原始记录。

**坑：** 两行完全相同的发货记录，每行两件，工具会合计为四件。删行前先对照装箱单，确认是否确实分两次发货。

**实操：** Live use，由工具开发者用虚构文件实测。两表合计各八件，订单 `001` 少发一件，订单 `1` 多发一件。

**链接：** [导入限制](https://github.com/Lz020316/order-check#compare-your-own-files) · [40 件示例](https://lz020316.github.io/order-check/#sample)

## 店铺、漏斗与邮件

### Systeme.io †

**功能：** 集落地页、邮件营销、自动化规则、结账、博客和课程于一体的漏斗搭建工具。

**免费套餐与硬性限制（核验日期 2026-12-26）：** 永久 $0，无需信用卡：最多 2,000 个联系人、3 个销售漏斗、1 条自动化规则、1 个邮件活动、1 个自定义域名、1 个博客、1 门课程、1 个联盟计划、500 名学员、邮件发送不限量、平台交易手续费 0%。官方 [定价](https://systeme.io/pricing)。Startup 为 $17/月，含 5,000 个联系人、10 个漏斗和 5 门课程。

**适用 / 跳过：** 适合独立卖家验证一个引流磁铁或产品漏斗，配合简单的跟进序列。如果你需要多条同时运行的自动化规则或邮件活动、超过 3 个漏斗，或不想升级就要超过 2,000 个联系人，请跳过。

**工作流说明：** 用 1 个漏斗承接引流磁铁，用 1 条自动化规则给联系人打标签并发送交付邮件。绑定自定义域名，完成域名/DNS 验证，并在导入名单前先发送种子测试邮件。

**坑：** 这些限制是硬上限，不是软提醒：1 条自动化规则、1 个邮件活动、1 个自定义域名、3 个漏斗。“不限量邮件”是发送上限，不是收件箱保证——未认证域名和脏名单依然会损害送达率。

**实操：** Early testing（早期测试）——2026 年 12 月已开通免费账户；漏斗/邮件序列仍在进行中（[早期发现](https://indiesellerstack.com/reviews/systeme-io/)）。

**链接：** [官方定价](https://systeme.io/pricing) · [联盟短链](https://go.indiesellerstack.com/systeme-io?src=github-zh)†

### Astro + Cloudflare Pages（非联盟）

**功能：** 静态优先的站点生成器（Astro）加上 Git 驱动的静态托管（Cloudflare Pages），适合落地页、博客、文档以及商品目录/SEO 页面。

**免费套餐与硬性限制（核验日期 2026-12-26）：** Astro 采用 MIT 许可证，免费（[许可证](https://github.com/withastro/astro/blob/main/LICENSE)）。Cloudflare Pages 免费版：站点、席位、静态请求和带宽均不限量；每账户每月 500 次构建（1 个并发构建，超时 20 分钟），每站点 20,000 个文件，单文件最大 25 MiB，每项目 100 个自定义域名。静态资源请求免费且不限量；Pages Functions 计入 Workers Free（100,000 请求/天，10 ms CPU）。官方 [限制](https://developers.cloudflare.com/pages/platform/limits/) · [Functions 定价](https://developers.cloudflare.com/pages/functions/pricing/)。

**适用 / 跳过：** 适合想要快速静态 SEO 页面和 Git 部署的技术型卖家。如果你需要可视化点击编辑、站点超过 20,000 个文件，或单个资源超过 25 MiB（把大媒体放到 R2 或图床），请跳过。

**工作流说明：** 连接仓库，构建命令用 `npm run build`，输出目录用 `dist`；绑定自定义域名；用 `_headers` 做静态缓存；批量提交内容以控制在 500 次构建/月以内；图片保持在 25 MiB 以下。

**坑：** 500 次构建/月和 1 个并发构建是整个账户共享的，所以“每次 push 都构建”很快会耗尽配额。静态请求不限量，但 Pages Functions 受 Workers Free 的 10 万/天和 10 ms CPU 限制约束。

**实操：** Untested by us（我们未实测）——2026-12-26 已核验官方文档和许可证。

**链接：** [Astro 许可证](https://github.com/withastro/astro/blob/main/LICENSE) · [Pages 限制](https://developers.cloudflare.com/pages/platform/limits/) · [Pages Functions 定价](https://developers.cloudflare.com/pages/functions/pricing/)

## 按需印制

### Printful †

**功能：** 按需印制生产与履约，提供店铺集成、Design Maker 和 mockup 生成器。

**免费套餐与硬性限制（核验日期 2026-12-26）：** $0/月，创建产品和连接店铺不收取月费；你按订单支付产品基础成本和履约/运费。免费套餐包含 635 种定制产品、带自动质检的自有生产、不限店铺数量、10 个 Quick Stores、免费 Design Maker 和 Mockup Generator，以及 20+ 电商平台/市场集成。Growth 为 $24.99/月，年销售额达到 $12K 时免费，产品价格最高优惠 33%。官方 [定价](https://www.printful.com/pricing)。

**适用 / 跳过：** 适合想在没有库存、没有月度平台费的情况下测试 POD 的小目录卖家。如果你需要不升级套餐就能拿到批量低价，或你的主要市场需要先验证样品印刷/配送，请跳过。

**工作流说明：** 发布前按 SKU 计算利润：零售价 − 产品基础成本 − 到目的地的运费 − 支付手续费 − 税费。先连接一个店铺，同步变体，再用免费的 Mockup Generator 制作商品图。

**坑：** 账户免费，订单不免费。基础成本加运费可能吃掉低价商品的利润，而且免费套餐不包含 Growth 的产品折扣。“不限店铺”与 10 个 Quick Stores 上限是两回事——放量前先下样品单。

**实操：** Early testing（早期测试）——2026 年 12 月已开通免费账户；样品订单和真实到手利润仍在进行中（[早期发现](https://indiesellerstack.com/reviews/printful/)）。

**链接：** [官方定价](https://www.printful.com/pricing) · [联盟短链](https://go.indiesellerstack.com/printful?src=github-zh)†

## 产品与市场数据

### Monid †

**功能：** 面向 AI agent 的按量计费数据 API 层（支持 MCP、Skill、CLI 或 REST），提供社交数据（Reddit、TikTok、YouTube）、人物/LinkedIn 搜索以及其他数据源端点。

**免费套餐与硬性限制（核验日期 2026-12-26）：** 新账户赠送 $1 免费额度。Free Social API：50 次/小时、200 次/天，覆盖 Reddit/TikTok/YouTube（UTC 00:00 重置）。Free People API：每端点 30 次免费调用/天，最多 600 人；失败调用不扣费。所有免费工具合计每天上限 300 次调用。付费端点按调用或按结果即用即付——无订阅或企业合同。官方 [定价文档](https://docs.monid.ai/guide/pricing.html) · [Free Social API](https://monid.ai/lp/free-social-api) · [Free People API](https://monid.ai/lp/free-people-api)。

**适用 / 跳过：** 适合预算有限的开发者或 AI agent 工作流做轻量社交研究、评论抓取或潜在客户名单构建。如果你需要仪表盘、固定不限量的月付套餐，或可预测的大规模抓取，请跳过。

**工作流说明：** 运行前先用 `monid discover` 和 `monid inspect` 查看每个端点的价格；从 `/free/...` 端点开始，限制每次调用返回的条数，把 API key 放在环境变量里。记录每次运行响应里返回的实际 `cost`，避免预算悄悄超支。

**坑：** “无订阅”不等于“免费”：$1 额度会随着付费端点运行而耗尽，而且不同端点计价方式不同（按调用 vs 按结果）。免费调用在小时/每日上限处停止，而 agent 的重试循环可能在无人看管时花掉额度。

**实操：** Untested by us（我们未实测）——2026-12-26 已核验官方定价和免费端点页面。

**链接：** [定价文档](https://docs.monid.ai/guide/pricing.html) · [Free Social API](https://monid.ai/lp/free-social-api) · [Free People API](https://monid.ai/lp/free-people-api) · [联盟短链](https://go.indiesellerstack.com/monid?src=github-zh)†

## 分析与搜索表现

### Microsoft Clarity（非联盟）

**功能：** 免费的热力图、会话录制和仪表盘指标；Data Export API 可把聚合后的实时洞察拉入你自己的脚本。

**免费套餐与硬性限制（核验日期 2026-12-26）：** 永久免费，产品本身不限流量。Data Export API：每项目每天 10 次请求；数据仅限过去 1–3 天（最近 24/48/72 小时）；单次请求最多 3 个维度；每次响应最多 1,000 行且不可分页；UTC 时间戳；超出每日限制返回 429。官方 [Clarity](https://clarity.microsoft.com/) · [Data Export API 文档](https://learn.microsoft.com/en-us/clarity/setup-and-installation/clarity-data-export-api)。

**适用 / 跳过：** 适合快速检查漏斗/UX 以及每日小规模指标快照。如果你需要历史回填、高频监控，或通过 API 导出逐会话明细，请跳过。

**工作流说明：** 每天固定 UTC 时间调度一次窄查询，把 JSON 存到 Google Sheets 或数据库，只保留真正要画图的维度（最多 3 个）。更早的数据和深度回放用仪表盘。

**坑：** 我们实践里踩到了 1–3 天窗口：漏掉一次每日拉取，或需要上个月的数据，API 就取不回来。每天 10 次上限和不可分页的 1,000 行限制，迫使查询必须窄且定时——重试循环只会白耗配额。

**实操：** Live use（实际使用）——1–3 天 API 限制就是我们自己运行时踩到的坑。

**链接：** [Clarity](https://clarity.microsoft.com/) · [Data Export API 文档](https://learn.microsoft.com/en-us/clarity/setup-and-installation/clarity-data-export-api)

### Google Analytics 4（非联盟）

**功能：** 免费的网站/应用分析，支持事件和电商报表，以及 Data API 和 BigQuery 导出。

**免费套餐与硬性限制（核验日期 2026-12-26）：** 标准版 GA4 免费。Data API v1（标准属性）：每属性每天 200,000 core tokens、每属性每小时 40,000 tokens、每项目每属性每小时 14,000 tokens、10 个并发请求；每日配额在太平洋时间午夜重置。数据保留：用户级和事件数据 2 或 14 个月（Large/XL 属性限 2 个月）。采集限制：每个事件 25 个事件参数、25 个用户属性、50 个事件级自定义维度和 50 个自定义指标、10 个商品级自定义维度、30 个关键事件。Explore 抽样：每次查询 1000 万事件；标准版不提供未抽样探索。BigQuery 每日导出：每天 100 万事件；流式导出：不限量（BigQuery 存储/查询单独计费）。官方 [Analytics](https://marketingplatform.google.com/about/analytics/) · [功能限制](https://support.google.com/analytics/answer/11202874?hl=en) · [Data API 配额](https://developers.google.com/analytics/devguides/reporting/data/v1/quotas) · [数据保留](https://support.google.com/analytics/answer/7667196?hl=en)。

**适用 / 跳过：** 适合需要 $0 分析基线、带电商事件并与 Google Ads/Search Console 打通的店铺。如果你需要超过 14 个月的用户级保留、未抽样的大规模探索，或把长期原始事件存在 GA 本身，请跳过。

**工作流说明：** 定义小规模事件分类（purchase、view_item、add_to_cart、begin_checkout），带上 `value`、`currency` 和 `items`；保持在 25 个事件参数以内；用 DebugView 验证。需要超过 14 个月的数据时加 BigQuery 导出。

**坑：** 标准版保留期到 14 个月为止，Explore 每次查询上限 1000 万事件，且不提供未抽样探索。每天 20 万 token 配额在宽日期范围和高基数字过滤下消耗更快——定期报表要缓存或预聚合。

**实操：** Untested by us（我们未实测）——2026-12-26 已核验官方文档和限制。

**链接：** [Analytics](https://marketingplatform.google.com/about/analytics/) · [功能限制](https://support.google.com/analytics/answer/11202874?hl=en) · [Data API 配额](https://developers.google.com/analytics/devguides/reporting/data/v1/quotas)

### Google Search Console（非联盟）

**功能：** Google 搜索表现数据（查询、页面、国家、设备）、索引报告、站点地图和 URL 检查。

**免费套餐与硬性限制（核验日期 2026-12-26）：** 免费。Search Analytics API：每站点和每用户 1,200 QPM；项目级 30,000,000 QPD 和 40,000 QPM。URL Inspection API：每站点 2,000 QPD 和 600 QPM；项目级 10,000,000 QPD 和 15,000 QPM。其他资源：每用户 20 QPS / 200 QPM，每项目 100,000,000 QPD。数据保留 16 个月；超出负载配额需要等待 15 分钟或简化查询。官方 [表现报告](https://support.google.com/webmasters/answer/7576553?hl=en) · [API 限制](https://developers.google.com/webmaster-tools/limits) · [16 个月说明](https://support.google.com/analytics/answer/10737381?hl=en)。

**适用 / 跳过：** 适合每个有公开站点的店铺——它是唯一能提供实际带来展示的 Google 查询和页面的第一方来源。如果你要做搜索量调研或实时告警，请跳过；它展示的是你自己的查询数据，不是市场规模。

**工作流说明：** 用 DNS TXT 记录验证 Domain 属性，提交站点地图，并按需要的 date、query、page、country 和 device 维度，把 Search Analytics 按日分批导出到 Sheets/BigQuery。query+page 拉取要保持窄范围，避免触发负载配额。

**坑：** 16 个月历史比多数卖家以为的要短——想要更长历史就每天导出快照。跨很多天的宽 `query` + `page` 拉取可能触发负载配额，而且所有数据都有延迟，不是实时的。

**实操：** Untested by us（我们未实测）——2026-12-26 已核验官方文档和 API 限制。

**链接：** [表现报告指南](https://support.google.com/webmasters/answer/7576553?hl=en) · [API 限制](https://developers.google.com/webmaster-tools/limits)

## SEO 与关键词研究

### Google Keyword Planner（非联盟）

**功能：** Google Ads 内的关键词灵感、月搜索量估算和出价/竞争预测。

**免费套餐与硬性限制（核验日期 2026-12-26）：** Google Ads 内置的无成本工具。需要完成 Google Ads 账户设置并填写账单信息；不要求有活跃广告系列或广告花费。没有活跃花费的账户通常看到较宽的搜索量区间；运行广告系列后可解锁更详细的月度估算。预测每日刷新，基于近 7–10 天数据并做季节性调整。官方 [Keyword Planner 页面](https://business.google.com/us/ad-tools/keyword-planner/) · [帮助指南](https://support.google.com/google-ads/answer/7337243?hl=en)。

**适用 / 跳过：** 适合早期需求检查、商品标题灵感和博客关键词头脑风暴。如果你需要精确的细分搜索量、批量程序化访问，或从零花费账户做季节性预测，请跳过。

**工作流说明：** 输入 2–3 个种子词加你的产品页 URL，筛选目标国家/语言，记录有潜力的长尾词。写页面前用 Google Trends 和自家 Search Console 展示量交叉核对方向性搜索量。

**坑：** 没有活跃花费时，搜索量是宽泛区间——可用于判断方向，不能用来算收入。账户设置会要求账单信息，尽管并不要求花费；基于近 7–10 天的预测在季节性商品上可能误导。

**实操：** Untested by us（我们未实测）——2026-12-26 已核验官方 Google Ads 页面。

**链接：** [Keyword Planner](https://business.google.com/us/ad-tools/keyword-planner/) · [如何使用 Keyword Planner](https://support.google.com/google-ads/answer/7337243?hl=en)

### Google Trends（非联盟）

**功能：** 按地区随时间变化的相对搜索热度，以及相关查询和上升查询。

**免费套餐与硬性限制（核验日期 2026-12-26）：** 免费网页界面。最多同时比较 8 组词、每组最多 50 个词。数值是基于 Google 搜索样本归一化的 0–100 指数——不是绝对搜索量。免费界面没有普遍可用的公共 API；请按手动导出 CSV 来规划。官方 [Trends 帮助](https://support.google.com/trends/answer/4365533?hl=en) · [比较帮助](https://support.google.com/trends/answer/4359550?hl=en)。

**适用 / 跳过：** 适合季节性和跨市场两三个产品词的对比。如果你需要精确搜索量，或不想自己搭导出器就要自动报表，请跳过。

**工作流说明：** 在目标国家用 5 年窗口把主词与一个替代品词、一个品类词对比；打开“Rising（上升）”查询找内容选题；每月导出 CSV，并与 Keyword Planner 区间合并看。

**坑：** 0–100 指数相对于所选词、地区和时间窗口，所以一次比较里的“100”不等于另一次比较里的“100”。不同筛选条件的数字不能直接比较，低搜索量词可能显示“not enough data”。

**实操：** Untested by us（我们未实测）——2026-12-26 已核验官方 Trends 帮助。

**链接：** [Trends 常见问题](https://support.google.com/trends/answer/4365533?hl=en) · [比较词条](https://support.google.com/trends/answer/4359550?hl=en)

### Ahrefs Webmaster Tools（非联盟）

**功能：** 免费站点审计、Site Explorer 和 Web Analytics，针对你以站长身份验证的网站。

**免费套餐与硬性限制（核验日期 2026-12-26）：** 对不限数量的已验证网站免费：Site Audit 每验证项目每月 5,000 crawl credits（仅 200 状态 HTML 页面消耗 credits）；Site Explorer 一次最多显示 1,000 条反链和 1,000 个关键词；Web Analytics 每项目最多 100 万事件；AI Content Helper 每月 1 篇免费文档。官方 [Ahrefs Webmaster Tools](https://ahrefs.com/webmaster-tools)。

**适用 / 跳过：** 适合自有站点的技术 SEO 检查和反链监控。如果你需要大规模竞品研究、完整反链导出，或每次都超过 1,000 行，请跳过。

**工作流说明：** 一次验证站点后每月跑 Site Audit，导出高影响问题（失效链接、缺失 meta、重定向链），把修复清单放在 GitHub Issues 或 Obsidian。用 Site Explorer 看已验证站点里“有反链但流量弱”的页面。

**坑：** 每月 5,000 crawl credits 只覆盖 200 状态 HTML 页面，所以大站需要分栏目跨几个月审计。Site Explorer 一次最多看 1,000 条反链/关键词——不是完整数据导出。

**实操：** Untested by us（我们未实测）——2026-12-26 已核验官方页面。

**链接：** [Ahrefs Webmaster Tools](https://ahrefs.com/webmaster-tools)

### Ahrefs Free Keyword Generator（非联盟）

**功能：** 面向 Google、Bing、YouTube 和 Amazon 的免费关键词灵感生成器，带月搜索量估算。

**免费套餐与硬性限制（核验日期 2026-12-26）：** 免费网页工具；官方页面宣传每次查询“100+ keyword ideas”，提供本地和全球月搜索量估算及 SEO 指标。支持 Google、Bing、YouTube 和 Amazon，并可选择地区。该工具没有免费 API；页面未公布每日查询上限。官方 [Free Keyword Generator](https://ahrefs.com/keyword-generator)。

**适用 / 跳过：** 适合快速扩展产品页、博客文章和 Amazon/YouTube 标题的关键词词库。如果你需要穷尽式关键词数据库、排名跟踪或自动化拉取，请跳过。

**工作流说明：** 用 3–5 个种子词、选定目标地区运行，记下相关长尾词，然后在定内容前用 Keyword Planner 区间和 Search Console 展示量交叉核对搜索量与意图。

**坑：** 100+ 个词只是前部切片，不是全部关键词；第三方搜索量估算不会和 Google Keyword Planner 或你的 Search Console 数据一致。不要只靠一个工具的数字做内容计划。

**实操：** Untested by us（我们未实测）——2026-12-26 已核验官方页面。

**链接：** [Free Keyword Generator](https://ahrefs.com/keyword-generator)

## 免费基础设施与后台

### Cloudflare — DNS、CDN、SSL、DDoS（非联盟）

**功能：** DNS 托管、CDN 缓存、Universal SSL、不限量 DDoS 防护，以及面向域名的免费托管规则集。

**免费套餐与硬性限制（核验日期 2026-12-26）：** $0 套餐：快速 DNS、CDN、Universal SSL、不限量 DDoS 防护和免费托管规则集。Cloudflare 将 Free 定位为个人或业余项目，不适用于 business-critical 场景；Free 不包含无损图片优化。官方 [套餐](https://www.cloudflare.com/plans/)。

**适用 / 跳过：** 适合任何不想付月费就获得 DNS/CDN/SSL 的小店。如果你需要面向 business-critical 流量的合同 SLA，或在免费版就要内置图片优化，请跳过。

**工作流说明：** 把域名服务器委派给 Cloudflare，代理店铺的 A/CNAME 记录，源站证书有效后把 SSL/TLS 设为 Full (strict)，启用免费托管规则集，用 `curl -I`（看 `cf-cache-status`）验证响应。购物车、结账和账户路径要排除在 HTML 缓存之外。

**坑：** Free 定位为 non-business-critical 项目。激进的 HTML 缓存可能返回过期价格或库存，所以动态路径不要缓存，目录变更后要清理缓存；把 DNS 迁到 Cloudflare 也意味着记录存放在那里——记录下来便于回滚。

**实操：** Untested by us（我们未实测）——2026-12-26 已核验官方套餐页面。

**链接：** [Cloudflare 套餐](https://www.cloudflare.com/plans/)

### Cloudflare Workers（非联盟）

**功能：** 用于重定向、鉴权检查、webhook 转换和小型 API 的边缘函数。

**免费套餐与硬性限制（核验日期 2026-12-26）：** Workers Free：所有 Worker 脚本合计每天 100,000 请求（UTC+0），每请求 10 ms CPU 时间，128 MB 内存，每请求 50 个子请求，6 个同时出站连接，64 个环境变量（5 KB），100 个 Worker，5 个 Cron Trigger，每个 Worker 版本 20,000 个静态资源文件，单个资源 25 MiB。KV Free：每天 100,000 次读、1,000 次写/删/列、1 GB 存储。官方 [限制](https://developers.cloudflare.com/workers/platform/limits/) · [定价](https://www.cloudflare.com/plans/developer-platform/)。

**适用 / 跳过：** 适合轻量边缘重定向、小型 webhook 接收器、鉴权门和每日 cron 任务。CPU 密集型工作（图片/PDF 生成、大解析）、每天超过 10 万请求，或免费版需要持久任务队列的场景请跳过。

**工作流说明：** 用 `wrangler dev` 本地测试，用 `wrangler secret put` 存密钥（不要写在明文变量里），每日任务用 Cron Triggers，用 Cache API 缓存响应以控制在 10 万/天以内。留意 CPU 时间——10 ms 对大型 JSON、正则或签名计算很紧。

**坑：** 10 ms CPU/请求是硬上限，且每天 10 万请求是整个账号所有 Worker 脚本共享的。50 个子请求和 6 个同时连接限制了扇出；KV 每天 1,000 次写让它只能当缓存，不能当订单数据库。

**实操：** Untested by us（我们未实测）——2026-12-26 已核验官方限制和定价。

**链接：** [Workers 限制](https://developers.cloudflare.com/workers/platform/limits/) · [Workers 定价](https://www.cloudflare.com/plans/developer-platform/)

### Cloudflare Email Routing（非联盟）

**功能：** 把域名上的来信路由到已验证的目标邮箱，或交给 Worker 解析。

**免费套餐与硬性限制（核验日期 2026-12-26）：** Workers Free 和 Paid 均免费：可把来信转发到目标地址，或交给 Workers 处理。在 Workers Free 上，Email Sending beta 只能发送到账户内已验证的目标地址；发送给其他收件人需要 Workers Paid。官方 [Email Routing 文档](https://developers.cloudflare.com/email-routing/)。

**适用 / 跳过：** 适合 support@/orders@ 转发、来信解析和内部告警。如果你要在 Workers Free 上做面向客户的事务邮件（订单确认、登录重置），请跳过——改用专门的邮件服务商。

**工作流说明：** 把域名接入 Cloudflare，启用 Email Routing，添加并验证目标地址，再创建自定义地址规则。要把来信交给 Worker 解析，需在 DNS 里验证 SPF/DKIM/DMARC，并从外部邮箱发测试邮件。

**坑：** 它是转发器/来信处理器，不是邮箱，也不是群发工具。Workers Free 的 Email Sending 限制（只能发已验证目标）会拦住想用它发订单确认的团队。

**实操：** Untested by us（我们未实测）——2026-12-26 已核验官方文档。

**链接：** [Email Routing 文档](https://developers.cloudflare.com/email-routing/)

### GitHub（非联盟）

**功能：** Git 仓库托管、Issues/Projects、Dependabot 和 Actions CI/CD。

**免费套餐与硬性限制（核验日期 2026-12-26）：** $0：不限量公开和私有仓库、Dependabot 安全与版本更新、每月 2,000 分钟 CI/CD（公开仓库免费）、500 MB Packages 存储、Issues 和 Projects、社区支持。官方 [定价](https://github.com/pricing)。

**适用 / 跳过：** 适合店铺代码、文档、issue 跟踪和小型 CI 流水线。如果你需要 SSO、企业合规，或私有仓库每月超过 2,000 分钟的密集 CI，请跳过。

**工作流说明：** 每个店铺一个仓库，保护默认分支，在 pull request 上跑 lint/build，只从已合并的 `main` 部署。把 `.env*` 加进 `.gitignore`，启用 Dependabot，任何曾进入公开仓库历史的密钥都要轮换。

**坑：** 每月 2,000 分钟 Actions 适用于私有仓库（公开仓库免费），所以为了省分钟把私有店铺代码公开会造成数据泄露。500 MB Packages 存储是账户级的，大构件很快会占满。

**实操：** Untested by us（我们未实测）——2026-12-26 已核验官方定价。

**链接：** [GitHub 定价](https://github.com/pricing)

### Obsidian（非联盟）

**功能：** 本地优先的 Markdown 笔记与知识库，用于 SOP、供应商笔记、产品调研和草稿。

**免费套餐与硬性限制（核验日期 2026-12-26）：** 免费且不限功能；无需注册。可选付费附加项：Sync 年付 $4/用户/月起（月付 $5），Publish 年付 $8/站点/月起（月付 $10），Commercial 许可证 $50/用户/年（官方 FAQ 说非强制，鼓励组织购买），Catalyst $25 一次性。官方 [定价](https://obsidian.md/pricing)。

**适用 / 跳过：** 适合个人 SOP 知识库、供应商/产品调研和应保存在本地磁盘的内容草稿。如果你需要内置实时多人协作或集中管理，又不想加付费 Sync 或自托管 Git，请跳过。

**工作流说明：** 用一个 vault，建 `Products/`、`Suppliers/`、`SOPs/`、`Drafts/` 文件夹和每日笔记模板；把 vault 放进 Git（或 Syncthing）做版本化备份；不要在纯 Markdown 里存凭据或 API key。

**坑：** 免费版不含跨设备同步和网页发布——这些是付费附加项。用 iCloud/Dropbox 同步会产生冲突文件；选一条同步路径（Obsidian Sync 或 Git），把 `.obsidian/workspace*.json` 排除在版本控制之外。

**实操：** Untested by us（我们未实测）——2026-12-26 已核验官方定价。

**链接：** [Obsidian 定价](https://obsidian.md/pricing)

### Bitwarden（非联盟）

**功能：** 开源凭据管理器，提供浏览器、移动端和桌面端应用。

**免费套餐与硬性限制（核验日期 2026-12-26）：** 永久免费：不限设备和不限已保存登录凭据、浏览器/移动端/桌面端应用、凭据生成器、加密导出、passkey 管理、与另一位用户免费共享，以及 Bitwarden Send。每个账户都包含开源安全、零知识加密、两步登录和防钓鱼保护。Teams 年付 $4/用户/月，提供组织共享功能。官方 [定价](https://bitwarden.com/pricing/)。

**适用 / 跳过：** 适合独立卖家或两人团队保存店铺、供应商和域名登录信息。如果你需要多个共享集合、集中管理、SSO 或事件日志，请跳过——Free 只允许与另一位用户共享。

**工作流说明：** 给 Bitwarden 账号本身开启 2FA，离线保存恢复码，把条目整理到 `Stores/`、`Suppliers/` 和 `Domains/` 文件夹，用 Bitwarden Send 给外包人员做一次性凭据交付。能放环境变量的 API key 尽量放环境变量。

**坑：** 免费共享只到另一位用户为止；团队角色、SSO 和事件日志需要付费套餐。凭据管理器只保护你放进去的内容——不要复用主密码，并离线保留恢复码以防失去访问权。

**实操：** Untested by us（我们未实测）——2026-12-26 已核验官方定价。

**链接：** [Bitwarden 定价](https://bitwarden.com/pricing/)

## 参与贡献

欢迎建议。开 pull request 前请先读 [CONTRIBUTING.md](CONTRIBUTING.md)——每个条目都需要官方来源 URL、`checked YYYY-MM-DD` 日期、精确限制、具体工作流说明、坑，以及诚实的实操状态。

保持清单低广告且以非联盟工具为主。不要付费位、不要佣金比例细节、不要原始联盟 URL、不要编造的搜索量或评分。

## 许可证

清单元文本以 [MIT 许可证](LICENSE) 发布。产品名称、标识和链接页面归各自所有者所有。

<sub>† 联盟链接：标注 † 的四个条目使用带 `src=github-zh` 的 `go.indiesellerstack.com` 短链；我们可能因此获得佣金，但不增加你的费用。本清单大多数工具为非联盟。<a href="https://indiesellerstack.com/disclosure/">完整披露</a>。</sub>
