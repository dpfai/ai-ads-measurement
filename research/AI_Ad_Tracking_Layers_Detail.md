# AI 广告追踪架构详解

## 一、四层追踪架构详解

### Layer 1: UTM 参数

**UTM = Urchin Tracking Module**
（Urchins 是 Google 2005 年收购的公司，UTM 成为行业标准）

---

#### 什么是 UTM？

URL 后面加的参数，用于告诉分析工具"这个用户从哪来"。

**示例：**
```
原始链接：
https://www.example.com/product

加 UTM 后：
https://www.example.com/product?utm_source=chatgpt&utm_medium=paid-ai&utm_campaign=spring-sale
```

---

#### 五个核心 UTM 参数

| 参数 | 含义 | 示例 | 解释 |
|------|------|------|------|
| `utm_source` | 流量来源 | `chatgpt`, `google`, `meta` | 谁带来的流量？ |
| `utm_medium` | 流量类型 | `paid-ai`, `cpc`, `organic` | 什么类型的流量？ |
| `utm_campaign` | 活动名称 | `spring-sale-2026` | 哪个营销活动？ |
| `utm_content` | 创意版本 | `headline-a`, `image-b` | 哪个广告创意？ |
| `utm_term` | 关键词/意图 | `transactional`, `project-management` | 什么关键词/意图？ |

---

#### AI 广告专用 UTM 结构

**基础版：**
```
utm_source=chatgpt
utm_medium=paid-ai
utm_campaign=[活动名称]
utm_content=[创意版本]
utm_term=[意图类别]
```

**意图类别定义：**

| utm_term | 含义 | 用户行为示例 |
|----------|------|-------------|
| `informational` | 学习/了解 | "什么是项目管理软件？" |
| `commercial` | 比较/评估 | "Asana 和 Monday 哪个更好？" |
| `transactional` | 准备购买 | "Asana 企业版多少钱？" |
| `navigational` | 找品牌 | "Asana 登录入口" |

**为什么 intent 重要？**
- 不同意图 = 不同转化率
- 帮助你理解"用户处于决策哪个阶段"

---

#### 高级版（对话感知 UTM）

```
utm_source=chatgpt
utm_medium=paid-ai
utm_campaign=commercial-intent-q1-2026
utm_content=headline-a-benefit-focused
utm_term=transactional
utm_context=product_comparison     # 对话上下文
utm_depth=5                         # 对话深度（第几轮）
utm_competitive=multi_vendor        # 竞品对比场景
```

**这些额外参数不会自动出现在 GA4，但可以通过：**
- 表单隐藏字段传递到 CRM
- Server-side tracking 捕获
- 自定义维度存储

---

#### 实际操作

**Step 1: 创建 UTM 链接**

使用 Google 的 URL Builder 或自己拼接：
```
https://www.example.com/?utm_source=chatgpt&utm_medium=paid-ai&utm_campaign=q1-brand&utm_term=transactional
```

**Step 2: 在 ChatGPT Ads 中使用**

在广告设置中填入这个带 UTM 的链接作为目标 URL。

**Step 3: 在 GA4 中查看**

GA4 → Acquisition → Traffic acquisition → 按Session source/medium 分组

---

### Layer 2: GA4 配置

**GA4 = Google Analytics 4**
（Google 的第四代分析工具，2023年取代 Universal Analytics）

---

#### 为什么需要 GA4？

| 问题 | UTM 能做的 | UTM 不能做的 |
|------|-----------|-------------|
| 知道用户从哪来 | ✅ | |
| 知道用户看了几页 | | ✅ 需要 GA4 |
| 知道用户是否转化 | | ✅ 需要 GA4 |
| 跨设备追踪 | | ✅ 需要 GA4 + User ID |
| 归因分析 | | ✅ 需要 GA4 |

---

#### GA4 核心配置步骤

**1. 创建自定义渠道组**

**目的：** 把 ChatGPT Ads 单独作为一个渠道，方便分析

**操作：**
```
GA4 → Admin → Data Settings → Channel Groups → Create new
```

**配置：**
- Channel name: `ChatGPT Ads`
- Condition: `Session source = chatgpt` AND `Session medium = paid-ai`

---

**2. 设置数据驱动归因**

**目的：** 让 GA4 用机器学习判断每个渠道的贡献

**操作：**
```
GA4 → Admin → Attribution Settings
```

**配置：**
- Attribution model: **Data-driven**（推荐）
- Lookback window: **30 days**（根据你的销售周期调整）

**什么是数据驱动归因？**
- 传统：最后点击得 100% 功劳
- 数据驱动：根据数据判断每个触点的贡献比例

**示例：**
```
用户路径：
ChatGPT (Day 1) → Google Search (Day 3) → 直接访问 (Day 5) → 转化

最后点击归因：直接访问 = 100%
数据驱动归因：ChatGPT 30%, Google 40%, 直接访问 30%
```

