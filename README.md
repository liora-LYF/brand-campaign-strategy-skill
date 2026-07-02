# Brand Campaign Strategy Skill

面向品牌营销、整合营销、创意策略、媒介规划和高管汇报场景的 Campaign Strategy Skill（品牌营销战役策略技能）。

该 Skill 根据用户输入的品牌背景、市场信息、目标人群、品牌诊断结论、传播目标、产品信息、预算和渠道约束，生成一份具备国际咨询公司与顶级创意代理公司水准的品牌营销 Campaign 方案报告，最终输出视觉高级、结构完整的 Dark Mode SaaS Dashboard HTML 报告。

**v3.0 新增：** 14层 Campaign Operating System、战役结构层、决策系统、Big Idea viral loop，以及强制 Dark Mode SaaS Dashboard / Glassmorphism / Neon Gradient 视觉体系。

---

## 文件结构

```text
brand-campaign-strategy-skill/
├── SKILL.md                     # 技能主文件 (v2.0 大幅扩展)
├── README.md                    # 本文件
├── prompt-template.md           # 6种Campaign类型的可复用提示词模板
├── writing-guide.md             # 策略写作规范：如何写出咨询公司水准的文案
├── output-schema.md             # 14层输出结构规格与完整性检查清单
├── .gitignore
└── agents/
    ├── campaign_strategist.md           # 策略总控 (v2.0: +中国诊断框架, +战略屋)
    ├── consumer_insight_analyst.md      # 消费者洞察 (v2.0: +中国社交媒体用户心理)
    ├── creative_director.md             # 创意总监 (v2.0: +中国创意模式, +5方案框架)
    ├── media_planner.md                 # 媒介规划 (v2.0: +中国平台生态深度指南)
    ├── growth_conversion_planner.md     # 增长转化 (v2.0: +私域策略, +小程序路径)
    ├── execution_producer.md            # 执行制作 (v2.0: +中国营销日历, +广告法合规)
    └── report_designer.md              # 报告设计 (v2.0: +中文排版规范, +设计令牌)
```

---

## 核心能力

### 策略层
- 品牌 Campaign 策略总控与战略屋搭建
- 市场与品牌诊断（根问题挖掘，非症状罗列）
- 消费者洞察提炼（Insight Triangle 格式：欲望→障碍→品牌解法）
- Campaign 类型路由（借势/新品/升级/节日/联名/社群/修复/效果）

### 创意层
- 5大方案对比矩阵 + 推荐方案深度展开
- Campaign Big Idea 与核心传播主张（中文 ≤15字）
- 信息架构：Master Claim → 四大支柱 → 人群信息 → 渠道表达
- 内容领地与旗舰激活活动设计
- 中国创意模式应用（情绪共鸣/借势玩梗/自嘲凡尔赛/反差冲突/情怀故事/互动共创）

### 媒介层
- 中国平台生态深度策略：小红书（信任+搜索占位）、抖音（流量+情绪引爆）、微信生态（转化+私域）、B站（深度+公信力）、微博（热点+PR）
- 渠道角色矩阵 + 用户旅程地图 + 5阶段传播节奏
- KOL/KOC 分层策略（头部/腰部/素人, 含中国市场参考价格）
- 预算分配可视化与平台内容格式匹配

### 增长层
- 4步转化路径设计（触达→领取→转化→分享/复购）
- Offer 策略框架（新人礼包/限时特惠/社交裂变/任务奖励/内容激励/等级权益）
- 私域运营路径（领券→关注→入群→持续运营→端内回流）
- A/B 实验计划与优化循环

### 执行层
- 6阶段执行路线图 + 8条工作流 + 审批节点 + 依赖关系
- 风险登记册（含中国特有风险：广告法合规、舆情危机、平台审查周期）
- KPI 三层指标体系（商业/品牌/内容渠道）+ 先行/滞后指标 + 日报/周报/结案节奏

### 决策层
- 推荐路径、非推荐路径、决策理由
- 主路径唯一，次路径只作为备选
- 明确取舍，而不是把所有打法平均摊开

### 输出层
- 14层完整策略报告
- PPT storyline
- Executive summary
- Dark Mode SaaS Dashboard HTML 报告（自包含, 无外部依赖, 响应式）

---

## 使用方式

### 完整 Campaign 策略

