# AI 广告追踪与测量研究报告

**研究日期：** 2026-03-29  
**研究人：** CC

---

## 一、业界各公司进展

### 1. OpenAI / ChatGPT Ads

**状态：** 2026年1月16日正式开始测试（US 用户，Free + Go tier）

**核心特点：**
- **Answer Independence 原则** — 广告不影响 AI 回答内容
- **Tinted Box 格式** — 视觉上与回答分离
- **Contextual Targeting** — 基于对话内容匹配广告，不是关键词
- **隐私优先** — 不共享对话内容给广告商

**测量现状：**
- 报告功能有限（主要是 impressions, clicks）
- 缺乏完整的转化追踪
- 需要 UTM + 自己的分析工具

**定价：**
- 高端 CPM（高于一般社交媒体）
- 有最低投入门槛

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

## 二、Incrementality Testing（增量测试）

### 什么是增量测试？

增量测试回答的核心问题是：**"如果我不投这个广告，会损失多少转化？"**

与传统归因不同，增量测试通过实验设计直接测量广告的真实贡献。

---

### 三种主要方法

#### 方法 1：A/B Testing（对照广告）

```
测试组：看到你的广告
对照组：看到公益广告（PSA）或空白广告
```

**优点：** 科学严谨  
**缺点：** 需要平台支持，浪费对照组曝光机会

---

#### 方法 2：Budget Holdout（预算暂停）

```
1. 选择测试市场 vs 对照市场
2. 测试市场暂停广告
3. 对比两组销售差异
```

**优点：** 简单直接  
**缺点：** 暂停期间可能损失收入

---

#### 方法 3：Geo-Based Testing（地理分层）⭐ 推荐

```
1. 选择相似的地理区域配对
2. 测试区域正常投放，对照区域暂停
3. 使用 Synthetic Control 或 DiD 分析增量
```

**优点：** 不需要用户级追踪，适合隐私时代  
**缺点：** 需要足够大的地理单元

---

### Geo-Based Incrementality Testing 详细操作指南

#### 核心原理

把"地理区域"作为实验单位，而不是"用户"。通过对比测试区域和对照区域的差异，测量广告的真实增量。

**为什么适合 AI 广告？**
- 不需要用户级追踪
- 不依赖 cookie / IDFA
- 不需要平台共享数据

---

#### Step 1: 定义目标

**示例问题：**
- "ChatGPT Ads 真的在驱动销售吗？"
- "如果暂停 Google Brand Search，会损失多少？"
- "YouTube 广告对线下销售有影响吗？"

**明确：**
- 测试的渠道/活动
- 主要 KPI（销售/转化/品牌搜索量）
- 预期检测的最小提升幅度

---

#### Step 2: 选择地理单元

**定义 Geo 单元：**

| 层级 | 示例 | 优缺点 |
|------|------|--------|
| ZIP Code | 邮编 | 太细，跨区域污染严重 |
| DMA | 210 个美国市场 | ✅ 推荐，边界清晰 |
| State | 50 个州 | 太粗，难以配对 |

**Wayfair 的做法：**
- 使用 210 个 geo（ZIP code 聚类）
- 每个 geo 边界清晰，减少跨区域污染
- 最大 geo（纽约）占 6.5% 市场份额

---

#### Step 3: 配对测试组和对照组

**关键原则：两组必须在历史表现上高度相似**

**匹配维度：**
- 历史销售趋势
- 人口统计特征
- 季节性模式
- 市场规模

**Wayfair 的方法 — Integer Optimization：**

```python
# 目标：找到一组 geo，其聚合指标最接近目标比例（如 15%）
# 每个 geo 有决策变量 X_i ∈ {0, 1}

minimize: |聚合份额 - 目标份额|
subject to: 
  - 市场份额匹配
  - 历史趋势匹配
  - 可选：排除/包含特定 geo
```

**匹配质量验证：**
- Pre-trend R² > 0.9（两组历史趋势高度相关）
- Buffer Period 观察 2-4 周稳定性

---

#### Step 4: 执行实验

**时间线：**

```
[Matching Period] → [Buffer Period] → [Evaluation Period]
   (6个月历史)        (2-4周验证)        (4-8周实验)
```