---

**3. 创建 Exploration Report（自定义报告）**

**目的：** 深入分析 ChatGPT Ads 的表现

**操作：**
```
GA4 → Explore → Blank → 创建自定义报告
```

**推荐配置：**

| 维度 | 指标 |
|------|------|
| Session source | Sessions |
| Session medium | Conversions |
| Campaign | Revenue |
| utm_term (custom dimension) | Engagement rate |
| Landing page | Average session duration |

**过滤器：**
```
Session source = chatgpt
```

---

**4. 配置转化事件**

**目的：** 定义什么是"转化"

**常见转化事件：**
| 事件类型 | 事件名称 | 说明 |
|---------|---------|------|
| 表单提交 | `generate_lead` | B2B 常用 |
| 购买 | `purchase` | 电商 |
| 注册 | `sign_up` | SaaS |
| 联系 | `contact` | 本地服务 |

**操作：**
```
GA4 → Admin → Events → Mark as conversion
```

---

**5. 启用 User ID**

**目的：** 跨设备追踪同一用户

**原理：**
- 用户在手机 ChatGPT 点击广告
- 登录你的网站后，在电脑上转化
- User ID 让 GA4 知道是同一个人

**操作：**
- 需要开发支持：登录后发送 User ID 到 GA4
- GA4 → Admin → Data Settings → Reporting Identity → By User-ID

---

### Layer 3: Server-Side Tracking

**Server-Side = 服务器端**
（在你的服务器上处理追踪数据，而不是只在浏览器）

---

#### 为什么需要 Server-Side？

| 问题 | Client-Side | Server-Side |
|------|-------------|-------------|
| 广告拦截器 | ❌ 会被拦截 | ✅ 不受影响 |
| Cookie 限制 | ❌ Safari/Firefox 限制 | ✅ 不依赖 Cookie |
| 数据控制 | ❌ 在第三方平台 | ✅ 在你自己的数据库 |
| 隐私合规 | ⚠️ 需要复杂同意 | ✅ 更可控 |
| 实时性 | ⚠️ 依赖浏览器 | ✅ 实时处理 |

---

#### 架构图

```
┌─────────────┐
│ ChatGPT Ad  │
└──────┬──────┘
       │ 用户点击
       ▼
┌─────────────┐
│ Your Website│
│ (Frontend)  │
└──────┬──────┘
       │ 发送事件
       ▼
┌─────────────┐      ┌─────────────┐
│ Your Server │─────▶│ BigQuery/   │
│ (Backend)   │      │ Snowflake   │
└──────┬──────┘      └─────────────┘
       │
       │ 同步数据
       ▼
┌─────────────┐
│ GA4 / CRM   │
│ (via API)   │
└─────────────┘
```

---

#### 技术栈选择

**方案 1: Google Tag Manager Server-Side**
- 优点：与 GA4 无缝集成
- 缺点：仍依赖 Google 生态

**方案 2: 自建 API Endpoint**
```python
# 示例：Flask API 接收事件
from flask import Flask, request
import json

app = Flask(__name__)

@app.route('/track', methods=['POST'])
def track_event():
    event = request.json
    # 存储 to BigQuery
    # 同步 to GA4 Measurement Protocol
    # 发送 to CRM API
    return {'status': 'ok'}
```

**方案 3: 第三方工具**
- Segment
- RudderStack
- mParticle

---

#### 关键事件设计

**AI 广告场景需要的自定义事件：**

| 事件名称 | 参数 | 触发时机 |
|---------|------|---------|
| `ai_ad_click` | source, medium, campaign, intent | 用户从 AI 广告进入 |
| `conversation_context` | depth, topic, competitive | 记录对话上下文 |
| `lead_created` | lead_id, source, intent | 表单提交 |
| `purchase` | revenue, items, attribution | 完成购买 |

---

### Layer 4: CRM 集成

**CRM = Customer Relationship Management**
（客户关系管理系统，如 Salesforce, HubSpot）

---

#### 为什么需要 CRM 集成？

| 数据类型 | GA4 能存 | CRM 能存 |
|---------|---------|---------|
| 网站行为 | ✅ | ❌ |
| 转化事件 | ✅ | ✅ |
| 客户信息 | ❌（隐私限制） | ✅ |
| 销售漏斗阶段 | ❌ | ✅ |
| 长期价值（LTV） | ❌ | ✅ |
| 对话上下文 | ⚠️ 有限 | ✅ |

**关键洞察：**
- GA4 追踪"点击 → 转化"
- CRM 追踪"转化 → 长期价值"
- 两者结合才能评估 AI 广告的真实 ROI

---

#### CRM 字段设计

**Salesforce 示例：**

