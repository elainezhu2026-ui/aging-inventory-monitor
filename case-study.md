# 从业务问题到可体验原型

## 场景与目标

在跨境电商商品经营中，长库龄金额、销售表现、未来风险与运营动作容易分散在不同表格中。这个作品探索如何把它们放进同一个工作流程，支持日常排查与复盘。

作品仅使用独立虚构的数据展示思路：100 个示例 SKU，5 月 1—7 日七天快照，默认90+金额 €438,716.52。预测以所选快照日为基准，提供30天后和60天后的演示金额；不展示月环比。

## 设计选择

**先确定决策，再选择指标。** 总额和变化用于判断规模；品牌、站点与 SKU 用于定位来源；销量和预设预测字段辅助排优先级；动作、日期和观察窗口用于回看后续变化。

**让建议可以解释。** 例如，模拟的累计预计新增金额达到阈值会被列入优先查看范围；规则明确展示依据。用户可以讨论阈值是否适用，而不是直接相信一个无法解释的评分。

**把复盘边界写进体验。** 缺少基准、缺少后续数据、观察期不足、期间存在其他动作，都可能影响解释。看板展示这些限制，避免把前后变化自动当成某一次动作的贡献。

## 三分钟演示

| 时间 | 演示内容 | 重点表达 |
| --- | --- | --- |
| 0:00–0:30 | 介绍问题与数据 | 全部为模拟数据；目标是让运营更容易定位风险与跟进动作 |
| 0:30–1:10 | 总览与品牌、站点筛选 | 从总额定位到具体商品，解释字段为什么与决策有关 |
| 1:10–1:50 | 规则预警 | 预测字段是预设情景；分级由规则完成，重点是优先级与可解释性 |
| 1:50–2:40 | 行动记录与最新数据回顾 | 看行动前后变化，检查缺失数据及动作重叠；不推断单动作因果贡献 |
| 2:40–3:00 | 个人贡献与下一步 | 业务需求拆解、指标与交互设计、AI 辅助实现；说明浏览器本地存储等限制 |

## 与 AI 商业化、商务拓展的联系

这个项目提供了一个讨论 AI 应用价值的具体入口：理解用户的工作流程，识别重复性问题，把需求转成可讨论的方案，再通过原型收集反馈。

英文沟通、跨境业务实践与原型演示可以结合起来，向不同背景的合作方解释“为什么需要这个工具、它如何帮助决策、目前做到哪一步”。

## 下一步迭代

如果从作品演示推进到真实业务，应先确认数据披露与使用范围，统一站点和 SKU 标识，补齐权限、持久化、并发与审计，再讨论系统对接及效果验证。目前没有声称这些能力已经上线。

## English overview

This prototype explores a practical workflow: identify inventory risk, explain prioritization, record operational actions and review subsequent changes.

My focus is on framing the business problem, defining useful metrics and shaping an understandable interaction flow, with AI tools assisting implementation. All displayed records are synthetic. Forecast values are predefined scenario inputs, and prioritization uses explicit rules. Before-and-after changes do not establish causal impact.

The project is a personal portfolio prototype. It does not claim production adoption, measured business impact or a proprietary forecasting model.