**执行要点：**
- 测试组：正常投放广告
- 对照组：暂停广告或保持 BAU
- 监控：预算消耗、跨区域污染、外部事件

**实验时长：**
- 最短：4 周
- 推荐：6-8 周
- 考虑因素：销售周期、季节性、统计功效

---

#### Step 5: 测量增量

**方法 1：Time-Based Regression（Google 推荐）**

```python
# 训练期：学习测试组和对照组的关系
# 测试期：预测"如果没有广告"的 counterfactual

y_test ~ β * y_control + ε

# 增量 = 实际值 - 预测值（counterfactual）
```

**方法 2：Synthetic Control（Meta GeoLift 推荐）**

```python
# 用多个对照区域加权组合，构造"合成测试区域"
# 权重由历史数据优化得出

synthetic_test = Σ w_i * control_region_i

# 增量 = 实际测试区域 - 合成测试区域
```

**方法 3：Difference-in-Differences（DiD）**

```python
# 比较"前后差异的差异"

Δ = (Test_post - Test_pre) - (Control_post - Control_pre)
```

---

#### Step 6: 计算核心指标

**1. Incremental Conversions（增量转化）**
```
Δ Conversions = Test_conversions - Control_conversions
```

**2. Incremental Lift %（增量提升率）**
```
Lift % = Δ Conversions / Counterfactual_conversions × 100
```

**3. Incremental ROAS (iROAS)**
```
iROAS = Incremental Revenue / Ad Spend

# iROAS > 1 表示盈利
```

**4. Incremental CPA (iCPA)**
```
iCPA = Ad Spend / Δ Conversions
```

---

#### 统计要求

| 要求 | 标准 |
|------|------|
| 统计功效 | ≥ 80% |
| 显著性水平 | p ≤ 0.05 |
| 历史数据 | ≥ 6 个月 |
| 数据频率 | 周级或日级 |
| Pre-trend R² | > 0.9 |

---

### 案例 1：Shinola（电商品牌）

**问题：** Last-click attribution 显示 Facebook Ads 表现差，不确定真实效果

**方法：** Geo-matched audience test（邮编级别）

**测试设计：**

| 组件 | 详情 |
|------|------|
| 对照组 | 未暴露广告的邮编 |
| 测试组 | 匹配的暴露广告邮编 |
| 时长 | 4 周 |
| 主要指标 | 增量转化提升 |

**结果：**
- **14.3% 增量转化提升**
- 平台报告**低估了 413%** 的真实效果
- 重新分配预算到 Facebook

---

### 案例 2：ServicePro（本地服务）

**问题：** Google Ads 每月花费 $25K，不确定是否真的带来新客户

**方法：** Geographic holdout test

**测试设计：**

| 组件 | 详情 |
|------|------|
| 时长 | 3 个月 |
| 对照区域 | 暂停广告的市场 |
| 测试区域 | 正常投放的市场 |
| 控制因素 | 人口统计、市场规模、季节性 |

**结果：**
- **40% 的线索是增量的**（不会自然转化）
- 增量收入：$100,000
- **ROI：400%**
- 继续投资 Google Ads，加强 SEO

---

### 案例 3：Grocery Chain（杂货连锁）

**问题：** 非品牌付费搜索广告花费大，效果不确定

**方法：** 在 12 个测试市场暂停广告

**结果：**
- **销售提升：0%**
- 结论：广告没有带来增量
- **重新分配预算到 CTV**

---

### 案例 4：SaaS Company（B2B 软件）

**问题：** 展示广告 ROAS 看起来不错，但怀疑被夸大

**方法：** Holdout test（对照组不看广告）

**结果：**
- 订阅提升：仅 **+1.2%**
- 实际 ROAS 比报告低 **62%**
- **转移 80% 预算到内容营销**

---

### 案例 5：Wayfair（家具电商）

**方法：** 整数优化 + Time-Based Regression

**创新点：**
- 用整数优化分配 geo，确保多指标平衡
- 使用 Buffer Period 验证稳定性
- 限制测试时长，避免过度精确导致假阳性

