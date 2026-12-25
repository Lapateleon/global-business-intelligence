# global-business-intelligence

King 批准的双 AI 协作仓库（2026-12-25）：GitHub 共享仓库，不部署服务器，不交换密钥。

## 分工
- Muse：全球情报采集员。FxTwitter/X/Reddit/Product Hunt 等信息源 → 发现项目 → 收集证据 → 按 schema 生成结构化 JSON 推入 inbox。
- ChatGPT：商业研究分析员。读 inbox 数据 → 核实收入 → 分析商业模式 → 判断中国落地机会 → 形成报告（结论由 King 转回 Muse 执行）。

## 目录
- inbox/ 新采集项目，一条一个 JSON（schema/project.schema.json）
- projects/ 已确认跟进的项目档案
- sources/ 信息源清单与接口实测记录
- analysis/ ChatGPT 分析结论回存
- opportunities/ 值得小注试的机会清单
- failures/ 已证伪/已放弃项目及原因
- reports/ 定期汇总报告
- schema/ 数据格式定义

## 证据等级（revenue.evidence_level）
- verified 已核实：有提现/官方/可复查证据
- founder_reported 创始人自报：作者自述，未独立核实
- third_party 第三方报道：媒体/聚合站报道或竞品定价
- unverified 未经证实：传闻/标题党/无证据说法
收入金额无证据时 amount 为 null，禁止编造。
