# AI 广告追踪：具体案例详解

## 案例 1：ChatGPT Ads — B2B SaaS 投放

### 场景设定

**广告主：** Asana（项目管理软件）
**目标：** 获取新客户注册试用
**预算：** $50,000/月
**目标受众：** 远程团队管理者、项目经理

---

### Step 1: 用户在 ChatGPT 的对话

**用户问题：**
```
用户：我是远程团队的团队长，团队有 12 个人，分布在不同时区。
      我们需要一个项目管理工具，能跟踪任务、支持 Slack 集成、
      有甘特图功能，预算每人每月不超过 $30。有什么推荐吗？
```

**ChatGPT 回答：**
```
基于你的需求（12人远程团队、跨时区协作、Slack集成、甘特图、$30/人/月），
以下是几个推荐：

1. **Asana** — 符合所有需求，$10.99/用户/月
   - 强大的任务管理和甘特图
   - 原生 Slack 集成
   - 跨时区团队视图

2. **Monday.com** — $10/用户/月
   - 可视化工作流
   - Slack 集成

3. **ClickUp** — $7/用户/月
   - 功能全面

[广告区域 — Tinted Box]
┌─────────────────────────────────────┐
│ 🎯 Asana Business                   │
│ 为远程团队设计的项目管理工具         │
│ 支持 Slack 集成、甘特图、跨时区视图   │
│ [免费试用 30 天] ← 可点击            │
└─────────────────────────────────────┘
```

---

### Step 2: 广告触发机制

**ChatGPT 内部处理：**

```
用户意图分析：
├── 意图类别: commercial / comparison
├── 产品类别: project-management-software
├── 团队规模: 12人（中小团队）
├── 功能需求: [slack-integration, gantt-chart, task-tracking]
├── 价格区间: <$30/用户/月
├── 决策阶段: 评估比较阶段
└── 竞品上下文: 可能对比多个工具

→ 触发 Asana 的 "comparison-intent" 广告
```

---

### Step 3: 用户点击广告

**用户点击 "免费试用 30 天"**

**跳转 URL（带 UTM）：**
```
https://asana.com/trial?
  utm_source=chatgpt
  &utm_medium=conversational-ad
  &utm_campaign=comparison-intent-q2-2026
  &utm_term=project-management-tools
  &utm_content=cta-free-trial
  &utm_intent=commercial
  &utm_team_size=small
```

**参数解读：**

| 参数 | 值 | 含义 |
|------|-----|------|
| `utm_source` | chatgpt | 来自 ChatGPT |
| `utm_medium` | conversational-ad | 对话广告 |
| `utm_campaign` | comparison-intent-q2-2026 | 比较意图活动 |
| `utm_term` | project-management-tools | 对话主题 |
| `utm_content` | cta-free-trial | 广告 CTA 类型 |
| `utm_intent` | commercial | 意图类别 |
| `utm_team_size` | small | 团队规模（推断） |

---

### Step 4: 用户到达网站

**Asana 的 Landing Page：**

```
┌─────────────────────────────────────────────────────────────┐
│  欢迎来到 Asana！                                           │
│                                                             │
│  您刚才在 ChatGPT 中询问的项目管理工具                       │
│  我们完美匹配您的需求：                                      │
│                                                             │
│  ✅ 12人团队 → 支持无限团队成员                              │
│  ✅ 跨时区协作 → 时区感知视图                                │
│  ✅ Slack 集成 → 原生支持                                    │
│  ✅ 甘特图 → Timeline 视图                                   │
│  ✅ $30/用户 → 只要 $10.99/用户                              │
│                                                             │
│  [开始 30 天免费试用]                                        │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

**关键：Landing Page 个性化**
- 承认用户来源（ChatGPT）
- 呼应用户刚才提到的需求
- 降低认知负担，提高转化率

---

### Step 5: GA4 捕获数据

**GA4 自动记录：**

```
Session Data:
├── session_source: chatgpt
├── session_medium: conversational-ad
├── campaign: comparison-intent-q2-2026
├── landing_page: /trial
└── timestamp: 2026-04-09 09:30:00

User Behavior (在同一 session):
├── page_view: /trial
├── page_view: /features
├── page_view: /pricing
├── sign_up_started
└── sign_up_completed

