# AI 广告完整指南 2026

**研究日期：** 2026-03-29  
**研究人：** CC  
**版本：** v1.0（整合版）

---

## 目录

1. [业界各公司进展](#一业界各公司进展)
2. [定向机制与推荐算法](#二定向机制与推荐算法)
3. [追踪方法](#三追踪方法)
4. [增量测试](#四增量测试)
5. [新 KPI 定义](#五新-kpi-定义)
6. [实施路线图](#六实施路线图)
7. [参考来源](#七参考来源)

---

## 一、业界各公司进展

### 1. OpenAI / ChatGPT Ads

**状态：** 2026年1月16日正式开始测试（US 用户，Free + Go tier）

**核心特点：**
- **Answer Independence 原则** — 广告不影响 AI 回答内容
- **Tinted Box 格式** — 视觉上与回答分离
- **Contextual Targeting** — 基于对话内容匹配广告，不是关键词
- **隐私优先** — 不共享对话内容给广告商

**定向机制：**
- 不是关键词竞价，是"语境匹配"
- Intent-Signal Targeting（意图信号定向）
- Contextual Conversation Targeting（对话语境定向）
- Tier-Based Segmentation（Free vs Go 用户分层）

**测量现状：**
- 报告功能有限（主要是 impressions, clicks）
- 缺乏完整的转化追踪
- 需要 UTM + 自己的分析工具

**定价：**
- 高端 CPM（约 $60 CPM）
- 最低投入门槛约 $200K
- 当前为企业级渠道，非自助服务

**适合的广告主：**
- B2B SaaS / 专业服务 / 教育 / 家政服务
- 不适合：依赖精确 ROAS 的电商

---

### 2. Google Gemini Ads

**状态：** 已规模化，通过 AI Overviews 集成

**核心特点：**
- **无缝集成** — 复用现有 Google Ads 基础设施
- **Performance Max** — 自动跨 Search/Display/YouTube/AI 界面投放
- **成熟数据** — 20 年的用户行为数据
- **精准定向** — 关键词 + 受众 + 人口统计 + 行为

**测量优势：**
- GA4 + Google Ads 转化追踪
- 数据驱动归因模型
- 成熟的 ROAS 优化

**定价：**
- 竞价拍卖，热门类目 CPC 高

---

### 3. Perplexity Ads

**状态：** 最早尝试 LLM 广告的平台之一

**核心特点：**
- **Sponsored Related Questions** — 非侵入式
- **隐私声明** — 不共享用户个人信息
- **必须用 Incrementality 方法测量**

---

### 4. 对比总结

| 维度 | ChatGPT Ads | Gemini Ads | Perplexity |
|------|-------------|------------|------------|
| 状态 | 测试阶段 | 规模化 | 早期 |
| 定向方式 | 对话语境 | 关键词+受众 | 对话语境 |
| 测量成熟度 | 低 | 高 | 低 |
| 隐私保护 | 高 | 中 | 高 |
| 竞争程度 | 低 | 高 | 低 |
| 适合场景 | 品牌曝光/研究阶段 | 转化导向 | 品牌曝光 |

---

## 二、定向机制与推荐算法

### 核心问题：推荐算法在 AI 广告中还有用吗？

**答案：有用，但定位变了**

传统推荐算法依赖**用户历史行为**，AI 广告依赖**对话上下文**。这是两种完全不同的逻辑。

---

### 传统 vs AI 广告的定向逻辑

| 维度 | 传统推荐算法 | AI 对话广告 |
|------|-------------|-------------|
| **数据来源** | 用户历史行为（点击、购买、浏览） | 当前对话内容 |
| **定向方式** | Behavioral Targeting | Contextual Targeting |
| **隐私风险** | 高（需要追踪用户） | 低（不依赖用户数据） |
| **精度** | 高（个性化） | 中（语境相关） |
| **典型平台** | Google / Meta / Amazon | ChatGPT / Perplexity |

---

### ChatGPT Ads 的四种定向机制

#### 1. Intent-Signal Targeting（意图信号定向）

**原理：** 读取当前对话的意图，而不是历史行为

**示例：**
```
用户问："远程团队 12 人用什么项目管理工具？"
    ↓
意图信号：团队规模、远程工作、项目管理、决策阶段
    ↓
广告匹配：Asana、Monday 等项目管理软件
```

**为什么比关键词更精准？**
- 关键词只能捕捉"项目管理"
- 意图信号捕捉了"团队规模"、"远程工作"、"决策阶段"

---

#### 2. Contextual Conversation Targeting（对话语境定向）

**原理：** 分析整个对话线程，不只是最后一个问题

**特点：**
- 语境随对话演化
- 理解对话轨迹，不是孤立查询

**实践建议：**
- 建立话题集群地图
- 为不同对话阶段设计不同创意

---

#### 3. Tier-Based Segmentation（分层定向）

| Tier | 特点 | 适合场景 |
|------|------|----------|
| **Free** | 用户量大、更广泛 | 品牌曝光、大众产品 |
| **Go ($8/月)** | 技术前沿、愿意付费 | B2B、专业服务、转化导向 |

---

#### 4. Answer Independence 原则

**核心：** 广告不影响 AI 回答内容

**对广告主的意义：**
- 广告出现在独立区域，不嵌入回答
- 用户信任 AI 回答，广告需保持诚实
- 过度营销会被用户拒绝

---

### Behavioral vs Contextual Targeting 对比

#### Behavioral Targeting（行为定向）

**原理：** 根据用户过去的行为预测未来需求

**数据类型：**
- 浏览历史
- 购买记录
- 搜索历史
- 社交媒体活动

**优点：**
- 高度个性化
- 转化率高

**缺点：**
- 隐私风险
- 依赖 Cookie（即将消失）
- 可能"过时"（用户现在的意图 ≠ 过去的行为）

---

#### Contextual Targeting（语境定向）

**原理：** 根据当前内容/对话匹配广告

**三种方法：**
| 方法 | 说明 |
|------|------|
| **Keyword** | 关键词匹配 |
| **Category** | 页面类别匹配 |
| **Semantic** | AI 理解内容语义 |

**优点：**
- 隐私友好
- 实时相关
- 不依赖 Cookie

**缺点：**
- 个性化程度低
- 依赖内容质量

---

### 推荐算法在 AI 广告生态中的位置

| 位置 | 推荐算法的作用 |
|------|----------------|
| **AI 平台内部** | ❌ 不适用（平台不共享用户数据） |
| **广告主网站** | ✅ 适用（用户点击后，可以个性化推荐） |
| **转化后体验** | ✅ 适用（根据用户行为推荐相关产品） |
| **CRM/LTV** | ✅ 适用（分析用户价值，优化投放） |

**关键洞察：**
- AI 平台负责"把对的人带到你的网站"
- 你负责"在他们到达后提供个性化体验"

---

### 未来趋势：Contextual + Behavioral 结合

```
第一层（AI 平台）：Contextual Targeting
    ↓ 把相关用户带到你的网站
第二层（你的网站）：Behavioral + Recommendation
    ↓ 个性化体验，提升转化
第三层（CRM/LTV）：Long-term Value Analysis
    ↓ 识别高价值用户，优化投放
```

---

### 对 DS/MLE 的启示

如果你是负责推荐系统的 DS/MLE：

1. **推荐算法不会消失**
   - 但场景从"广告平台"转移到"广告主侧"

2. **新技能需求**
   - Contextual targeting（语义理解）
   - Intent signal analysis
   - Attribution modeling for AI ads

3. **数据策略变化**
   - 第一方数据更重要
   - Server-side tracking
   - Incrementality testing

---

## 三、追踪方法

### 为什么 AI 广告追踪这么难？

| 挑战 | 说明 |
|------|------|
| **对话连续性** | 一个对话可能有 15 条消息，传统分析只看到"一次访问" |
| **异步转化** | 用户可能保存对话，几天后才转化 |
| **跨设备** | 手机开始对话，电脑上完成转化 |
| **隐私限制** | Perplexity / ChatGPT 不共享用户数据 |

---

### 追踪基础设施搭建

#### Layer 1：UTM 参数架构

**基础结构：**
```
utm_source=chatgpt
utm_medium=paid-ai
utm_campaign=[活动名称]
utm_content=[创意版本]
utm_term=[意图类别]
```

**高级结构（对话感知）：**
```
utm_source=chatgpt
utm_medium=paid-ai
utm_campaign=commercial-intent-q1-2026
utm_content=headline-a-benefit-focused
utm_term=transactional
utm_context=product_comparison
utm_depth=5
utm_competitive=multi_vendor
```

**意图类别定义：**

| utm_term | 含义 | 用户行为 |
|----------|------|----------|
| `informational` | 学习/了解 | "什么是项目管理软件？" |
| `commercial` | 比较/评估 | "Asana 和 Monday 哪个更好？" |
| `transactional` | 准备购买 | "Asana 企业版多少钱？" |
| `navigational` | 找品牌 | "Asana 登录入口" |

---

#### Layer 2：GA4 配置

**Step 1：创建自定义渠道组**
- GA4 → Admin → Data Settings → Channel Groups
- 创建 "ChatGPT Ads" 渠道
- 条件：`source = chatgpt` AND `medium = paid-ai`

**Step 2：设置数据驱动归因**
- GA4 → Admin → Attribution Settings
- Attribution model: Data-driven
- Lookback window: 30 days

**Step 3：创建 Exploration Report**
- GA4 → Explore → Blank
- Dimensions: Session source, Session medium, Campaign
- Metrics: Sessions, Conversions, Revenue, Engagement rate
- Filter: `Session source = chatgpt`

---

#### Layer 3：Server-Side Tracking

**架构：**
```
ChatGPT Ad → Your Website → Your Server → Data Warehouse
                                    ↓
                              GA4 / CRM (via API)
```

**技术栈：**
- Google Tag Manager Server-Side
- 或自建 API endpoint
- 数据存储：BigQuery / Snowflake

---

#### Layer 4：CRM 集成

**目标：** 对话上下文流入客户记录

**Salesforce 字段示例：**

| 字段名 | 类型 | 用途 |
|--------|------|------|
| Lead_Source_Detail__c | Text(255) | chatgpt_ads |
| Campaign__c | Text(255) | 活动名称 |
| Conversation_Intent__c | Picklist | informational/commercial/transactional |
| Conversation_Depth__c | Number | 对话深度 |

---

### 五种追踪方法对比

| 方法 | 原理 | 优点 | 缺点 |
|------|------|------|------|
| **UTM + GA4** | 点击时带参数 | 简单、免费 | 只追踪点击 |
| **品牌搜索量** | 看广告 → 搜品牌 | 捕捉不点击的曝光 | 代理指标 |
| **直接流量** | 看广告 → 直接访问 | 补充曝光影响 | 难以精确归因 |
| **增量测试** | 对照实验 | 唯一证明因果关系 | 需要时间和预算 |
| **API Tracking** | 平台发事件 | 最完整 | 平台尚未完全支持 |

---

## 四、增量测试

### 什么是增量测试？

增量测试回答的核心问题是：**"如果我不投这个广告，会损失多少转化？"**

与传统归因不同，增量测试通过实验设计直接测量广告的真实贡献。

---

### 三种主要方法

| 方法 | 原理 | 优点 | 缺点 |
|------|------|------|------|
| **A/B Testing** | 对照组看公益广告 | 科学严谨 | 需要平台支持 |
| **Budget Holdout** | 暂停广告对比差异 | 简单直接 | 可能损失收入 |
| **Geo-Based Testing** ⭐ | 地理分层对照 | 不需要用户级追踪 | 需要足够大的地理单元 |

---

### Geo-Based Incrementality Testing 详细操作

#### Step 1: 定义目标

**示例问题：**
- "ChatGPT Ads 真的在驱动销售吗？"
- "如果暂停 Google Brand Search，会损失多少？"

---

#### Step 2: 选择地理单元

| 层级 | 示例 | 优缺点 |
|------|------|--------|
| ZIP Code | 邮编 | 太细，跨区域污染严重 |
| DMA ⭐ | 210 个美国市场 | 边界清晰，推荐 |
| State | 50 个州 | 太粗，难以配对 |

---

#### Step 3: 配对测试组和对照组

**关键原则：** 两组必须在历史表现上高度相似

**匹配维度：**
- 历史销售趋势
- 人口统计特征
- 季节性模式
- 市场规模

**匹配质量验证：**
- Pre-trend R² > 0.9

---

#### Step 4: 执行实验

**时间线：**
```
[Matching Period] → [Buffer Period] → [Evaluation Period]
   (6个月历史)        (2-4周验证)        (4-8周实验)
```

---

#### Step 5: 测量增量

**三种测量方法：**

| 方法 | 说明 |
|------|------|
| **Time-Based Regression** | 预测 counterfactual |
| **Synthetic Control** | 加权组合对照区域 |
| **Difference-in-Differences** | 比较前后差异的差异 |

---

#### Step 6: 计算核心指标

```
Incremental Conversions = Test - Control

Incremental Lift % = Δ / Counterfactual × 100

iROAS = Incremental Revenue / Ad Spend

iCPA = Ad Spend / Δ Conversions
```

---

### 真实案例

| 案例 | 行业 | 方法 | 结果 |
|------|------|------|------|
| **Shinola** | 电商 | Geo-matched test | +14.3% 转化，低估 413% |
| **ServicePro** | 本地服务 | Geographic holdout | 40% 增量线索，400% ROI |
| **Grocery Chain** | 杂货 | 暂停测试 | 0% 提升，预算重分配 |
| **SaaS Company** | B2B | Holdout test | 仅 +1.2%，转移 80% 预算 |
| **Wayfair** | 家具 | Integer Optimization | 建立验证框架 |

---

### 增量测试 vs 归因模型 vs MMM

| 方法 | 回答的问题 | 时间维度 | 精度 |
|------|------------|----------|------|
| 增量测试 | "这个广告真的有用吗？" | 实验期 | 高（因果） |
| 归因模型 | "哪个渠道该得功劳？" | 回溯 | 中（相关） |
| MMM | "整体预算怎么分配？" | 长期 | 低（聚合） |

**最佳实践：三者结合**

---

## 五、新 KPI 定义

### 为什么需要新 KPI？

| 问题 | 原因 |
|------|------|
| CTR 不准确 | AI 广告不是"点击导向"，而是"影响导向" |
| CVR 无法追踪 | 用户可能几天后才在别的渠道转化 |
| ROAS 被夸大 | 归因模型把"本来就会转化"的用户也算进去了 |

---

### 8 个新 KPI

| KPI | 定义 | 测量方法 |
|-----|------|----------|
| **CER** | 对话互动率 | UTM + 品牌搜索 + 直接流量 |
| **CRS** | 语境相关性评分 | 平台提供或间接推断 |
| **Assisted Conversion** | 辅助转化率 | GA4 多触点归因 |
| **CPES** | 有效会话成本 | 自定义细分 |
| **Brand Lift** | 品牌提升指数 | 搜索量 + 问卷 |
| **SAV** | AI 可见度 | 定期查询测试 |
| **Tier Performance** | 分层表现 | Free vs Go 分层分析 |
| **LTV Cohort** | 长期价值 | CRM 标记追踪 |

---

### KPI 选择矩阵

| 目标 | 推荐 KPI |
|------|----------|
| 品牌曝光 | CER, SAV, Brand Lift |
| 直接转化 | Assisted Conversion, iROAS |
| 用户质量 | LTV Cohort, CPES |
| 广告效率 | CPES, Incremental CPA |
| 长期影响 | Brand Lift, LTV |

---

## 六、实施路线图

### 第一阶段：基础设施（1-2 周）

- [ ] 配置 UTM 参数结构
- [ ] GA4 创建 ChatGPT Ads 渠道组
- [ ] GA4 启用数据驱动归因
- [ ] 建立 baseline（品牌搜索、直接流量）

### 第二阶段：数据整合（2-4 周）

- [ ] CRM 创建自定义字段
- [ ] 配置表单传递 UTM 参数
- [ ] 测试 Lead 创建包含对话上下文

### 第三阶段：测量体系（持续）

- [ ] 每周监测品牌搜索量
- [ ] 每周监测直接流量
- [ ] 每月生成归因对账报告
- [ ] 季度 LTV Cohort 分析

### 第四阶段：增量验证（3-6 个月）

- [ ] 设计 Geo-Based Incrementality Test
- [ ] 运行 30-60 天实验
- [ ] 计算增量贡献
- [ ] 验证/调整归因模型

---

## 七、参考来源

### 核心文章

1. **Adventure PPC - ChatGPT Ads vs Gemini Ads 2026**
   - URL: https://www.adventureppc.com/blog/chatgpt-ads-vs-gemini-ads-2026-comparing-google-and-openai-ai-search-advertising
   - 要点：ChatGPT Ads vs Gemini Ads 对比、定价、适合场景

2. **Adventure PPC - 8 ChatGPT Ads Audience Targeting Techniques You Should Master in 2026**
   - URL: https://www.adventureppc.com/blog/8-chatgpt-ads-audience-targeting-techniques-you-should-master-in-2026
   - 要点：Intent-Signal Targeting、Tier-Based Segmentation、Contextual Conversation Targeting

3. **Adventure PPC - 10 ChatGPT Ads Reporting Metrics Every Advertiser Must Track in 2026**
   - URL: https://www.adventureppc.com/blog/10-chatgpt-ads-reporting-metrics-every-advertiser-must-track-in-2026
   - 要点：新 KPI 定义（CER, CRS, CPES, Brand Lift 等）

4. **Adventure PPC - ChatGPT Ads Attribution: Tracking the Customer Journey in 2026**
   - URL: https://www.adventureppc.com/blog/chatgpt-ads-attribution-tracking-the-customer-journey-in-2026
   - 要点：对话连续性、跨设备追踪、第一方数据架构

5. **Commit Agency - Inside ChatGPT Ads: Formats, Targeting and Costs Explained**
   - URL: https://commitagency.com/insights/inside-chatgpt-ads-formats-targeting-and-costs-explained/
   - 要点：广告格式、定向机制、定价、Answer Independence

6. **Seekr - Contextual vs Behavioral Targeting: What's the Difference?**
   - URL: https://www.seekr.com/resource/contextual-vs-behavioral-targeting/
   - 要点：Contextual vs Behavioral 对比、优缺点、适用场景

7. **Lifesight - Geo-Based Incrementality Testing**
   - URL: https://lifesight.io/blog/geo-based-incrementality-testing/
   - 要点：Geo-Based 测试详细步骤、实施指南

8. **Wayfair Tech Blog - How Wayfair Uses Geo Experiments to Measure Incrementality**
   - URL: https://www.aboutwayfair.com/careers/tech-blog/how-wayfair-uses-geo-experiments-to-measure-incrementality
   - 要点：Integer Optimization 设计、Time-Based Regression、验证框架

9. **Growth-onomics - 3 Case Studies on Incrementality Testing in Marketing**
   - URL: https://growth-onomics.com/3-case-studies-on-incrementality-testing-in-marketing/
   - 要点：Shinola 案例（+14.3%）、ServicePro 案例（400% ROI）、SaaS 案例

10. **ALM Corp - OpenAI Ads Measurement Explained**
    - URL: https://almcorp.com/blog/openai-ads-measurement-chatgpt-advertisers-cant-prove-roi/
    - 要点：测量挑战、归因差距、建议方案

11. **SegmentStream - Incrementality Measurement Guide**
    - URL: https://segmentstream.com/blog/articles/incrementality-measurement-guide
    - 要点：增量测试方法论、三种方法对比

---

### 补充资源

- Google Business: Use incrementality testing for effective marketing measurement
- Triple Whale: A Guide to Incrementality Testing Methods
- OpenAI Help Center: Ads in ChatGPT
