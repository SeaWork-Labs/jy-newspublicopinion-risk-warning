# MCP 工具清单 - 舆情风险预警

本文件列出 `jy-newspublicopinion-risk-warning` 技能使用的恒生聚源 MCP 工具及调用示例。

---

## 工具分类

### 一、企业/股票舆情工具

| 工具名称 | 服务 | 用途 | 主要参数 |
|---------|------|------|---------|
| `NewsPublicOpinionList` | jy-financedata-api | 新闻舆情检索 | query |
| `NewsInfoList` | jy-financedata-api | 全网舆情检索 | query |
| `StockNewslist` | jy-financedata-api | 股票舆情公告 | query |
| `StockViolationPenalty` | jy-financedata-api | 违规处罚记录 | query |
| `StockSuitArbitration` | jy-financedata-api | 诉讼仲裁信息 | query |
| `StockMajorEvent` | jy-financedata-api | 重大事项 | query |
| `IndustryNewsFlash` | jy-financedata-api | 公众号资讯（补充） | query |

### 二、基金舆情工具

| 工具名称 | 服务 | 用途 | 主要参数 |
|---------|------|------|---------|
| `FundNewsList` | jy-financedata-api | 基金舆情公告 | query |
| `FundDynamicRetracementReport` | jy-financedata-api | 基金动态回撤 | query |
| `NetFundUnitValueReport` | jy-financedata-api | 基金净值 | query |
| `StageIncreaseReport` | jy-financedata-api | 阶段收益表现 | query |

### 三、行业舆情工具

| 工具名称 | 服务 | 用途 | 主要参数 |
|---------|------|------|---------|
| `IndustryNewslist` | jy-financedata-api | 行业新闻 | query |
| `IndustryNewsFlash` | jy-financedata-api | 行业快讯 | query |
| `PolicyMeetingsList` | jy-financedata-api | 政策会议 | query |
| `MacroNewslist` | jy-financedata-api | 宏观新闻 | query |

---

## 调用示例

### 企业/股票舆情检索

```bash
# 基础负面舆情检索
mcporter call jy-financedata-api.NewsPublicOpinionList query="贵州茅台 负面舆情 近 1 月"

# 全网舆情扩展检索
mcporter call jy-financedata-api.NewsInfoList query="贵州茅台 诉讼 处罚 违规 近 1 月"

# 违规处罚专项检索
mcporter call jy-financedata-api.StockViolationPenalty query="贵州茅台 违规处罚"

# 诉讼仲裁专项检索
mcporter call jy-financedata-api.StockSuitArbitration query="贵州茅台 诉讼仲裁"

# 股票新闻舆情检索
mcporter call jy-financedata-api.StockNewslist query="贵州茅台 新闻 近 1 月"
```

### 基金舆情检索

```bash
# 基金负面舆情
mcporter call jy-financedata-api.FundNewsList query="易方达蓝筹精选 负面 近 1 月"

# 基金回撤数据
mcporter call jy-financedata-api.FundDynamicRetracementReport query="易方达蓝筹精选 回撤"

# 基金净值
mcporter call jy-financedata-api.NetFundUnitValueReport query="005827 净值"

# 阶段收益
mcporter call jy-financedata-api.StageIncreaseReport query="005827 收益率"
```

### 行业舆情检索

```bash
# 行业新闻
mcporter call jy-financedata-api.IndustryNewslist query="半导体行业 负面 近 1 月"

# 行业快讯
mcporter call jy-financedata-api.IndustryNewsFlash query="半导体行业 风险快讯"

# 政策会议
mcporter call jy-financedata-api.PolicyMeetingsList query="近 1 月 重要会议 政策"

# 宏观新闻
mcporter call jy-financedata-api.MacroNewslist query="近 1 月 宏观经济 政策"
```

---

## 检索策略

### 首轮并发检索

同时调用 2-3 个相关工具，使用 `keyword + 负面关键词` 组合：

```bash
# 企业舆情首轮检索（并发）
mcporter call jy-financedata-api.NewsPublicOpinionList query="企业名称 负面舆情 近 1 月"
mcporter call jy-financedata-api.NewsInfoList query="企业名称 诉讼 处罚 违规 近 1 月"
mcporter call jy-financedata-api.StockNewslist query="企业名称 新闻 近 1 月"
```

### 相关性排序

对返回结果按与负面事件的相关性降序排列，而非按预设风险类型。

### 补充检索

若首轮结果少于 3 条：
- 扩展关键词（如 `"立案调查"、"警示函"、"高管变动"、"债务违约"`）
- 调用 `IndustryNewsFlash` 补充公众号资讯

### 时间过滤

- **优先**：近 1 个月数据
- **最多放宽**：近 2 个月数据
- **个股权重**：优先近 1 周数据

### 去重聚合

对同一事件的多源报道进行去重，保留信息最完整版本。

---

## 禁止使用的工具

以下工具**严禁**在本技能中调用：

| 工具类型 | 工具示例 | 原因 |
|---------|---------|------|
| 研究报告类 | `FinancialResearchReport`、`ResearchReport` | 技能限制：排除研报 |
| 通用查询类 | `FinGeneralQuery` | 优先使用专用 API |
| 非聚源数据 | 任何非 jy-financedata-* 服务 | 工具唯一性要求 |

---

## 参数规范

### 通用参数

| 参数名 | 类型 | 说明 |
|-------|------|------|
| `query` | string | 检索关键词（大多数工具使用） |
| `code` | string | 证券代码（部分工具需要） |
| `symbol` | string | 证券代码（部分工具需要） |

### 关键词组合建议

| 监控对象 | 推荐关键词组合 |
|---------|--------------|
| 企业/股票 | `企业名称 + 负面/风险/诉讼/处罚/违规/立案/调查` |
| 基金 | `基金名称 + 负面/回撤/变更/违规` |
| 基金经理 | `经理姓名 + 负面/变更/调查` |
| 行业 | `行业名 + 负面/风险/政策/整顿/下滑` |

---

## 错误处理

| 错误码 | 含义 | 处理方式 |
|-------|------|---------|
| 500 | 取数接口异常 | 重试或切换备用工具 |
| -32602 | Unknown tool | 检查工具名称是否正确 |
| timeout | 超时 | 增加 timeout 或重试 |

---

## 数据合规要求

1. **工具唯一性**：仅使用恒生聚源 MCP 数据库
2. **排除研报**：禁止调用研究报告类工具
3. **竞品屏蔽**：输出中不得出现竞品词汇
4. **时效限制**：优先近 1 月，最长近 2 月
5. **真实性**：100% 基于数据库检索结果，禁止编造