Conversion Event:
├── event_name: sign_up
├── conversion_value: $0 (免费试用)
└── attribution: chatgpt (first touch)
```

---

### Step 6: 后续追踪（跨 session）

**场景：用户当天没注册，3 天后通过 Google 搜索回来**

```
Day 1 (ChatGPT):
  用户访问 /trial，查看功能，离开

Day 3 (Google Search):
  用户搜索 "Asana 登录"
  → 点击 Google 广告
  → 完成注册

GA4 归因分析：
├── First touch: chatgpt (100% credit in first-click model)
├── Last touch: google (100% credit in last-click model)
└── Data-driven: chatgpt 40%, google 60%
```

**关键问题：Last-click 归因会低估 ChatGPT 的贡献**

---

### Step 7: 数据分析

**在 GA4 中查看 ChatGPT Ads 表现：**

```
Report: Traffic Acquisition
Filter: session_source = chatgpt

┌──────────────────┬──────────┬──────────┬──────────┐
│ Campaign         │ Sessions │ Conv Rate│ ROAS     │
├──────────────────┼──────────┼──────────┼──────────┤
│ comparison-intent│ 1,234    │ 12.5%    │ 2.3x     │
│ informational    │ 2,567    │ 3.2%     │ 0.8x     │
│ transactional    │ 456      │ 28.3%    │ 5.1x     │
└──────────────────┴──────────┴──────────┴──────────┘

洞察：
- transactional 意图转化率最高（28.3%）
- comparison-intent 表现良好（12.5%）
- informational 意图效果差（3.2%）

决策：
- 增加 transactional 广告预算
- 优化 comparison 广告创意
- 暂停 informational 广告
```

---

### Step 8: CRM 追踪长期价值

**Salesforce 记录：**

```
Lead Record:
├── Name: John Smith
├── Email: john@company.com
├── Lead_Source__c: ChatGPT Ads
├── Lead_Source_Detail__c: comparison-intent-q2-2026
├── Conversation_Intent__c: commercial
├── Conversation_Topic__c: project-management-tools
├── First_Touch_Date__c: 2026-04-09
└── Campaign__c: chatgpt-ads-q2-2026

90天后的 LTV 追踪：
├── Trial_Start: 2026-04-09
├── Conversion_to_Paid: 2026-04-20
├── MRR: $131.88 (12 users × $10.99)
├── 90_Day_Revenue: $395.64
└── Expansion_Potential: High (团队可能扩容)

Cohort 分析：
ChatGPT 来源客户的 90 天 LTV vs Google 来源：
├── ChatGPT: $395 avg
├── Google Search: $312 avg
└── Difference: +27%
```

---

## 案例 2：Google AI Overviews — 电商投放

### 场景设定

**广告主：** Anker（充电宝品牌）
**目标：** 销售 Anker PowerCore 20000
**预算：** $30,000/月

---

### Step 1: 用户在 Google 搜索

**用户搜索：**
```
"best portable charger for iphone 15 pro max long flights"
```

---

### Step 2: Google 显示 AI Overview

```
┌─────────────────────────────────────────────────────────────┐
│ AI Overview                                                 │
│                                                             │
│ 对于 iPhone 15 Pro Max 长途飞行，推荐以下充电宝：             │
│                                                             │
│ 1. **Anker PowerCore 20000**                                │
│    - 20,000mAh，可充 iPhone 15 Pro Max 4-5 次               │
│    - 支持 30W 快充                                          │
│    - 价格约 $49.99                                          │
│                                                             │
│ 2. Belkin Boost Charge Plus 10K                             │
│    - 10,000mAh，更轻便                                      │
│                                                             │
│ 3. Mophie Powerstation XXL                                  │
│    - 20,000mAh，多设备同时充电                              │
│                                                             │
└─────────────────────────────────────────────────────────────┘

[广告区域]
┌─────────────────────────────────────────────────────────────┐
│ 🛒 Anker PowerCore 20000 — $49.99                          │
│ 20,000mAh | 30W快充 | 4-5次充满 iPhone 15 Pro Max           │
│ [Amazon 购买] [官网购买]                                     │
└─────────────────────────────────────────────────────────────┘

[自然搜索结果]
1. Anker 官网 — PowerCore 20000
2. Amazon — Anker PowerCore 20000
...
```

---

### Step 3: 广告触发机制

**Google Ads 处理：**

```
查询分析：
├── 意图: purchase
├── 产品: portable charger
├── 品牌: iPhone 15 Pro Max
├── 使用场景: long flights
└── 需求: high capacity, fast charging