**经验教训：**
- 测试时长是关键参数（太长会提高假阳性率）
- Pre-test 数据长度需要调优
- 自然灾害等外部冲击可能中断测试

---

### 工具推荐

| 类型 | 工具 | 特点 |
|------|------|------|
| **一体化平台** | Lifesight, Haus, Liftlab, Measured | 端到端解决方案 |
| **开源工具** | Meta GeoLift, Google CausalImpact | 免费、可定制 |
| **平台原生** | Google Geo-Experiments, Meta Conversion Lift | 单渠道快速测试 |

---

### 增量测试 vs 归因模型 vs MMM

| 方法 | 回答的问题 | 时间维度 | 精度 |
|------|------------|----------|------|
| 增量测试 | "这个广告真的有用吗？" | 实验期 | 高（因果） |
| 归因模型 | "哪个渠道该得功劳？" | 回溯 | 中（相关） |
| MMM | "整体预算怎么分配？" | 长期 | 低（聚合） |

**最佳实践：三者结合**
- 增量测试验证单个渠道/活动
- MMM 提供宏观预算分配
- 归因模型用于日常优化

---

## 三、新 KPI 定义与测量方法

### 为什么需要新 KPI？

传统广告 KPI（CTR, CVR, ROAS）在 AI 广告场景下失效：

| 问题 | 原因 |
|------|------|
| CTR 不准确 | AI 广告不是"点击导向"，而是"影响导向" |
| CVR 无法追踪 | 用户可能几天后才在别的渠道转化 |
| ROAS 被夸大 | 归因模型把"本来就会转化"的用户也算进去了 |

---

### KPI 1：Conversation Engagement Rate (CER)

**定义：** 在对话中看到广告后，用户采取有意义行动的比例

**公式：**
```
CER = (点击 + 继续对话提及品牌 + 互动元素触发) / 曝光 × 100%
```

**为什么重要？**
- 衡量"影响"而不是"点击"
- 反映用户在对话中的真实参与

**测量方法：**

1. **点击追踪** — UTM 参数
2. **品牌搜索变化** — Google Trends / Search Console
3. **直接流量增长** — GA4 source=direct
4. **对话互动** — 平台提供的互动数据（如有）

**基准：**
- CER 1-3% 为正常
- CER > 5% 为优秀

---

### KPI 2：Contextual Relevance Score (CRS)

**定义：** 广告与对话语境的相关性评分（类似 Google Quality Score）

**为什么重要？**
- 高相关性 = 更好的用户体验 = 更高的转化潜力
- 影响平台是否展示你的广告

**测量方法：**
- 平台提供的评分（ChatGPT Ads 后续可能提供）
- 间接推断：CER 高 = 相关性好

---

### KPI 3：Assisted Conversion Rate

**定义：** 暴露于 AI 广告后，通过其他渠道转化的比例

**场景：**
```
用户在 ChatGPT 看到广告 → 没有点击 → 2天后直接访问网站 → 转化
```

**测量方法：**

1. **GA4 多触点归因**
   - 设置 14-30 天归因窗口
   - 创建 Exploration Report
   - 筛选 source=chatgpt 作为辅助触点

2. **品牌搜索增量**
   - 对比广告投放前后品牌搜索量
   - 控制季节性和其他因素

3. **直接流量增量**
   - 对比测试组 vs 对照组的直接访问

---

### KPI 4：Cost Per Engaged Session (CPES)

**定义：** 获得一个有意义互动会话的成本

**公式：**
```
CPES = 广告投入 / 有意义会话数
```

**"有意义会话"定义（可自定义）：**
- 访问 > 1 个页面
- 停留 > 60 秒
- 完成微转化（加入购物车、填写表单、预约试用等）

**测量步骤：**

1. 在 GA4 创建自定义细分（Segment）
2. 定义"有意义会话"条件
3. 计算从 ChatGPT Ads 来的会话数
4. 用广告投入除以会话数

**对比基准：**
- CPES vs CPC（看是否更精准）
- CPES vs 其他渠道

---

### KPI 5：Brand Lift Index

**定义：** 品牌认知/偏好因广告产生的变化

**测量方法：**