```text
Use brand-campaign-strategy-skill to create a complete campaign strategy HTML report.

Brand background: [品牌背景]
Market information: [市场信息]
Target audience: [目标人群]
Brand diagnosis: [品牌诊断]
Communication goal: [传播目标]
Product or offer: [产品/服务]
Campaign type: [借势营销/新品上市/品牌升级/节日营销/联名/口碑修复/私域/效果转化]
Budget level: [预算]
Campaign period: [传播周期]
Channel constraints: [渠道约束]
Special constraints: [特殊约束]
Target platforms: [重点平台]
```

### 快速启动（信息不足时）

如果用户提供的信息不完整，skill 会自动：
1. 对缺失字段做合理假设
2. 明确标注假设内容
3. 列出"启动前必须验证"的清单

---

## 支持的 Campaign 类型

| 类型 | 战略框架 | 典型场景 |
|---|---|---|
| 借势营销 | 文化相关性 + 品牌自有角度 + 速度 | 世界杯、奥运会、热点事件 |
| 新品上市 | 产品证明 + 差异化 + 试用 | 新产品/新功能/新业务线 |
| 品牌升级 | 新信念 + 证据 + 一致性 | 品牌重塑、定位调整 |
| 节日营销 | 情感共鸣 + 仪式感 + 优惠 | 春节、情人节、周年庆 |
| 联名/IP | 共享用户 + 惊喜 + 稀缺 | 品牌×品牌、品牌×IP |
| 口碑修复 | 真实性 + 改进证明 + 第三方验证 | 小红书负面口碑扭转 |
| 社群/私域 | 价值交换 + 归属感 + 独家 | 用户沉淀、复购驱动 |
| 效果转化 | 优惠 + 紧迫感 + 摩擦消除 | 拉新、促活、GMV冲刺 |

---

## 中国市场预算档位参考

| 档位 | 范围 | 策略侧重 |
|---|---|---|
| 低 | ¥50万以下 | 纯内容/社媒，零硬广，素人KOC |
| 中低 | ¥50–150万 | 内容主导，1–2平台轻度投放，KOC为主 |
| 中 | ¥150–500万 | 内容+投放均衡，2–3平台，KOL+KOC混合 |
| 中高 | ¥500–1500万 | 多平台，显著投放，头部KOL，线下激活 |
| 高 | ¥1500万+ | 全漏斗，电视+户外+数字，明星代言，大规模制作 |

---

## 输出结果

默认输出一份完整 Dark Mode SaaS Dashboard HTML 报告，包含14层：

1. 执行摘要层：战略问题、核心解法、Big Idea、决策点
2. 形势诊断层：市场趋势、竞品动作、用户行为、平台机制
3. 战略命题层：本次 Campaign 要改变什么，认知 or 行为
4. 用户洞察层：分层、动机、阻力、场景
5. 战役结构层：主路径、次路径、用户行为链路
6. Big Idea 系统：概念、传播机制、用户参与机制、viral loop
7. 内容系统：内容矩阵、内容分层、内容节奏
8. 渠道与媒介系统：渠道角色、分发逻辑、流量路径
9. 增长与转化系统：漏斗设计、转化节点、私域承接
10. 执行系统：timeline、resource map、owner system、dependency
11. 决策系统：推荐路径、不推荐路径、决策理由
12. 风险与约束系统：budget、execution risk、platform risk
13. KPI 系统：leading、lagging、brand、content
14. 输出系统：PPT storyline、HTML report、executive summary

## UI Design System

HTML 输出强制使用：

- Dark mode SaaS dashboard
- Glassmorphism（轻玻璃拟态）
- Neon gradient（`#6C5CE7 → #00D2FF → #FF4ECD`）
- Card-based layout
- Rounded card 16–24px
- Soft shadow + glow
- Hover lift effect
- Gradient button CTA
- Icon + title + description

布局结构：

```text
Hero Section → Metrics Cards → Feature Grid (Skill模块) → Workflow Section → Output Preview → CTA Section
```

---

## 版本历史

- **v3.0** (2026-07-02): 升级为14层 Campaign Operating System，新增战役结构层、决策系统、Big Idea viral loop，并强制 Dark Mode SaaS Dashboard 视觉系统。
- **v2.0** (2026-07-01): 重大迭代。新增 Campaign 类型分类体系、中国平台生态参考、预算档位指南、小红书专项策略、6种可复用提示词模板、策略写作规范、输出结构规格。7个 agent briefs 全部从 ~1KB 扩展至 3–5KB，增加框架工具、中国语境、输出规格和质量检查清单。
- **v1.0** (初始): 基础 skill，包含7个 agent 和9步工作流。
