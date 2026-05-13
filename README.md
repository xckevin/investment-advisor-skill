# 📈 Investment Advisor — 投资知识顾问

基于[有知有行](https://youzhiyouxing.cn)「投资ABC」+「知行黑板报」256篇文章的 AI 投资知识 Skill，为 LLM Agent 提供专业、通俗的投资知识解答能力。

## ✨ 能力

- 📖 **投资基础概念**：ABC框架（Alpha/Beta/Cost）、资产类别、估值方法
- 🔍 **基金分析**：指数基金、ETF、主动基金、费率对比、业绩基准
- 🌡️ **市场温度**：全市场温度计解读、资产配置策略（长钱/稳钱账户）
- 💰 **财富规划**：四笔钱体系、目标金字塔、行为金融学（Gamma）

## 📂 结构

```
investment-advisor/
├── SKILL.md                    # 核心 skill 定义（256篇文章知识体系）
├── README.md
├── scripts/
│   └── sync.py                 # 文章同步工具（Python 3 标准库，零依赖）
├── references/
│   ├── article-index.md        # 按主题的快速查找指南
│   └── site-structure.md       # 有知有行站点结构文档
└── data/
    ├── touzi-abc/              # 投资ABC 专栏 (56篇)
    └── zhixing-heibanbao/      # 知行黑板报 专栏 (200篇)
```

## 🚀 快速开始

### 更新文章数据

```bash
# 更新投资ABC（每周一更新）
python3 scripts/sync.py --column-id 16 --output-dir data/touzi-abc

# 更新知行黑板报
python3 scripts/sync.py --column-id 2 --output-dir data/zhixing-heibanbao
```

### 在 OpenClaw 中使用

将本目录放入 `~/.openclaw/workspace/skills/`，Agent 会自动加载。当用户提到投资相关关键词时自动触发：

> 「投资」「基金」「理财」「股票」「ETF」「沪深300」「市场温度」「四笔钱」「定投」等

## 📊 数据

| 专栏 | 篇数 | 更新频率 |
|------|------|---------|
| 投资ABC | 56 | 每周一 |
| 知行黑板报 | 200 | 不定期 |

## ⚠️ 免责声明

本 Skill 基于有知有行公开发表的教育内容整理，所有内容仅供学习参考，不构成任何投资建议。市场有风险，投资需谨慎。