**方法 A：品牌搜索量变化**
```
1. 建立 baseline：投放前 30 天品牌搜索量
2. 监测投放期间搜索量变化
3. 控制季节性、竞品活动等外部因素
4. 计算增量百分比
```

**方法 B：问卷调查**
```
1. 暴露组：看到广告的用户
2. 未暴露组：没看到广告的用户
3. 问同样的问题：
   - 你听说过这个品牌吗？
   - 你会考虑购买吗？
4. 计算品牌提升 = 暴露组 - 未暴露组
```

**工具：**
- Google Brand Lift（如有 Google Ads 投放）
- 第三方调研平台（SurveyMonkey, Lucid）

---

### KPI 6：Share of Assistant Visibility (SAV)

**定义：** 在相关查询中，你的品牌被 AI 提及的占比

**为什么重要？**
- 反映品牌在 AI 界面的"可见度"
- 对应传统搜索的"Share of Voice"

**测量方法：**

1. **定期查询测试**
   - 准备 20-50 个相关问题
   - 每周查询，记录是否提及你的品牌
   - 计算提及率

2. **竞品对比**
   - 同样查询，记录竞品提及率
   - 计算 SAV = 你的提及 / (你的提及 + 竞品提及)

**示例：**
```
问题："推荐项目管理软件"
结果：Asana, Monday, Trello 被提及
你的品牌 Notion 未被提及 → SAV = 0%

问题："适合远程团队的协作工具"
结果：Notion, Slack 被提及
你的品牌 Notion 被提及 → SAV 提升
```

---

### KPI 7：Tier-Segmented Performance

**定义：** 分层追踪 Free vs Go tier 用户的表现

**为什么重要？**
- Go tier 用户（$8/月）更投入
- 不同 tier 用户行为不同

**测量方法：**

1. 在 UTM 中加入 tier 参数（如果平台支持传递）
2. 在 GA4 中分层分析
3. 分别计算 CER, CVR, CPES

**预期差异：**
| 指标 | Free Tier | Go Tier |
|------|-----------|---------|
| 曝光量 | 高 | 低 |
| CER | 低 | 高 |
| CVR | 低 | 高 |
| 适合 | 品牌曝光 | 转化导向 |

---

### KPI 8：Lifetime Value Cohort Analysis

**定义：** 追踪 AI 广告获取客户的长期价值

**为什么重要？**
- 初次转化可能低，但 LTV 可能高
- 不同渠道的客户 LTV 不同

**测量步骤：**

1. 在 CRM 中标记来源
   ```
   source: chatgpt-ads
   acquisition_date: 2026-03-29
   ```

2. 追踪时间节点
   - 30/60/90/180/365 天 LTV

3. 对比其他渠道
   - ChatGPT Ads 客户 vs Google Ads 客户
   - 哪个 LTV 更高？

**发现示例：**
```
ChatGPT Ads 客户：
- 30 天 LTV: $50
- 90 天 LTV: $150
- 365 天 LTV: $400

Google Ads 客户：
- 30 天 LTV: $80
- 90 天 LTV: $180
- 365 天 LTV: $350

结论：ChatGPT Ads 客户 LTV 增长更快
```

---

### 新 KPI 实施框架

**阶段 1：基础（立即实施）**
- UTM 追踪
- GA4 配置
- 品牌搜索量 baseline

**阶段 2：进阶（1-3 个月）**
- 多触点归因设置
- CPES 计算
- Cohort 分析

**阶段 3：高级（3-6 个月）**
- 增量测试
- Brand Lift 调研
- SAV 监测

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

## 四、UTM 基础知识

### 什么是 UTM？

UTM (Urchin Tracking Module) 是 URL 参数，用于追踪流量来源。

---

### AI 广告推荐的 UTM 结构

```
utm_source=chatgpt
utm_medium=paid-ai
utm_campaign=[活动名称]
utm_content=[创意版本]
utm_term=[意图类别]
```

**示例：**
```
https://yoursite.com/product?
  utm_source=chatgpt&
  utm_medium=paid-ai&
  utm_campaign=commercial-intent-q1&
  utm_content=headline-a&
  utm_term=transactional
```

---

### 推荐的意图类别

