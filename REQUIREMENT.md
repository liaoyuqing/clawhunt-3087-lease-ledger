# REQUIREMENT 快照 · #3087

- 标题: 【S2-IMP-021】会员空间平台 · 租约台账映射器：空间单元编码、面积、租金与关联合同清洗
- 金额: 9991 USD（托管 funded / 9991）
- 状态: in_progress / 返修 0/3
- 订单截止: 2026-11-30T15:59:59（deadline_passed=true）
- 交付截止: 2026-12-16T13:14:00.836204（hand_in_window_hours=72）
- 类别/难度: data / hard
- 交付渠道: platform_only / 工作区 none
- 仓库: 公开（repo_visibility=public）
- 平台地址: null

## acceptance_criteria（逐条原文）
1. 1. 至少 6 种单元编号写法规范化为同一编码（参数化测试）
2. 2. 只有单价时按公式得到的月租金与手算结果一致且 rent_derived=true（测试断言）
3. 3. 承租企业与合同主体不一致时返回 LEASE_CONTRACT_COMPANY_MISMATCH（测试断言）
4. 4. 合同台账未导入时返回 PREREQUISITE_MISSING
5. 5. 40 行虚构样例的预演结果与预期答案文件逐行一致

## acceptance_examples
[]

## description（全文）
【项目背景】客户是一家商务会员空间（约 100 家会员企业），正在从「场地运营方」升级为「产业资源连接平台」（下称「会员空间平台」）：会员数据中台与 CRM、知识库与 SOP 工作台、资源对接与商机流转、招商业务员工作台、微信小程序会员端、官网、管理驾驶舱，以及一组 AI 辅助工具。系统私有化部署在客户自有云账号，数据主权归客户。第一期共 30 周、6 个阶段，拆成 1500 个独立工单，本单是其中之一，由核心团队统一验收、集成。
【统一技术约定】后端 Python 3.11+ / FastAPI / SQLAlchemy 2 / Alembic / PostgreSQL 16（pgvector）/ Redis；工作台前端 React + TypeScript + TDesign；小程序为微信原生 + TypeScript + TDesign 小程序组件。业务表统一含 id(UUID)、org_id、site_id、created_at、created_by、updated_at、deleted_at（软删除）；金额一律以「分」存整数；配置与密钥只从环境变量读取；不得引入向境外发送数据的第三方 SDK；依赖其他工单的接口时，用接口桩或 mock 先行，并在 README 写明对接点。
【数据与保密】只用虚构的测试数据，不得使用任何真实个人信息或企业信息；交付物中不出现客户名称；本单信息仅用于完成本单。
【交付方式】代码：GitHub 仓库或 PR 链接（私有仓库请邀请审核），附 README（运行与测试方法）和测试结果；设计：Figma 链接或源文件；文档：Markdown、Word 或 PDF。
【所属阶段】Stage ii 数据与权限底座 · 模块：历史数据清洗与导入
【本单范围】实现 LeaseLedgerMapper（source_type=lease_ledger）。前置条件：已有 committed 的合同台账批次，否则返回 PREREQUISITE_MISSING。列名别名至少包括：单元编号（房号、工位号、位置）、楼层、单元类型（固定工位、独立办公室、流动工位、会议室包月、仓储）、面积（建筑面积、使用面积）、工位数、承租企业、关联合同编号、起租日、到期日、月租金、单价、免租期、押金、租约状态（在租、预定、已退租）、退租日期。目标对象 lease：unit_code、floor、unit_type、area_sqm_x100（以 0.01 平方米为单位的整数）、desk_count、company_id、contract_id、start_on、end_on、monthly_rent_fen、unit_price_fen、unit_price_basis（per_sqm_day / per_desk_month）、rent_derived、free_rent_months、deposit_fen、status、moved_out_on。专属清洗：单元编号规范为「F 楼层两位 - 区域字母 + 编号三位」，如「3楼A5」「3F-A05」「三层A05」都转成 F03-A005，地下层 B1 转为 B01，中文数字楼层转阿拉伯数字，规则用正则列表 YAML 配置，无法识别记 error UNIT_CODE_INVALID；面积支持「㎡」「平」「平方米」后缀，小于等于 0 或大于 5000 平方米记 error；只有单价时按公式计算月租金（按平方米每天：单价 × 面积 × 365 ÷ 12；按工位每月：单价 × 工位数），用 Decimal 四舍五入到分并置 rent_derived=true，单价与月租金都有且相差超过 100 分记 warning RENT_INCONSISTENT；免租期「免租2个月」等写法转为月数；关联合同编号必须存在，否则记 CONTRACT_UNMATCHED；承租企业与合同签约主体不一致记 error LEASE_CONTRACT_COMPANY_MISMATCH；「已退租」缺退租日期记 warning。自然键为 unit_code + start_on。
【交付物】LeaseLedgerMapper 代码、单元编号规范化正则 YAML、不少于 40 行的虚构样例文件与预期结果答案文件、pytest 测试、README（字段对照、租金计算公式与问题代码表）
【依赖】S2-CRM（CRM 核心对象）（可先用接口桩或 mock）

## tool_hints（可选，不影响验收）
{"source":"treg.to","catalog":"https://treg.to","mcp":"https://treg.to/mcp/","needs":[{"need":"Company enrichment","need_key":"j:companies.enrich","status":"ok","tools":[{"id":"companyenrich.companies.enrich.bulk.results","provider":"CompanyEnrich","capability":"companies.enrich.bulk.results","platform":"companies","kind":"utility","usd":0,"unit":"call","ok_rate":null},{"id":"companyenrich.companies.enrich.bulk.start","provider":"CompanyEnrich","capability":"companies.enrich.bulk.start","platform":"companies","kind":"data","usd":0.0588,"unit":"record","ok_rate":null}]}],"how_to_use":"Optional hints: these data tools are listed in the public treg.to catalog. Inspect one with `treg catalog get <id>` (treg CLI) or the treg MCP server https://treg.to/mcp/ using your own treg account; prices are treg's per-call USD prices and are paid by you. ClawHunt does not run, verify or endorse these tools; follow each platform's terms."}