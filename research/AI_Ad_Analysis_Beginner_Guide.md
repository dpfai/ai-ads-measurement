# AI 广告数据分析：新人入门指南

## 一、分析框架：从问题到数据

### 先问自己：我想回答什么问题？

| 问题层级 | 具体问题 | 需要的数据 |
|---------|---------|-----------|
| **L1: 有没有效果？** | ChatGPT Ads 真的在驱动销售吗？ | 增量测试数据 |
| **L2: 有多好？** | ChatGPT 的 ROAS 是多少？ | 广告花费 + 转化数据 |
| **L3: 为什么好/不好？** | 哪些意图类别的转化率高？ | UTM + 用户行为 |
| **L4: 如何优化？** | 应该把预算分配到哪里？ | MMM + 增量测试 |

**建议从 L2 开始**（有足够数据后再做 L1 和 L4）

---

## 二、数据获取清单

### 必需数据（优先级 1）

| 数据类型 | 来源 | 关键字段 | 用途 |
|---------|------|---------|------|
| **广告花费** | 广告平台 | date, campaign, spend, impressions, clicks | 计算 CPM, CPC, CTR |
| **网站流量** | GA4 | date, source, medium, sessions, users | 追踪流量来源 |
| **转化数据** | GA4/CRM | date, source, conversions, revenue | 计算 ROAS |

### 重要数据（优先级 2）

| 数据类型 | 来源 | 关键字段 | 用途 |
|---------|------|---------|------|
| **用户行为** | GA4 | page_views, engagement_time, bounce_rate | 理解用户质量 |
| **UTM 参数** | GA4 | utm_campaign, utm_term, utm_content | 细分分析 |
| **CRM 数据** | Salesforce/HubSpot | lead_source, pipeline_stage, LTV | 长期价值追踪 |

### 高级数据（优先级 3）

| 数据类型 | 来源 | 关键字段 | 用途 |
|---------|------|---------|------|
| **地理数据** | GA4/MMM | DMA, region, sales_by_geo | Geo-based 增量测试 |
| **竞品数据** | 第三方工具 | competitor_spend, share_of_voice | 市场分析 |
| **品牌数据** | Google Trends | search_volume, brand_mentions | 品牌影响测量 |

---

## 三、数据获取：具体操作步骤

### Step 1: 从 GA4 导出数据

**方法 1: GA4 UI 导出**

```
GA4 → Reports → Traffic acquisition

筛选条件：
- Session source = chatgpt

导出维度：
- Date
- Session source
- Session medium
- Campaign
- UTM term
- UTM content

导出指标：
- Sessions
- Users
- Conversions
- Revenue
- Engagement rate
- Average session duration
```

**方法 2: GA4 Data API（推荐）**

```python
from google.analytics.data_v1beta import BetaAnalyticsDataClient
from google.analytics.data_v1beta.types import (
    RunReportRequest,
    Dimension,
    Metric,
    DateRange,
)

def get_chatgpt_data(property_id, start_date, end_date):
    client = BetaAnalyticsDataClient()
    
    request = RunReportRequest(
        property=f"properties/{property_id}",
        dimensions=[
            Dimension(name="date"),
            Dimension(name="sessionSource"),
            Dimension(name="sessionMedium"),
            Dimension(name="campaignName"),
        ],
        metrics=[
            Metric(name="sessions"),
            Metric(name="users"),
            Metric(name="conversions"),
            Metric(name="totalRevenue"),
            Metric(name="engagementRate"),
        ],
        date_ranges=[DateRange(start_date=start_date, end_date=end_date)],
        dimension_filter={
            "filter": {
                "field_name": "sessionSource",
                "string_filter": {"value": "chatgpt"}
            }
        }
    )
    
    response = client.run_report(request)
    return response
```

---

### Step 2: 从广告平台导出数据

**ChatGPT Ads Manager（如果已开放）：**