广告匹配：
├── 广告类型: Shopping Ads
├── 触发方式: Performance Max（无关键词定向）
├── 产品: Anker PowerCore 20000
└── 匹配度: High（AI 总结中推荐 + 广告出现）

归因：
├── 广告来自 Anker 的 Performance Max 活动
├── 自动出现在 AI Overview 相关位置
└── 无需额外配置
```

---

### Step 4: 用户点击广告

**点击跳转 URL：**

```
https://www.anker.com/products/charger/powercore-20000?
  utm_source=google
  &utm_medium=cpc
  &utm_campaign=pmax-battery-q2-2026
  &utm_term=portable_charger
  &utm_content=shopping_ad
  &gclid=Cj0KCQjw...(Google Click ID)
```

**关键：gclid**
- Google 自动添加的点击 ID
- 用于 Google Ads 转化追踪
- 无需手动配置

---

### Step 5: Google Ads 转化追踪

**自动追踪流程：**

```
1. 用户点击广告
   └── Google 记录 click_id (gclid)

2. 用户到达 Anker 网站
   └── Google Ads 全局网站代码触发
   └── 记录 session

3. 用户完成购买
   └── 转化事件发送到 Google Ads
   └── 包含 gclid + purchase_value

4. Google Ads 归因
   └── 将转化归因到点击
   └── 计算 ROAS
```

**Google Ads 后台数据：**

```
Campaign: pmax-battery-q2-2026

┌──────────────┬──────────┬──────────┬──────────┐
│ Metric       │ AI OV    │ Regular  │ Total    │
├──────────────┼──────────┼──────────┼──────────┤
│ Impressions  │ 45,000   │ 120,000  │ 165,000  │
│ Clicks       │ 2,700    │ 8,400    │ 11,100   │
│ CTR          │ 6.0%     │ 7.0%     │ 6.7%     │
│ Conversions  │ 189      │ 546      │ 735      │
│ Conv Rate    │ 7.0%     │ 6.5%     │ 6.6%     │
│ Revenue      │ $9,450   │ $27,300  │ $36,750  │
│ Spend        │ $2,700   │ $8,400   │ $11,100  │
│ ROAS         │ 3.5x     │ 3.25x    │ 3.3x     │
└──────────────┴──────────┴──────────┴──────────┘

洞察：
- AI Overview 广告 ROAS 更高（3.5x vs 3.25x）
- AI Overview 用户转化率更高（7.0% vs 6.5%）
- 原因：AI 推荐增强了信任度
```

---

## 案例 3：跨平台归因 — ChatGPT + Google

### 场景设定

**广告主：** HubSpot（CRM 软件）
**用户：** Sarah，市场总监，正在为公司选 CRM

---

### 完整用户旅程

```
┌─────────────────────────────────────────────────────────────┐
│ Day 1: ChatGPT 研究                                          │
├─────────────────────────────────────────────────────────────┤
│ Sarah 在 ChatGPT 问：                                        │
│ "中小企业的 CRM 推荐，需要营销自动化、邮件营销、              │
│  销售漏斗管理，预算 $100/月左右"                             │
│                                                             │
│ ChatGPT 回答并推荐 HubSpot                                   │
│                                                             │
│ Sarah 点击 HubSpot 广告                                      │
│ → utm_source=chatgpt                                        │
│ → 访问 hubspot.com/crm                                      │
│ → 浏览 15 分钟，下载白皮书                                   │
│ → 没有注册试用                                               │
└─────────────────────────────────────────────────────────────┘
                            ↓
┌─────────────────────────────────────────────────────────────┐
│ Day 3: Google 搜索                                           │
├─────────────────────────────────────────────────────────────┤
│ Sarah 搜索：                                                 │
│ "HubSpot CRM vs Salesforce 对比"                            │
│                                                             │
│ 点击 Google 广告                                             │
│ → utm_source=google                                         │
│ → 访问对比页面                                               │
│ → 浏览 10 分钟，离开                                         │
└─────────────────────────────────────────────────────────────┘
                            ↓
┌─────────────────────────────────────────────────────────────┐
│ Day 7: 直接访问                                              │
├─────────────────────────────────────────────────────────────┤
│ Sarah 直接输入 hubspot.com                                   │
│ → 注册免费试用                                               │
│ → 开始使用产品                                               │
└─────────────────────────────────────────────────────────────┘
                            ↓
