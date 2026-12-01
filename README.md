# 企业客户画像洞察

[企业客户画像洞察 MCP](https://www.handaas.com/) 提供企业身份核验、基础画像和多板块专题查询。服务只负责按产品取数；名单、计划、进度、结果与报告由客户端 Skill 或任务系统管理。

## 主要功能

- 核验企业全称、统一社会信用代码，按关键词查找待复核候选
- 查询工商照面、企业标签、企业指标、国标行业、产品标签和企业简介
- 覆盖工厂、渠道、招投标、建筑、外贸、餐饮、电商、知识产权、组织、规模用工、经营变化、上市、投资、推广、官网、法律风险和商标等专题
- 按业务记录 ID 查询建筑项目合同与餐饮品牌门店分布

共 **44 个工具对应 44 个数据产品**（基础、身份核验及补充类 7 项，专题 37 项）。每次调用查单个固定产品的一页，不自动翻页或重试，不接收整份客户名单，不保存计划、运行状态或查询结果。

## 使用场景

1. **存量客户画像**：核验名单主体、去重并补齐工商、规模、行业等基础字段。
2. **专题补查**：按已确认范围查询工厂、渠道、招投标、外贸、知识产权、商标、法律风险等板块。
3. **客群与相似度分析的前置取数**：为客户端 Skill 的逐企业务识别、相似度比较和客群建模提供单产品证据。
4. **证据复核**：按工具返回的原始字段、零值和缺失状态核对结论，不把未返回当零。
5. **多环境接入**：本地 STDIO、自建 Streamable HTTP，或经 TLS 反向代理的远程实例。

## 环境要求

- Python 3.10+
- 依赖包：`mcp>=1.26,<2`、`python-dotenv`、`httpx`、`uvicorn`，具体版本范围见 [requirements.txt](requirements.txt)
- 直接查询无需安装配套 Skill，也无需配置产品目录或数据库

## 本地快速启动

### 1. 克隆项目

GitHub（公开仓库）：

```bash
git clone https://github.com/handaas/customer-cohort-profile-mcp-server.git
cd customer-cohort-profile-mcp-server
```

也可从 [Gitee 公开镜像](https://gitee.com/handaas/customer-cohort-profile-mcp-server) 克隆。已在 HandaaS 工作区时，直接进入已有的服务目录即可。

### 2. 创建虚拟环境&安装依赖

```bash
python3 -m venv mcp_env
source mcp_env/bin/activate
python -m pip install -r requirements.txt
```

### 3. 环境配置

首次配置时复制模板（已有 `.env` 不覆盖）：

```bash
test -e .env || cp .env.example .env
```

在 `.env` 中填写自己的旷湖对接器凭据：`INTEGRATOR_ID`、`SECRET_ID`、`SECRET_KEY`，并为对接器开通要查询的数据产品。STDIO 只需填写 [`.env.example`](.env.example) 中的这三项，可直接跳到 [STDIO 版安装部署](#stdio-版安装部署)。

注意：上述旷湖凭据需在 [HandaaS 平台](https://www.handaas.com/) 开通对应服务后获取；HTTP 访问令牌由部署方自行生成并保管。不要把凭据提交到仓库、URL、日志或共享客户端配置。

旷湖凭据只从本项目的 `.env` 或进程环境读取，同名进程环境变量优先。启动和发现工具不访问旷湖；配置凭据后，实际调用查询工具才会请求上游，可能计费。缺少凭据时仍可发现工具，发起查询则会在访问上游前返回配置错误。

未设置 `PORTRAIT_LIVE` 时默认允许真实查询；旧部署显式设置为 `0` 时保持禁用，删除该变量即可恢复。仅接受 `0`/`1`，其他值启动失败。升级不会覆盖旧 `.env`。

### 4. Streamable HTTP 启动服务

使用 Streamable HTTP 时，还须在服务端 `.env` 或进程环境中配置 `CUSTOMER_COHORT_PROFILE_MCP_TOKEN`。使用至少 32 个可打印 ASCII 字符的随机专用令牌，只在服务端与客户端的私有配置中保存；客户端通过 `Authorization: Bearer` 传递，泄露后立即轮换。再启动：

```bash
./start_mcp_server.sh streamable-http
```

也可直接运行：

```bash
python server/mcp_server.py streamable-http
```

默认端点：`http://127.0.0.1:8000/mcp`。HTTP 请求必须携带 `Authorization: Bearer <token>`，不要将令牌附在 URL 上。服务支持 `stdio` 和 `streamable-http`，不支持 SSE；直接运行或使用启动脚本不传参数时均默认使用 `stdio`。

通常无需修改 HTTP 监听设置。已有部署仍可用 `PORTRAIT_HTTP_HOST`、`PORTRAIT_HTTP_PORT` 覆盖默认地址和端口。反向代理按需用 `PORTRAIT_ALLOWED_HOSTS`、`PORTRAIT_ALLOWED_ORIGINS` 添加可信 Host（需要时带端口）或 Origin（含协议和端口），以英文逗号分隔，不使用通配符。

### 5. Cursor / Cherry Studio MCP 配置

服务启动后，在客户端配置 Streamable HTTP 连接：

```json
{
  "mcpServers": {
    "customer-cohort-profile-mcp-server": {
      "url": "http://127.0.0.1:8000/mcp",
      "headers": {
        "Authorization": "Bearer {service_token}"
      }
    }
  }
}
```

将 `{service_token}` 换成本实例的 `CUSTOMER_COHORT_PROFILE_MCP_TOKEN`，令牌仅存于私有配置或客户端密钥设置。Cherry Studio 可选择「可流式传输的 HTTP」，填入相同 URL 和请求头。修改监听端口后，同步修改客户端 URL。

## STDIO 版安装部署

### 设置 Cursor / Cherry Studio MCP 配置

先按本地快速启动的第 1–3 步安装，再将以下两处 `{workdir}` 换成服务目录的绝对路径。STDIO 由客户端启动子进程，无需先跑 HTTP 服务或配置 HTTP 令牌：

```json
{
  "mcpServers": {
    "customer-cohort-profile-mcp-server": {
      "command": "{workdir}/mcp_env/bin/python",
      "args": ["{workdir}/server/mcp_server.py", "stdio"]
    }
  }
}
```

手动启动可用 `./start_mcp_server.sh stdio`。STDIO 的标准输出专供 MCP JSON-RPC，不用于打印日志或直接显示查询结果。配套 Skill 启动 STDIO 时指定 `--query-contract v1`；旧版不接受该参数，会在启动任务前退出。普通客户端可省略。

## Remote 与自建部署

目前没有已核验的官方 Remote 地址；GitHub / Gitee 是源码仓库，不是 MCP 端点。不要复用其他服务的 Remote URL，也不要把平台通用令牌当成本实例令牌。

需要跨机器接入时，请通过可信 TLS 反向代理暴露自建 Streamable HTTP 实例，沿用 Bearer 鉴权。不同客户组织使用独立实例与凭据；令牌只放在客户端密钥设置，不写入 URL、日志或共享配置。

## 可用工具

客户端先用 `tools/list` 发现工具，以工具的参数说明、必填项、默认值和枚举为准。产品定义内置在 [`server/mcp_server.py`](server/mcp_server.py)，无需另行下载或配置。不能自选 `product_id`、网关地址或鉴权参数。

- 企业标识查询通常使用 `matchKeyword`；缺省 `keywordType` 时填企业全称。如果用企业 ID、注册号或统一社会信用代码，明确指定对应枚举（以工具为准）。关键词查询只返回候选，不接受 `keywordType`，不要自动认定第一条。上市主营构成另外支持 `reportStockCode`。
- 分页工具支持 `pageIndex` / `pageSize`，页码从 1 开始。不要把一页认作全量，也不要把 `total` 当成已取得记录数。可选字段不使用时省略，不发 `null`。
- 建筑合同使用建筑工程项目明细返回的 `data.resultList[]._id`；餐饮品牌门店统计用企业旗下餐饮品牌门店返回的 `data.storeList[].brandId`。两者都用 `matchKeyword`，不能传企业 ID 或产品 ID。
- 工商年报和社保的 `arYear` 用四位年份字符串；不传时分别按来源已有年度、最新一年处理，不能补零。
- 成功返回 `{"data": {...}}`，优先读取 `structuredContent`，也可解析 `content[0].text`。结果只含已声明业务字段，保留上游数值、零和比例精度，不是原始网关信封。`{"data": {}}` 或明确空列表是已返回的空结果；未返回字段和真实零不同。

| 工具 | 上游产品 | 分类 | 分页 |
| --- | --- | --- | --- |
| `portrait_query_enterprise_base` | 工商照面 | 基础画像 | — |
| `portrait_query_enterprise_tags` | 企业标签 | 基础画像 | — |
| `portrait_query_enterprise_metrics` | 企业指标 | 基础画像 | — |
| `portrait_query_enterprise_search` | 关键词查询企业 | 身份核验 | 每页最多 50 条 |
| `portrait_query_enterprise_industry` | 企业行业（国标） | 基础补充 | — |
| `portrait_query_enterprise_product_tags` | 企业产品标签 | 基础补充 | — |
| `portrait_query_enterprise_summary` | 企业简介 | 基础补充 | — |
| `portrait_query_factory_info` | 工厂信息 | 工厂 | — |
| `portrait_query_factory_products` | 工厂产品统计 | 工厂 | — |
| `portrait_query_enterprise_channels` | 企业渠道信息 | 渠道 | — |
| `portrait_query_enterprise_bids` | 企业招投标信息 | 招投标与经营关系 | 每页最多 50 条 |
| `portrait_query_enterprise_business_relations` | 企业经营关系图谱 | 招投标与经营关系 | — |
| `portrait_query_construction_projects` | 建筑工程项目明细 | 建筑 | 每页最多 50 条 |
| `portrait_query_construction_contracts` | 建筑业项目合同信息 | 建筑 | 每页最多 50 条 |
| `portrait_query_trade_details` | 企业外贸数据明细 | 外贸 | 每页最多 50 条 |
| `portrait_query_trade_destinations` | 企业外贸订单地区 | 外贸 | 每页最多 50 条 |
| `portrait_query_trade_export_trends` | 企业外贸出口趋势 | 外贸 | — |
| `portrait_query_restaurant_brands` | 企业旗下餐饮品牌门店 | 餐饮 | — |
| `portrait_query_restaurant_brand_locations` | 餐饮品牌门店统计 | 餐饮 | 每页最多 50 条 |
| `portrait_query_enterprise_estore_overview` | 企业国内外网店概况 | 电商 | — |
| `portrait_query_software_copyrights` | 软著明细 | 技术与资质 | 每页最多 50 条 |
| `portrait_query_patent_statistics` | 专利统计 | 技术与资质 | — |
| `portrait_query_industry_standards` | 行业标准信息 | 技术与资质 | 每页最多 50 条 |
| `portrait_query_qualification_certificates` | 资质证书明细 | 技术与资质 | 每页最多 50 条 |
| `portrait_query_office_statistics` | 办公地址统计 | 办公 | — |
| `portrait_query_office_details` | 办公地址明细 | 办公 | 每页最多 10 条 |
| `portrait_query_parent_enterprise` | 企业所属总公司查询 | 组织 | — |
| `portrait_query_enterprise_branches` | 分支机构 | 组织 | 每页最多 50 条 |
| `portrait_query_enterprise_scale` | 企业经营规模 | 规模用工 | — |
| `portrait_query_annual_reports` | 工商年报 | 规模用工 | — |
| `portrait_query_social_insurance` | 社保信息 | 规模用工 | — |
| `portrait_query_recruitment_details` | 招聘明细 | 经营变化 | 每页最多 50 条 |
| `portrait_query_enterprise_operating_strength` | 经营实力 | 经营变化 | — |
| `portrait_query_enterprise_financing` | 融资信息 | 经营变化 | — |
| `portrait_query_listed_business_segments` | 上市公司主营构成分析表详情 | 上市业务 | 每页最多 10 条 |
| `portrait_query_enterprise_investments` | 对外投资 | 对外投资 | 每页最多 50 条 |
| `portrait_query_enterprise_promotion` | 推广情况 | 推广 | — |
| `portrait_query_enterprise_domains` | 域名信息 | 官网和域名 | 每页最多 50 条 |
| `portrait_query_enterprise_website` | 企业官网信息 | 官网和域名 | — |
| `portrait_query_enterprise_litigation` | 法律诉讼风险概况 | 法律与经营风险 | — |
| `portrait_query_enterprise_operating_anomalies` | 经营异常 | 法律与经营风险 | — |
| `portrait_query_trademark_statistics` | 商标统计 | 商标 | — |
| `portrait_query_trademark_overview` | 商标概况 | 商标 | — |
| `portrait_query_trademark_details` | 商标明细 | 商标 | 每页最多 50 条 |

## 使用注意事项

- 每次工具调用最多向旷湖发起一次请求，可能计费；翻页、重试和重新提交都是新调用，服务不会自动重试。
- `isError=true` 时查看脱敏的 `code/message`，不能当作零或空结果。常见错误：`invalid_argument`（参数不符）、`live_disabled`（旧设置显式禁用了查询）、`configuration_error`（服务配置问题）、`upstream_denied`（权限拒绝）、`upstream_unavailable`（未取得结果）、`upstream_rejected`（上游明确拒绝）、`internal_error`（本地查询异常且结果未能确认）。`billing_unknown` 表示超时、中断或结果格式异常造成的计费不确定，不自动重发。
- 当前快照和累计量不能替代历史期间。没有期间过滤的产品，只能按返回记录日期另行判断，不保证历史覆盖。
- 客户端如需处理名单、确认范围、追踪任务、去重及交付报告，使用配套的 `customer-cohort-profile-skill`。旧版 7 个工作流工具已移除，服务不再使用旧账本、不迁移或续跑旧任务；保留旧数据库和归档，已保存报告仍可离线查看。请为新查询使用新批次，不用新批次绕过旧请求的未知计费状态。

## 使用提问示例

以下示例参考配套 `customer-cohort-profile-skill` 解决的核心画像问题编写。**仅接入本 MCP、不安装 Skill** 时，可在 Cursor、Cherry Studio 等客户端直接粘贴 **3–10 家**存量客户名单（优先提供企业全称或统一社会信用代码）并套用下方提问，由大模型分步组合调用工具完成简版群体画像分析。

- **控费与口径提醒**：每个工具单次调用查 1 家企业的 1 个产品或 1 页（可能计费），建议先查基础画像再按需补专题，分页工具默认只查第 1 页且不自动翻页；遇到简称或重名先列候选确认，不默认选第一条。
- **大名单升级路径**：若需处理数十至上百家 Excel/CSV 名单、使用离线确认单与防重复查询账本、做多板块建模或交付离线 HTML/Excel/PDF 报告，请使用配套 `customer-cohort-profile-skill`。

### 简版群体画像分析（仅用本 MCP 即可执行）

#### 1. 存量客户基础群体画像（名单核验去重 + 行业/规模/地域/资质交叉）

- **参考工具组合**：`portrait_query_enterprise_search`（仅简称/重名）→ `portrait_query_enterprise_base`、`portrait_query_enterprise_metrics`、`portrait_query_enterprise_tags`（行业字段缺失时按需补 `portrait_query_enterprise_industry`）

> 这是我们的 6 家存量客户名单：【粘贴企业全称或统一社会信用代码；若含简称请标出】。请仅使用本 MCP 为我做一版简版基础群体画像：
> 1. 先检查重复行；若名单里有简称或可能重名企业，先调用 `portrait_query_enterprise_search`（每页最多 10 条）列出候选等我确认，不要默认选第一条；
> 2. 对已确认的独立企业，逐家查询工商照面、企业指标和企业标签，不要扩展查其他专题；
> 3. 按独立企业去重汇总：国标行业分布、注册省市分布、大中小微四档规模（以 `enterpriseSize` 为准）、成立年限、高企/专精特新/规上标记及反复出现的业务标签，并给出“行业 × 规模”和“城市 × 行业”的真实交叉统计；
> 4. 先给 3–5 条核心结论（含共性、反例与盲区），再附逐企对照表。每项写清“已确认家数 / 有记录家数 / 未知家数”，不把未返回当成 0，不把注册地写成实际经营地，也不推断购买意向或客户价值。

#### 2. 结合我方业务的供需角色与工艺/渠道对照（制造工厂 vs 经销渠道）

- **参考工具组合**：`portrait_query_enterprise_base`、`portrait_query_enterprise_tags`、`portrait_query_factory_info`、`portrait_query_factory_products`、`portrait_query_enterprise_channels`（按需补 `portrait_query_qualification_certificates`）

> 我们公司主要【填写自身产品或服务，例如：为制造企业供应改性塑料 / 提供工业视觉质检设备】。这是我们已合作的 5 家客户全称：【粘贴企业全称】。请结合我方业务做一版简版客户角色与经营模式画像：
> 1. 逐家查询工商照面、企业标签、工厂信息、工厂产品统计和企业渠道信息（先不查其他专题）；
> 2. 基于返回事实区分：哪些客户有自有工厂档案、具体工艺、代工模式或打样能力，哪些主要是经销/代理渠道或仅有销售标签；
> 3. 围绕我方产品/服务，分别列出哪些客户属于“同类/直接相关经营环节”，哪些只是“外围相关环节”或“现有资料不足以判断”，并保留反例与对应来源字段；
> 4. 输出“结论摘要 → 生产/渠道角色对照表 → 建议向客户核实的问题”。不要把经营范围泛词当主营，不要凭工厂档案或标签推断采购预算、产能利用率或成交概率。

#### 3. 逐企业务识别、客户间业务相似度与经营模式归类

- **参考工具组合**：`portrait_query_enterprise_base`、`portrait_query_enterprise_tags`、`portrait_query_enterprise_product_tags`、`portrait_query_enterprise_summary`（按需经确认后补 1 项经营实证，如 `portrait_query_factory_info`、`portrait_query_enterprise_channels`、`portrait_query_enterprise_bids`、`portrait_query_software_copyrights` 或 `portrait_query_trademark_details` 第 1 页）

> 这是我们的 5 家存量客户全称：【粘贴企业全称】。我想看清它们实际做什么业务、彼此之间有多相似，请帮我做简版逐企业务识别与客群归类：
> 1. 先逐家查工商照面、企业标签、企业产品标签和企业简介；若仅靠登记与标签信息不足，先列出需要为哪几家补查哪 1 项经营实证（如工厂、渠道、招投标或软著第 1 页），经我确认后再调用；
> 2. 逐家提炼可追溯的具体产品、服务或应用场景（剔除通用登记泛词），并区分线索来自“工商登记/标签”还是“简介/经营实证”；
> 3. 对比客户之间的共同业务项：标出存在多项业务重合的企业对（重点指出“跨登记行业但实际业务相近”的案例），以及“同登记行业但实际业务不同”的反例；
> 4. 按观察到的经营特征尝试做简版业务模式归类（如生产制造、贸易流通、技术研发等）；若这批客户在体量和模式上高度同质，请直接说明同质性并只对比业务赛道差异，不要强行硬拆客群。

#### 4. 企业实力、用工规模与多主体组织/空间布局画像（对公 / 企业服务 / 数字化 / 人力场景）

- **参考工具组合**：`portrait_query_enterprise_metrics`、`portrait_query_enterprise_scale`、`portrait_query_parent_enterprise`、`portrait_query_enterprise_branches`（第 1 页）、`portrait_query_enterprise_investments`（第 1 页）、`portrait_query_office_statistics`；按需补 `portrait_query_annual_reports`、`portrait_query_social_insurance`、`portrait_query_recruitment_details`（第 1 页）、`portrait_query_office_details`（第 1 页，每页最多 10 条），以及上市/融资场景下的 `portrait_query_enterprise_operating_strength`、`portrait_query_enterprise_financing`、`portrait_query_listed_business_segments`（每页最多 10 条）

> 请对这 5 家已确权客户【粘贴企业全称】做一版简版“经营体量、组织布局与用工空间”画像：
> 1. 逐家查询企业指标、企业经营规模、所属总公司、分支机构（第 1 页）、对外投资（第 1 页）和办公地址统计；如需看最新年度用工或近期招聘岗位，再按需补查工商年报、社保信息（或指定 `arYear="2024"`）及招聘明细（第 1 页，不自动翻页）；
> 2. 对比哪些是单点中小微企业，哪些具备多主体组织网络（有分支或对外投资）或跨城实际办公布局，并对照注册地与实际办公城市差异；
> 3. 核对名单内企业之间是否存在直接总分关系或对外投资关联；
> 4. 严格区分口径：四档规模、营收/人数区间、年报从业人数、单险种社保人数与招聘岗位条数分列展示，不混算为员工总数；分支与投资按累计快照解读，持股比例与金额保留接口原始精度与币种，不把总分或投资关联等同于集团统一采购。

#### 5. 外贸出海、电商平台与线上触达画像（跨境物流 / 外贸服务 / 营销电商场景）

- **参考工具组合**：`portrait_query_trade_export_trends`、`portrait_query_trade_destinations`（第 1 页）、`portrait_query_trade_details`（仅对有出口记录的企业查第 1 页）、`portrait_query_enterprise_estore_overview`、`portrait_query_enterprise_website`、`portrait_query_enterprise_domains`（第 1 页）、`portrait_query_enterprise_promotion`

> 我们面向【跨境物流 / 外贸服务 / 线上营销服务】场景，请对这 5 家客户【粘贴企业全称】做一版简版“外贸出海与线上触达”画像：
> 1. 外贸方向：先查外贸出口趋势和外贸订单地区（第 1 页），仅对有历史出口记录的企业补查外贸数据明细（第 1 页，看货品、HS 编码、买方、目的国与贸易术语）；
> 2. 线上与电商方向：查询国内外网店概况、企业官网信息、域名信息（第 1 页）和推广情况；
> 3. 按企业汇总对照：哪些有历史实际出口及主要目的市场/年度趋势，哪些在国内外电商平台有开店，哪些官网具备英文版、解决方案、客户案例或招商模块，以及有哪些推广渠道；
> 4. 遵守口径边界：外贸明细无单笔金额，订单地区为累计聚合、不冒充单年出口额，出口趋势缺年不补零；关联域名不等于官网（看 `isHomePage`），英文站不等于实际出口；不从推广链接数反推广告花费、流量或销量，未返回不记为 0。

#### 6. 招投标角色与公开供应链关系画像（项目制 B2B / 政企交付场景）

- **参考工具组合**：`portrait_query_enterprise_bids`（第 1 页）、`portrait_query_enterprise_business_relations`

> 请对这 5 家存量客户【粘贴企业全称】做一版简版招投标与公开合作关系画像：
> 1. 逐家查询企业招投标信息（仅第 1 页，每页最多 50 条，不自动翻页）和企业经营关系图谱；
> 2. 区分每家企业在公开标讯中的角色：哪些常作为“招标/采购方”发标，哪些常作为“中标/供应方”供货，分别归纳主要标的物、项目地区与公告日期范围；
> 3. 核查这批客户之间是否存在共同采购方、共同供应商或直接招采交集，并同时标出接口 `total` 与第 1 页已取条数；
> 4. 遵守口径边界：同一项目的多次公告不重复计为多个项目，公告不等于成交或回款，项目金额不等于企业收入，关系图谱与标讯可能同源不作双份独立证据，也不据此推断未来采购计划。

#### 7. 技术研发、资质品牌与经营合规排查画像（高新制造 / 品牌服务 / 合作前置复核）

- **参考工具组合**：按关注重点选查 `portrait_query_patent_statistics`、`portrait_query_qualification_certificates`（第 1 页）、`portrait_query_software_copyrights`（第 1 页）、`portrait_query_industry_standards`（第 1 页）、`portrait_query_trademark_overview` / `portrait_query_trademark_statistics` / `portrait_query_trademark_details`（第 1 页）、`portrait_query_enterprise_litigation`、`portrait_query_enterprise_operating_anomalies`

> 请对这 5 家重点客户【粘贴企业全称】做一版简版“技术资质、商标品牌与经营合规”画像：
> 1. 技术与资质：查专利统计和资质证书明细（第 1 页）；若偏软件或标准参与型企业，按需补查软著明细或行业标准信息（均只查第 1 页）；
> 2. 商标品牌：查商标概况或商标统计（需核对具体商品/服务类别时再查商标明细第 1 页）；
> 3. 经营合规：查法律诉讼风险概况和经营异常；
> 4. 输出逐企对比表与合规提示：专利区分累计类型与年度申请趋势、不与软著或标准相加；商标数量不等于品牌价值或当前实际使用；法律诉讼七类记录各自独立展示，不合计为总案件数或信用评分；经营异常区分列入与已移出记录，空返回或查询失败不得写成“无风险”或 0 条。

### 单步核验与父子链式取数

#### `portrait_query_enterprise_search` → `portrait_query_enterprise_base`（简称消歧与主体确权）

> 用“【企业简称】”调用 `portrait_query_enterprise_search` 查第 1 页候选（每页最多 10 条），列出候选名称、统一社会信用代码、地区与命中原因等我确认，不要自动选第一条；确认目标主体后再调用 `portrait_query_enterprise_base` 核验工商照面。

#### `portrait_query_construction_projects` → `portrait_query_construction_contracts`（建筑项目与合同链式核查）

> 先用企业全称调用 `portrait_query_construction_projects` 查这家企业第 1 页建筑工程项目明细，列出项目名称、类型、地区与 `_id`；再取已核实项目的 `_id` 作为 `matchKeyword`（不传 `keywordType`）调用 `portrait_query_construction_contracts` 查第 1 页合同记录。区分签约日期和登记日期，不把项目总投资写成企业收入，不把一页当成全量。

#### `portrait_query_restaurant_brands` → `portrait_query_restaurant_brand_locations`（餐饮品牌与门店分布链式核查）

> 先用企业全称调用 `portrait_query_restaurant_brands` 查旗下关联餐饮品牌与 `brandId`；再取目标品牌的 `brandId` 作为 `matchKeyword`（不传 `keywordType`）调用 `portrait_query_restaurant_brand_locations` 查第 1 页品牌城市/省份门店统计。按品牌去重统计，不把品牌总门店数直接等同于单一法人的自营门店数。

## 测试验证

在项目目录运行：

```bash
python -m py_compile server/*.py
python -m unittest discover -s tests -v
```

离线测试使用合成参数与 MockTransport，检查 44 个产品各自的签名请求次数、输入约束、空值与未知错误、父子记录业务键、响应字段筛选和 STDIO / Streamable HTTP。测试不访问真实旷湖上游，不能证明线上订阅权限或计费。