```
ChatGPT Ads Manager → Reports

导出维度：
- Date
- Campaign
- Ad group
- Creative

导出指标：
- Impressions
- Clicks
- Spend
- CTR
- CPC
```

**Google Ads（AI Overviews）：**

```
Google Ads → Reports → Predefined Reports

筛选：
- Placement contains "AI Overviews"

导出：
- Campaign
- Impressions
- Clicks
- Cost
- Conversions
- Revenue
```

---

### Step 3: 从 CRM 导出数据

**Salesforce 示例：**

```sql
-- SOQL 查询
SELECT 
    Id,
    LeadSource,
    Lead_Source_Detail__c,
    Conversation_Intent__c,
    CreatedDate,
    ConvertedDate,
    Amount,
    Pipeline_Stage__c
FROM Lead
WHERE LeadSource = 'ChatGPT Ads'
AND CreatedDate >= 2026-01-01
```

**HubSpot 示例：**

```
HubSpot → Reports → Custom Report Builder

对象: Contact / Deal
属性: 
- Lead source
- Campaign
- Create date
- Close date
- Deal amount

筛选: Lead source = ChatGPT Ads
```

---

## 四、数据整合：建立统一数据表

### 推荐结构：BigQuery 数据仓库

**表 1: 广告花费表 (ad_spend)**

```sql
CREATE TABLE ad_spend AS
SELECT
    date,
    platform,          -- 'chatgpt', 'google', 'meta'
    campaign,
    spend,
    impressions,
    clicks
FROM ad_platform_data
```

**表 2: 网站流量表 (web_traffic)**

```sql
CREATE TABLE web_traffic AS
SELECT
    date,
    source,            -- 'chatgpt', 'google', 'direct'
    medium,            -- 'conversational-ad', 'cpc', 'organic'
    campaign,
    sessions,
    users,
    page_views,
    engagement_time
FROM ga4_export
```

**表 3: 转化表 (conversions)**

```sql
CREATE TABLE conversions AS
SELECT
    date,
    source,
    medium,
    campaign,
    conversion_type,   -- 'purchase', 'signup', 'lead'
    conversion_value,
    user_id
FROM ga4_conversions
```

**表 4: CRM 表 (crm_data)**

```sql
CREATE TABLE crm_data AS
SELECT
    lead_id,
    lead_source,
    campaign,
    create_date,
    close_date,
    deal_amount,
    ltv_90_day
FROM salesforce_export
```

---

## 五、基础分析：从哪里开始

### 分析 1: 流量质量分析

**问题：ChatGPT 流量的质量如何？**

```python
import pandas as pd

# 对比不同来源的流量质量
traffic_quality = df.groupby('source').agg({
    'sessions': 'sum',
    'engagement_rate': 'mean',
    'avg_session_duration': 'mean',
    'pages_per_session': 'mean',
    'bounce_rate': 'mean'
}).round(2)

print(traffic_quality)
```

**预期输出：**

```
           sessions  engagement_rate  avg_session_duration  pages_per_session  bounce_rate
source
chatgpt       5234             0.45                   180                3.2         0.55
google       45000             0.52                   210                4.1         0.48
direct       28000             0.38                   120                2.5         0.62
```

**洞察：**
- ChatGPT 流量质量 vs Google vs 直接访问
- 停留时间、浏览页数、跳出率对比

---

### 分析 2: 转化漏斗分析

**问题：ChatGPT 流量的转化率如何？**

```python
# 漏斗分析
funnel = df.groupby('source').agg({
    'sessions': 'sum',
    'product_page_views': 'sum',
    'add_to_cart': 'sum',
    'checkout': 'sum',
    'purchase': 'sum'
})

# 计算转化率
funnel['product_view_rate'] = funnel['product_page_views'] / funnel['sessions']
funnel['cart_rate'] = funnel['add_to_cart'] / funnel['product_page_views']
funnel['checkout_rate'] = funnel['checkout'] / funnel['add_to_cart']
funnel['purchase_rate'] = funnel['purchase'] / funnel['checkout']
funnel['overall_cvr'] = funnel['purchase'] / funnel['sessions']

print(funnel)
```