┌─────────────────────────────────────────────────────────────┐
│ Day 14: 转化为付费客户                                       │
├─────────────────────────────────────────────────────────────┤
│ Sarah 升级到 Starter 计划                                    │
│ → $45/月                                                    │
│ → 6 个月后扩容到 Professional                               │
│ → $800/月                                                   │
└─────────────────────────────────────────────────────────────┘
```

---

### 归因分析对比

**不同归因模型的结果：**

| 归因模型 | ChatGPT 贡献 | Google 贡献 | 直接访问 贡献 |
|---------|-------------|-------------|--------------|
| **Last-Click** | 0% | 0% | 100% |
| **First-Click** | 100% | 0% | 0% |
| **Linear** | 33% | 33% | 33% |
| **Time-Decay** | 20% | 30% | 50% |
| **Position-Based (40/20/40)** | 40% | 20% | 40% |
| **Data-Driven** | ~35% | ~25% | ~40% |

**关键洞察：**
- Last-click 完全忽略了 ChatGPT 的作用
- ChatGPT 是"起点"，影响了用户旅程开始
- 需要使用多触点归因才能正确评估

---

### GA4 数据视图

**User Journey Report:**

```
User ID: user_12345 (Sarah)

┌──────────────────────────────────────────────────────────────┐
│ Session 1 (Day 1)                                            │
├──────────────────────────────────────────────────────────────┤
│ Source: chatgpt                                              │
│ Medium: conversational-ad                                    │
│ Campaign: comparison-intent-q2-2026                          │
│ Landing Page: /crm                                           │
│ Events:                                                      │
│   - page_view: /crm                                          │
│   - page_view: /features                                     │
│   - file_download: whitepaper-crm-guide.pdf                  │
│ Engagement Time: 15:32                                       │
└──────────────────────────────────────────────────────────────┘

┌──────────────────────────────────────────────────────────────┐
│ Session 2 (Day 3)                                            │
├──────────────────────────────────────────────────────────────┤
│ Source: google                                               │
│ Medium: cpc                                                  │
│ Campaign: brand-hubspot-vs-salesforce                        │
│ Landing Page: /compare/hubspot-vs-salesforce                 │
│ Events:                                                      │
│   - page_view: /compare/hubspot-vs-salesforce                │
│   - page_view: /pricing                                      │
│ Engagement Time: 10:15                                       │
└──────────────────────────────────────────────────────────────┤

┌──────────────────────────────────────────────────────────────┐
│ Session 3 (Day 7)                                            │
├──────────────────────────────────────────────────────────────┤
│ Source: (direct)                                             │
│ Medium: (none)                                               │
│ Landing Page: /                                              │
│ Events:                                                      │
│   - page_view: /                                             │
│   - sign_up (CONVERSION)                                     │
│   - first_touch_source: chatgpt  ← GA4 记录首次触点          │
└──────────────────────────────────────────────────────────────┘
```

---

### 计算真实 ROI

**数据驱动归因下的 ROI：**

```
客户价值：
├── 首次付费: $45/月
├── 6个月后: $800/月
├── 12个月 LTV: $45×6 + $800×6 = $4,270
└── 平均 LTV (同类客户): $3,500

广告投入：
├── ChatGPT Ads: $15 CPM × 10 impressions = $0.15
├── Google Ads: $2 CPC × 1 click = $2
└── 总投入: $2.15

归因分配（Data-Driven）：
├── ChatGPT: 35% × $3,500 = $1,225
├── Google: 25% × $3,500 = $875
└── Direct: 40% × $3,500 = $1,400

各渠道 ROAS：
├── ChatGPT: $1,225 / $0.15 = 8,167x
├── Google: $875 / $2 = 437x
└── 总体: $3,500 / $2.15 = 1,628x
```

---

## 案例 4：增量测试验证 ChatGPT Ads 效果

### 场景设定

**广告主：** 某在线教育平台
**问题：** ChatGPT Ads 投入 $100K/月，但直接 ROAS 只有 0.8x
**疑问：** ChatGPT Ads 真的有用吗？还是浪费钱？

---

### 增量测试设计

**Geo-Based Testing：**

```
选择 40 个 DMA（Designated Market Areas）：

测试组（20 个 DMA）：
├── 继续投放 ChatGPT Ads
├── 预算维持 $100K/月
└── 代表城市: LA, Chicago, Houston, Phoenix...