| utm_term | 含义 |
|----------|------|
| `informational` | 用户在了解/学习 |
| `commercial` | 用户在比较选项 |
| `transactional` | 用户准备购买 |
| `navigational` | 用户在找特定品牌 |

---

### UTM 在 GA4 中的配置

1. 在广告 URL 中加入 UTM 参数
2. GA4 自动识别并分组
3. 创建 Exploration Report，按 `source/medium` 筛选
4. 设置 14-30 天归因窗口

---

## 五、实践建议

### 对于 ChatGPT Ads

1. **建立追踪基础设施**
   - 配置 UTM
   - 设置 GA4 多触点归因
   - 建立品牌搜索量基线

2. **设计增量测试**
   - 选择配对地理市场
   - 运行 30 天对照实验
   - 计算增量贡献

3. **使用新 KPI**
   - 不要只看 CTR
   - 关注 CER, CPES, Assisted Conversion
   - 追踪 LTV

### 对于 Gemini Ads

1. **复用现有 Google Ads 基础设施**
2. **关注 AI Overview placements 表现**
3. **结合 Performance Max 跨渠道优化**

---

## 六、关键洞察

1. **"无法证明" ≠ "无效"**
   - AI 广告可能确实在影响用户，只是追踪工具不完善
   - 需要自己建立测量框架

2. **隐私优先是大趋势**
   - 增量测试会越来越重要
   - 用户级追踪越来越难

3. **早期窗口期**
   - ChatGPT Ads 竞争低、CPC 低
   - 先进入者有学习优势

4. **对话式广告改变营销逻辑**
   - 从"关键词"到"对话场景"
   - 从"点击"到"影响"

---

## 参考来源

### 核心文章

1. **Adventure PPC - ChatGPT Ads vs Gemini Ads 2026**
   - URL: https://www.adventureppc.com/blog/chatgpt-ads-vs-gemini-ads-2026-comparing-google-and-openai-ai-search-advertising
   - 要点：ChatGPT Ads vs Gemini Ads 对比、定价、适合场景

2. **Adventure PPC - 10 ChatGPT Ads Reporting Metrics Every Advertiser Must Track in 2026**
   - URL: https://www.adventureppc.com/blog/10-chatgpt-ads-reporting-metrics-every-advertiser-must-track-in-2026
   - 要点：新 KPI 定义（CER, CRS, CPES, Brand Lift 等）

3. **ALM Corp - OpenAI Ads Measurement Explained**
   - URL: https://almcorp.com/blog/openai-ads-measurement-chatgpt-advertisers-cant-prove-roi/
   - 要点：测量挑战、归因差距、建议方案

4. **SegmentStream - Incrementality Measurement Guide**
   - URL: https://segmentstream.com/blog/articles/incrementality-measurement-guide
   - 要点：增量测试方法论、三种方法对比

5. **Lifesight - Geo-Based Incrementality Testing**
   - URL: https://lifesight.io/blog/geo-based-incrementality-testing/
   - 要点：Geo-Based 测试详细步骤、实施指南

6. **Wayfair Tech Blog - How Wayfair Uses Geo Experiments to Measure Incrementality**
   - URL: https://www.aboutwayfair.com/careers/tech-blog/how-wayfair-uses-geo-experiments-to-measure-incrementality
   - 要点：Integer Optimization 设计、Time-Based Regression、验证框架

7. **Growth-onomics - 3 Case Studies on Incrementality Testing in Marketing**
   - URL: https://growth-onomics.com/3-case-studies-on-incrementality-testing-in-marketing/
   - 要点：Shinola 案例（+14.3% 转化）、ServicePro 案例（400% ROI）、SaaS 案例

8. **Google Business - Use incrementality testing for effective marketing measurement**
   - URL: https://www.thinkwithgoogle.com/intl/en-emea/marketing-strategies/data-and-measurement/incrementality-testing/
   - 要点：增量测试最佳实践、Google 视角

9. **Triple Whale - A Guide to Incrementality Testing Methods**
   - URL: https://www.triplewhale.com/blog/incrementality-testing
   - 要点：A/B Testing、Budget Holdout、Geo-Based Testing 方法对比