**预期输出：**

```
         sessions  purchase  overall_cvr  product_view_rate  cart_rate
source
chatgpt     5234       156        2.98%              35.2%      18.5%
google     45000      1800        4.00%              42.1%      22.3%
direct     28000       560        2.00%              28.5%      15.2%
```

**洞察：**
- ChatGPT 转化率是否高于/低于其他渠道？
- 漏斗哪个环节流失最多？

---

### 分析 3: ROAS 计算

**问题：ChatGPT Ads 的 ROAS 是多少？**

```python
# 合并广告花费和转化数据
roas_data = ad_spend.merge(conversions, on=['date', 'campaign'])

# 计算 ROAS
roas = roas_data.groupby('source').agg({
    'spend': 'sum',
    'conversion_value': 'sum'
})

roas['roas'] = roas['conversion_value'] / roas['spend']

print(roas)
```

**预期输出：**

```
         spend  conversion_value  roas
source
chatgpt  15000           28500  1.90
google  120000          480000  4.00
meta     80000          200000  2.50
```

**注意：这是"直接 ROAS"，不是增量 ROAS！**

---

### 分析 4: 意图类别分析

**问题：哪些意图类别的转化率最高？**

```python
# 按意图类别分组
intent_analysis = df[df['source'] == 'chatgpt'].groupby('utm_campaign').agg({
    'sessions': 'sum',
    'conversions': 'sum',
    'revenue': 'sum'
})

intent_analysis['cvr'] = intent_analysis['conversions'] / intent_analysis['sessions']
intent_analysis['rpc'] = intent_analysis['revenue'] / intent_analysis['conversions']

print(intent_analysis.sort_values('cvr', ascending=False))
```

**预期输出：**

```
                      sessions  conversions  revenue   cvr    rpc
utm_campaign
transactional-q1        456         128     5120    0.281  40.0
comparison-q1         1234         154     6160    0.125  40.0
informational-q1      2567          82     3280    0.032  40.0
```

**洞察：**
- Transactional 意图转化率最高
- Informational 意图转化率低，但可能是漏斗上层

---

## 六、进阶分析：当数据足够时

### 分析 5: 多触点归因

**问题：ChatGPT 在转化路径中的角色是什么？**

**GA4 数据驱动归因：**

```
GA4 → Advertising → Attribution

查看：
- First touch source
- Last touch source
- Assisted conversions
- Path length by source
```

**自定义归因模型：**

```python
# 简化版：位置归因（Position-Based）
def position_attribution(path, revenue):
    """
    40% 给第一个触点
    40% 给最后一个触点
    20% 平均分配给中间触点
    """
    n = len(path)
    if n == 1:
        return {path[0]: revenue}
    elif n == 2:
        return {path[0]: revenue * 0.5, path[1]: revenue * 0.5}
    else:
        attribution = {}
        attribution[path[0]] = revenue * 0.4
        attribution[path[-1]] = revenue * 0.4
        middle_share = revenue * 0.2 / (n - 2)
        for i in range(1, n - 1):
            attribution[path[i]] = attribution.get(path[i], 0) + middle_share
        return attribution

# 示例
path = ['chatgpt', 'google', 'direct', 'google']
revenue = 100
print(position_attribution(path, revenue))
# {'chatgpt': 40.0, 'google': 60.0, 'direct': 20.0}
```

---

### 分析 6: 辅助转化分析

**问题：ChatGPT 多少次"辅助"了转化？**

```python
# GA4 中的辅助转化报告
assisted = df[df['conversion_path'].str.contains('chatgpt')]

# 分类
assisted['role'] = assisted['conversion_path'].apply(
    lambda x: 'first_touch' if x.startswith('chatgpt')
    else 'last_touch' if x.endswith('chatgpt')
    else 'assisted'
)

print(assisted['role'].value_counts())
```