| 字段名 | 类型 | 用途 | 示例值 |
|--------|------|------|--------|
| `Lead_Source__c` | Picklist | 流量来源 | `ChatGPT Ads` |
| `Lead_Source_Detail__c` | Text(255) | 详细来源 | `chatgpt_paid-ai` |
| `Campaign__c` | Text(255) | 活动名称 | `q1-brand-awareness` |
| `Conversation_Intent__c` | Picklist | 意图类别 | `transactional` |
| `Conversation_Depth__c` | Number | 对话深度 | `5` |
| `Conversation_Context__c` | Text(255) | 对话上下文 | `product_comparison` |
| `First_Touch_Date__c` | Date/Time | 首次接触时间 | `2026-04-09` |
| `LTV_90_Day__c` | Currency | 90天价值 | `$1,200` |

---

#### 实现方式

**方法 1: 表单隐藏字段**

```html
<form action="/submit" method="POST">
  <!-- 用户可见字段 -->
  <input type="text" name="name">
  <input type="email" name="email">

  <!-- 隐藏字段（从 URL 参数自动填充）-->
  <input type="hidden" name="utm_source" id="utm_source">
  <input type="hidden" name="utm_medium" id="utm_medium">
  <input type="hidden" name="utm_term" id="utm_term">
  <input type="hidden" name="conversation_intent" id="intent">
</form>

<script>
  // 从 URL 参数填充隐藏字段
  const params = new URLSearchParams(window.location.search);
  document.getElementById('utm_source').value = params.get('utm_source') || '';
  document.getElementById('utm_medium').value = params.get('utm_medium') || '';
  document.getElementById('utm_term').value = params.get('utm_term') || '';
</script>
```

**方法 2: API 集成**

```python
# Salesforce API 示例
import requests

def create_lead_with_context(user_data, utm_params):
    lead_data = {
        'FirstName': user_data['name'],
        'Email': user_data['email'],
        'Lead_Source__c': 'ChatGPT Ads',
        'Conversation_Intent__c': utm_params.get('utm_term'),
        'Campaign__c': utm_params.get('utm_campaign'),
    }

    response = requests.post(
        'https://your-instance.salesforce.com/services/data/v56.0/sobjects/Lead',
        headers={'Authorization': f'Bearer {access_token}'},
        json=lead_data
    )
    return response.json()
```

---

#### LTV 追踪

**LTV = Lifetime Value（终身价值）**

**为什么重要？**
- AI 广告可能带来低转化率，但高价值客户
- 传统归因只看"转化"，不看"价值"

**计算方法：**
```
LTV = Average Revenue per Customer × Average Customer Lifespan

示例：
客单价 $100 × 平均购买 12 次 × 平均生命周期 2 年
LTV = $2,400
```

**Cohort Analysis（群组分析）：**
- 按"来源"分组（ChatGPT vs Google vs Meta）
- 追踪 30/60/90 天 LTV
- 比较 CAC（获客成本）vs LTV

---

## 二、缩写解释汇总

| 缩写 | 全称 | 中文 | 说明 |
|------|------|------|------|
| **UTM** | Urchin Tracking Module | Urchin 追踪模块 | URL 参数追踪标准 |
| **GA4** | Google Analytics 4 | 谷歌分析第四版 | Google 最新分析工具 |
| **CRM** | Customer Relationship Management | 客户关系管理 | Salesforce, HubSpot 等 |
| **LTV** | Lifetime Value | 终身价值 | 客户长期价值 |
| **CAC** | Customer Acquisition Cost | 获客成本 | 获取一个客户的成本 |
| **CVR** | Conversion Rate | 转化率 | 转化数 / 访问数 |
| **CTR** | Click-Through Rate | 点击率 | 点击数 / 曝光数 |
| **CPM** | Cost Per Mille | 千次展示成本 | 每 1000 次展示的费用 |
| **CPC** | Cost Per Click | 每次点击成本 | 每次点击的费用 |
| **ROAS** | Return on Ad Spend | 广告支出回报 | 收入 / 广告支出 |
| **iROAS** | Incremental ROAS | 增量广告回报 | 增量收入 / 广告支出 |
| **MMM** | Marketing Mix Modeling | 营销组合模型 | 统计模型分析渠道贡献 |
| **MTA** | Multi-Touch Attribution | 多触点归因 | 分配多个触点功劳 |
| **DML** | Double Machine Learning | 双重机器学习 | 因果推断方法 |
| **IV** | Instrumental Variable | 工具变量 | 因果推断方法 |
| **DiD** | Difference-in-Differences | 双重差分 | 因果推断方法 |
| **DMA** | Designated Market Area | 指定市场区域 | 210 个美国媒体市场 |
| **API** | Application Programming Interface | 应用程序接口 | 系统间通信协议 |
| **ETL** | Extract, Transform, Load | 提取、转换、加载 | 数据管道流程 |
| **B2B** | Business to Business | 企业对企业 | 商业模式 |
| **B2C** | Business to Consumer | 企业对消费者 | 商业模式 |
| **SaaS** | Software as a Service | 软件即服务 | 商业模式 |
