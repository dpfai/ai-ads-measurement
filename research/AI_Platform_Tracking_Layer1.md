# AI 广告追踪：各平台 Layer 1 详解

## 核心区别：三平台追踪能力对比

| 平台 | 广告形式 | 用户数据共享 | UTM 支持 | 转化追踪 |
|------|---------|-------------|---------|---------|
| **ChatGPT Ads** | 对话广告 | ❌ 不共享 | ✅ 支持 | ⚠️ 有限 |
| **Google AI Overviews** | 搜索广告 | ✅ 复用 Google Ads | ✅ 完整 | ✅ 完整 |
| **Perplexity** | 赞助问题/视频 | ❌ 不共享 | ⚠️ 有限 | ❌ 无 |

---

## 一、ChatGPT Ads 追踪

### 1.1 平台特点

**核心原则：Answer Independence**
- 广告不影响 AI 回答内容
- 广告基于对话语境匹配，不是关键词
- **不共享对话内容给广告商**
- 不共享用户级数据

**这意味什么？**
> 你看不到用户具体问了什么，只能通过 UTM 和站内行为推断

---

### 1.2 UTM 结构（核心追踪方法）

**ChatGPT Ads 专用 UTM 框架：**

```
?utm_source=chatgpt
&utm_medium=conversational-ad
&utm_campaign=comparison-intent-q2-2026
&utm_term=project-management-tools
&utm_content=cta-free-trial
```

**参数详解：**

| 参数 | 值 | 含义 |
|------|-----|------|
| `utm_source` | `chatgpt` | 固定值，标识来源 |
| `utm_medium` | `conversational-ad` | 区别于 `cpc`，标识对话广告 |
| `utm_campaign` | `comparison-intent-q2-2026` | 意图类别 + 时间 |
| `utm_term` | `project-management-tools` | 对话主题/意图 |
| `utm_content` | `cta-free-trial` | 广告创意/CTA 类型 |

---

### 1.3 意图类别定义

**utm_campaign 编码意图类别：**

| 意图类别 | utm_campaign 示例 | 用户行为 |
|---------|-------------------|---------|
| **Informational** | `informational-learn-q2` | 学习了解："什么是 CRM？" |
| **Commercial** | `comparison-intent-q2` | 比较评估："Asana vs Monday" |
| **Transactional** | `purchase-intent-q2` | 准备购买："Asana 企业版价格" |
| **Navigational** | `brand-navigational-q2` | 找品牌："Asana 登录" |

**为什么重要？**
- 不同意图 = 不同转化率
- 帮助你优化投放策略
- 后续分析时可以按意图分组

---

### 1.4 ChatGPT 不提供的数据

| 数据类型 | ChatGPT 是否提供 |
|---------|-----------------|
| 对话内容 | ❌ 不提供 |
| 用户 ID | ❌ 不提供 |
| 具体查询词 | ❌ 不提供 |
| 点击率 (CTR) | ⚠️ 平台内可见，不导出 |
| 转化数据 | ❌ 不提供 |
| 受众特征 | ❌ 不提供 |

**你只能通过 UTM + 自己的分析工具追踪**

---

### 1.5 ChatGPT 追踪完整流程

```
┌─────────────────────────────────────────────────────────────┐
│ Step 1: 广告设置                                            │
│                                                             │
│ 在 ChatGPT Ads Manager 中：                                  │
│ • 创建广告                                                   │
│ • 填写带 UTM 的目标 URL                                      │
│ • 选择 contextual targeting（对话主题）                       │
└─────────────────────────────────────────────────────────────┘
                            ↓
┌─────────────────────────────────────────────────────────────┐
│ Step 2: 用户点击                                             │
│                                                             │
│ 用户在对话中看到广告 → 点击 → 到达你的网站                     │
│                                                             │
│ URL 携带 UTM 参数：                                          │
│ example.com?utm_source=chatgpt&utm_medium=conversational-ad │
└─────────────────────────────────────────────────────────────┘
                            ↓
┌─────────────────────────────────────────────────────────────┐
│ Step 3: GA4 捕获                                             │
│                                                             │
│ GA4 自动捕获 UTM 参数：                                       │
│ • Session source = chatgpt                                  │
│ • Session medium = conversational-ad                        │
│ • Campaign = comparison-intent-q2-2026                      │
└─────────────────────────────────────────────────────────────┘
                            ↓
┌─────────────────────────────────────────────────────────────┐
│ Step 4: 站内行为追踪                                         │
│                                                             │
│ 追踪用户在你的网站上的行为：                                   │
│ • 访问了哪些页面                                             │
│ • 是否查看了价格页                                           │
│ • 是否提交了表单                                             │
│ • 是否完成购买                                               │
└─────────────────────────────────────────────────────────────┘
                            ↓
┌─────────────────────────────────────────────────────────────┐
│ Step 5: 归因分析                                             │
│                                                             │
│ 在 GA4 中分析：                                              │
│ • ChatGPT 流量的转化率                                       │
│ • 不同意图类别的表现                                          │
│ • 辅助转化 vs 直接转化                                        │
└─────────────────────────────────────────────────────────────┘
```