**预期输出：**

```
assisted       234
first_touch    156
last_touch      45
```

**洞察：**
- ChatGPT 主要是"辅助"角色
- 不是最后点击，但参与了很多转化路径

---

### 分析 7: LTV 分析（需要 CRM 数据）

**问题：ChatGPT 来源的客户 LTV 如何？**

```python
# 90 天 LTV 对比
ltv_data = crm_data.groupby('lead_source').agg({
    'deal_amount': 'mean',
    'ltv_90_day': 'mean',
    'expansion_rate': 'mean'
})

print(ltv_data)
```

**预期输出：**

```
                deal_amount  ltv_90_day  expansion_rate
lead_source
ChatGPT Ads          3500        4200           0.20
Google Ads           2800        3100           0.11
Direct               2500        2800           0.12
```

**洞察：**
- ChatGPT 客户 LTV 更高？
- 可能因为对话式推荐更精准匹配需求

---

## 七、工具栈推荐

### 新人起步（免费工具）

| 工具 | 用途 | 学习成本 |
|------|------|---------|
| **Google Sheets** | 数据整合、基础分析 | 低 |
| **GA4** | 网站分析、归因 | 中 |
| **Looker Studio** | 可视化报告 | 低 |
| **Python + Pandas** | 数据分析 | 中 |

### 进阶工具

| 工具 | 用途 | 学习成本 |
|------|------|---------|
| **BigQuery** | 数据仓库 | 中 |
| **dbt** | 数据转换 | 高 |
| **Snowflake** | 企业级数据仓库 | 高 |
| **Tableau** | 企业级可视化 | 中 |

---

## 八、实战练习：第一个分析项目

### 项目：ChatGPT Ads 表现报告

**时间：** 2 周
**数据：** 过去 3 个月

**输出：**

1. **流量报告**
   - ChatGPT 占总流量百分比
   - 趋势变化

2. **转化报告**
   - 直接转化数
   - 辅助转化数
   - 转化率对比其他渠道

3. **ROI 报告**
   - 直接 ROAS
   - 按意图类别分解

4. **洞察和建议**
   - 哪些意图类别表现好
   - 预算分配建议

---

## 九、常见问题

### Q1: 数据不够怎么办？

**如果 ChatGPT Ads 刚开始：**
- 先看流量质量（停留时间、页面浏览）
- 看微转化（注册、下载、加购物车）
- 积累数据后再看宏转化

### Q2: 没有转化数据怎么办？

**替代指标：**
- 品牌搜索量变化
- 直接流量变化
- 微转化（邮件订阅、demo 预约）

### Q3: 如何向老板解释 ChatGPT 的价值？

**报告框架：**
1. ChatGPT 带来多少流量
2. 这些流量的质量如何
3. 产生了多少直接转化
4. 参与了多少辅助转化
5. 建议下一步（继续投放/增加预算/优化）

---

## 十、学习路径

### Week 1-2: 基础

- [ ] 熟悉 GA4 界面
- [ ] 导出第一份数据
- [ ] 用 Excel/Sheets 做基础分析

### Week 3-4: 进阶

- [ ] 学习 Python + Pandas
- [ ] 建立自动化数据管道
- [ ] 做第一个归因分析

### Week 5-8: 高级

- [ ] 学习 SQL + BigQuery
- [ ] 建立 MMM 模型
- [ ] 设计增量测试

---

## 总结

**新人分析 AI 广告的起点：**

```
Step 1: 拿数据
├── GA4 导出流量和转化
├── 广告平台导出花费
└── CRM 导出 LTV 数据

Step 2: 做分析
├── 流量质量对比
├── 转化率对比
├── ROAS 计算
└── 意图类别分析

Step 3: 讲故事
├── ChatGPT 价值在哪
├── 与其他渠道对比
└── 预算分配建议
```

**记住：先从简单的开始，数据积累后再做复杂的！**