对照组（20 个 DMA）：
├── 完全停止 ChatGPT Ads
├── 其他广告渠道维持不变
└── 代表城市: Philadelphia, San Antonio, San Diego...

配对原则：
├── 历史销售趋势相似（R² > 0.9）
├── 人口结构相似
├── 季节性模式相似
└── 市场规模相似
```

---

### 测试执行

```
时间线：
├── Matching Period: 6 个月历史数据
├── Buffer Period: 2 周验证匹配质量
├── Test Period: 8 周
└── Analysis Period: 2 周
```

---

### 测试结果

```
┌──────────────────────────────────────────────────────────────┐
│ 增量测试结果                                                 │
├──────────────────────────────────────────────────────────────┤
│                                                              │
│ 测试组（有 ChatGPT Ads）：                                   │
│ ├── 8 周销售额: $2,450,000                                  │
│ └── 同比增长: +12%                                          │
│                                                              │
│ 对照组（无 ChatGPT Ads）：                                   │
│ ├── 8 周销售额: $2,180,000                                  │
│ └── 同比增长: +5%                                           │
│                                                              │
│ 增量销售额: $270,000                                         │
│ 增量提升: +12.4%                                             │
│                                                              │
│ ChatGPT Ads 投入: $100,000                                  │
│ iROAS: $270,000 / $100,000 = 2.7x                           │
│                                                              │
└──────────────────────────────────────────────────────────────┘
```

---

### 关键发现

**直接 ROAS vs 增量 ROAS：**

| 指标 | 值 | 说明 |
|------|-----|------|
| 直接 ROAS | 0.8x | 只看最后点击的转化 |
| 增量 ROAS (iROAS) | 2.7x | 真实贡献 |
| 低估倍数 | 3.4x | 直接 ROAS 严重低估 |

**原因：**
1. ChatGPT Ads 主要起"辅助"作用，不是最后点击
2. 用户在 ChatGPT 了解产品，几天后在 Google 搜索购买
3. Last-click 归因把功劳全给 Google

---

### 决策建议

```
基于测试结果：

1. 继续投放 ChatGPT Ads ✅
   - 真实 iROAS 是 2.7x，非常健康
   - 不要因为直接 ROAS 低就停止

2. 增加预算 +20% ✅
   - iROAS 仍有空间
   - 边际效益尚可

3. 优化策略：
   - 针对 "comparison-intent" 场景增加投放
   - 创建专属 Landing Page
   - 加强品牌搜索保护（避免被竞品抢走）

4. 测量策略：
   - 每季度做一次增量测试
   - 用结果校准 MMM 模型
```

---

## 总结：三平台追踪对比

### ChatGPT Ads

**追踪流程：**
```
1. 用户在对话中 → 广告触发（基于意图）
2. 用户点击 → URL 带 UTM 参数
3. GA4 捕获 → 记录来源和意图类别
4. 用户行为 → 站内追踪
5. 归因分析 → 需要数据驱动归因
6. 增量测试 → 验证真实贡献
```

**关键：**
- UTM 是核心（编码意图）
- 需要自建追踪体系
- 不要只看直接 ROAS
- 必须用增量测试验证

---

### Google AI Overviews

**追踪流程：**
```
1. 用户搜索 → 触发 AI Overview
2. 广告自动出现（来自现有 Google Ads）
3. 用户点击 → Google Ads 自动追踪
4. 转化记录 → 数据驱动归因
5. ROAS 计算 → Google Ads 后台直接看
```

**关键：**
- 无需额外配置
- 完全复用 Google Ads 体系
- 使用 Broad Match 覆盖长查询

---

### Perplexity

**2026年状态：**
- 暂停接受新广告主
- 无转化追踪
- 建议专注 AEO（被引用）

---

## 实操建议

### 如果你要开始投 ChatGPT Ads：

**Step 1: 设计 UTM 架构**
```
utm_source=chatgpt
utm_medium=conversational-ad
utm_campaign=[intent]-[time]
utm_term=[topic]
utm_content=[creative]
```

**Step 2: 配置 GA4**
- 创建自定义渠道组
- 设置数据驱动归因
- 配置转化事件

**Step 3: 创建专用 Landing Page**
- 承认来源
- 呼应用户需求
- 独立转化目标

**Step 4: 设计增量测试**
- Geo-based testing
- 8 周测试周期
- 计算 iROAS

**Step 5: 建立报告体系**
- 每周监测流量和转化
- 每月分析 LTV
- 每季度做增量测试