---

### 1.6 GA4 配置要点

**创建自定义渠道组：**

```
GA4 → Admin → Data Settings → Channel Groups → Create

Channel name: ChatGPT Ads
Rules:
  - Session source = chatgpt
  - Session medium contains "conversational"
```

**设置数据驱动归因：**

```
GA4 → Admin → Attribution Settings

Attribution model: Data-driven
Lookback window: 30 days（对话广告需要更长的窗口）
```

---

## 二、Google Gemini / AI Overviews 追踪

### 2.1 关键澄清：Gemini ≠ Gemini Ads

**两个不同的产品：**

| 产品 | 有广告？ | 说明 |
|------|---------|------|
| **Gemini Chatbot** | ❌ 无广告 | gemini.google.com，纯对话 AI |
| **Google AI Overviews** | ✅ 有广告 | Google 搜索结果中的 AI 总结 |

**重要：**
> 没有 "Gemini Ads Manager" 平台
> 你的 Google Ads 自动出现在 AI Overviews 中

---

### 2.2 AI Overviews 广告如何工作

```
用户在 Google 搜索
    ↓
Google 判断需要 AI 总结
    ↓
显示 AI Overview（AI 生成的回答）
    ↓
在 AI Overview 上方/下方/内部显示广告
    ↓
广告来自你现有的 Google Ads（Search, PMax, Shopping）
```

---

### 2.3 追踪方式

**好消息：完全复用现有 Google Ads 追踪**

| 功能 | 支持情况 |
|------|---------|
| UTM 参数 | ✅ 完整支持 |
| 转化追踪 | ✅ Google Ads 转化追踪 |
| 归因模型 | ✅ 数据驱动归因 |
| 受众定位 | ✅ 关键词 + 受众 |
| 再营销 | ✅ 支持 |
| ROI 报告 | ✅ 完整报告 |

---

### 2.4 UTM 结构

**使用你现有的 Google Ads UTM：**

```
?utm_source=google
&utm_medium=cpc
&utm_campaign={campaign}
&utm_term={keyword}
&utm_content={creative}
```

**Google 自动填充参数：**
- `{campaign}` → 活动名称
- `{keyword}` → 触发关键词
- `{creative}` → 广告创意 ID

---

### 2.5 如何区分 AI Overviews 流量

**方法 1：GA4 渠道分组**

```
GA4 → Reports → Traffic acquisition

查看 "Organic Search" 和 "Paid Search" 的详细维度
```

**方法 2：Google Ads 报告**

```
Google Ads → Reports → Predefined Reports

筛选 "AI Overviews" placement
```

---

### 2.6 优化建议

**针对 AI Overviews 优化 Google Ads：**

| 策略 | 说明 |
|------|------|
| **使用 Broad Match** | AI Overviews 触发长查询，exact match 覆盖不足 |
| **启用 Smart Bidding** | 自动优化出价 |
| **Performance Max** | 无关键词定向，适合 AI 场景 |
| **扩展关键词列表** | 包含对话式长尾词 |

---

## 三、Perplexity 追踪

### 3.1 当前状态（2026年）

**关键信息：**
- 2024年11月推出广告
- **2025年10月暂停接受新广告主**
- 目前是 closed pilot（封闭测试）
- 没有公开时间表

---

### 3.2 广告形式

| 形式 | 说明 |
|------|------|
| **Sponsored Follow-up Questions** | 赞助的"相关问题"，占平台 40% 查询 |
| **Video Ads** | 视频广告，标记为 "sponsored" |

---

### 3.3 追踪能力（非常有限）

| 功能 | Perplexity 支持？ |
|------|------------------|
| UTM 参数 | ⚠️ 有限支持 |
| 转化追踪 | ❌ 无 |
| 点击率 | ❌ 不提供 |
| 归因分析 | ❌ 无 |
| 与 GA 集成 | ❌ 无 |
| 自定义受众 | ❌ 无 |
| 再营销 | ❌ 无 |

