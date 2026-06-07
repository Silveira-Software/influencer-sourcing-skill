---
name: influencer-sourcing
description: 从Instagram和TikTok查找、评分和排名网红/创作者候选人用于品牌合作。当用户要求"查找网红"、"寻找创作者"、"网红搜索"、"创作者sourcing"、"查找UGC创作者"或提供品牌简报要求创作者推荐时使用。处理通过Apify的抓取、通过Gemini的AI评分、个性化外联消息生成和CSV导出。
metadata:
  author: mikefutia
  version: 1.0.0
---

# 网红寻源

基于品牌简报，从Instagram和TikTok查找、评分和排名网红/创作者候选人。

## 前提条件

所需环境变量：
- `APIFY_TOKEN` — Apify API密钥，用于抓取Instagram/TikTok档案
- `GEMINI_API_KEY` — Google Gemini API密钥，用于AI评分和外联消息生成

安装依赖：
```bash
pip install requests
```

## 说明

### 步骤1：收集品牌简报
向用户询问（如未提供）：利基/关键词、平台、粉丝范围、最低互动率、结果数量、品牌背景。

### 步骤2：通过Apify寻找创作者
运行寻源脚本。

### 步骤3：AI评分和外联生成
运行评分脚本。

### 步骤4：导出CSV
```bash
python scripts/export_csv.py --input output/scored_creators.json
```

### 步骤5：展示结果
展示排名表格，为每个顶级创作者展示：完整档案摘要、评分推理、个性化外联DM。