**广告主反馈：**
> "We don't have enough data to justify scaling up spend."
> "No confirmed integrations with Google Analytics, Adobe Analytics, or other measurement platforms."

---

### 3.4 定价

- **CPM 模式**：$50+ 每千次展示
- **最低预算**：未公开
- **定价方式**：直接与 Perplexity 销售团队协商

---

### 3.5 建议

**2026年建议：暂不考虑**

- 无自服务入口
- 无转化追踪
- 用户规模小（22M vs ChatGPT 800M）
- 平台方向不明确

**替代方案：**
- 优化内容被 Perplexity 引用（AEO）
- 关注 Google AI Overviews（1.5B 用户）
- 监控 Perplexity 何时重新开放

---

## 四、三平台对比总结

### 4.1 追踪能力矩阵

| 维度 | ChatGPT Ads | Google AI Overviews | Perplexity |
|------|-------------|---------------------|------------|
| **UTM 支持** | ✅ 完整 | ✅ 完整 | ⚠️ 有限 |
| **转化追踪** | ⚠️ 需自建 | ✅ 原生支持 | ❌ 无 |
| **用户数据** | ❌ 不共享 | ✅ 复用 Google | ❌ 不共享 |
| **归因模型** | ⚠️ 需 GA4 配置 | ✅ 数据驱动 | ❌ 无 |
| **自服务入口** | ✅ 有 | ✅ Google Ads | ❌ 无 |
| **用户规模** | 800M/周 | 1.5B/月 | 22M/月 |
| **成熟度** | 测试阶段 | 成熟 | 暂停 |

---

### 4.2 追踪策略建议

**ChatGPT Ads：**
```
Layer 1: UTM（核心）— 编码意图类别
Layer 2: GA4 — 自定义渠道组 + 数据驱动归因
Layer 3: Server-Side — 补充客户端追踪不足
Layer 4: CRM — 长期价值追踪
```

**Google AI Overviews：**
```
直接使用现有 Google Ads 追踪体系
无需额外配置
```

**Perplexity：**
```
2026年暂不建议投放
专注于 AEO（被 AI 引用）
```

---

## 五、实操：从零开始搭建追踪

### 5.1 ChatGPT Ads 追踪搭建

**Step 1: 创建 UTM 模板**

```python
def generate_chatgpt_utm(intent, topic, creative):
    base_url = "https://example.com"
    utm = f"?utm_source=chatgpt&utm_medium=conversational-ad&utm_campaign={intent}-q2-2026&utm_term={topic}&utm_content={creative}"
    return base_url + utm

# 示例
url = generate_chatgpt_utm(
    intent="comparison",
    topic="project-management-tools",
    creative="cta-free-trial"
)
# 输出: https://example.com?utm_source=chatgpt&utm_medium=conversational-ad&utm_campaign=comparison-q2-2026&utm_term=project-management-tools&utm_content=cta-free-trial
```

**Step 2: GA4 配置清单**

- [ ] 创建自定义渠道组 "ChatGPT Ads"
- [ ] 设置数据驱动归因
- [ ] 配置转化事件
- [ ] 创建 Exploration Report

**Step 3: 专用 Landing Page**

建议创建 ChatGPT 专用落地页：
- 承认用户来自对话环境
- 针对评估/比较场景优化内容
- 独立转化目标便于追踪

---

### 5.2 Google AI Overviews 追踪

**无需额外配置，但建议优化：**

- [ ] 使用 Broad Match 关键词
- [ ] 启用 Smart Bidding
- [ ] 添加对话式长尾关键词
- [ ] 在报告中筛选 AI Overviews placement

---

## 六、参考来源

### ChatGPT Ads
- https://www.adventureppc.com/blog/how-to-measure-roi-on-chatgpt-ads-conversion-tracking-in-2026
  - UTM 架构设计
  - GA4 配置详解
  - Conversion Context 概念

### Google Gemini / AI Overviews
- https://discoveredlabs.com/blog/google-gemini-ads-how-to-reach-buyers-in-ai-search-results
  - 澄清 Gemini vs AI Overviews
  - Google Ads 复用策略
  - AEO 优化建议

### Perplexity
- https://www.dataslayer.ai/blog/perplexity-ai-for-marketing-should-you-advertise-on-ai-search
  - 当前状态分析
  - 追踪能力限制
  - 投放建议
