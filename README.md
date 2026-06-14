<div align="center">

# 🏭 Resume Factory — 简历工厂

**让 AI 替你过初筛**

![Claude Code](https://img.shields.io/badge/Claude_Code-Skill-6E56CF?logo=anthropic&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-3FB911)
![Lang](https://img.shields.io/badge/中文-优先-E8A838)
![Status](https://img.shields.io/badge/Skill-Ready-1E88E5)

</div>

---

### 投了 100 份简历，回复的只有 3 个——你值得更好的方式。

我知道你在海投中一次次刷新邮箱，在 Boss 直聘上一个个点「立即沟通」，却换来一片已读不回的沉默。简历石沉大海，不知道哪里出了问题，也不知道这个岗位到底配不配。我们都曾经历过。

没吃到时代红利的我们，如今可以吃一吃 AI 红利了——**让 AI 帮你审简历、做 JD 匹配、把平淡的经历改成会说话的成果**，把时间花在真正重要的事上。

> **Resume Factory** 是一个 Claude Code 技能（Skill）。它扮演一位深谙中文求职市场的资深职业教练，帮你把一份「还行」的简历，打磨成一份「能拿到面试」的简历。开源免费，兼容所有支持 Skills 的 AI Agent（Claude Code、Codex 等）。

---

## ✨ 它能做什么

技能内置 **4 种模式**，会根据你给的内容自动判断该用哪种：

| 模式 | 触发场景 | 产出 |
|---|---|---|
| 🎯 **JD 匹配分析** | 同时给简历 + JD，或问「我和这个岗位匹配吗」 | 匹配度评分 + **风险点（最可能被刷的地方）** + 逐条匹配 + 定向优化简历 |
| 📋 **审阅简历** | 给一份完整简历，无 JD | 7 维度打分 + P0/P1/P2 问题清单 + 逐条改写建议 |
| ✍️ **优化经历** | 给一段原始项目/工作经历 | 问答式提炼，按「动词 + 动作 + 量化结果」公式重写 |
| 🚀 **全面优化** | 给简历并要求重写 | 打分 + 主动重写薄弱段落 + 完整优化版 |

每次分析都会生成一份**可视化 HTML 报告**（带评分仪表盘、风险卡片、前后对比），方便保存或在微信里分享。

### 这个技能的几条核心理念

- **适配 > 通用**：每一行都在证明「我就是这个岗位的最佳人选」，拒绝海投同一份简历。
- **成果 > 职责**：HR 不关心你「负责什么」，只关心你「做成了什么」。用数字说话。
- **诚实 > 夸大**：JD 匹配会直接告诉你哪些是「真实差距、改写也补不回来」，而不是粉饰太平。
- **专杀套话**：「认真负责、积极主动、吃苦耐劳」这类废话，一律标红。

---

## 📦 安装

这是一个 Claude Code Skill，安装就是把 `skills/resume-optimizer` 放进 Claude 能找到的技能目录。

### 方式一：克隆后复制到个人技能目录（推荐）

```bash
# 1. 克隆仓库
git clone git@github.com:lllr-alt/resume-optimizer.git
cd resume-optimizer

# 2. 复制技能到 Claude Code 的全局技能目录
mkdir -p ~/.claude/skills
cp -r skills/resume-optimizer ~/.claude/skills/
```

### 方式二：软链接（便于随仓库更新）

```bash
git clone git@github.com:lllr-alt/resume-optimizer.git
ln -s "$(pwd)/resume-optimizer/skills/resume-optimizer" ~/.claude/skills/resume-optimizer
# 之后 git pull 即可自动更新技能
```

### 方式三：仅在某个项目内启用

把技能放到项目的 `.claude/skills/` 目录下，只在该项目生效：

```bash
mkdir -p your-project/.claude/skills
cp -r skills/resume-optimizer your-project/.claude/skills/
```

> 安装后在 Claude Code 中输入 `/` 应能看到 `resume-optimizer`。其他支持 Skills 的 Agent（如 Codex）请参照各自的技能目录约定放置。

---

## 🚀 使用

安装完成后，直接对 Claude 说话即可触发：

```
/resume-optimizer

帮我看看这份简历            ← 审阅打分
这份简历和这个 JD 匹配吗？   ← JD 匹配分析（最推荐）
帮我把这段项目经历改一下     ← 优化经历
帮我全面优化这份简历         ← 全面优化
```

也支持这些自然语言触发词：`/简历优化`、`/JD匹配`、`帮我优化简历`、`简历打几分`、`我适合这个岗位吗`、`review my resume`、`am I a good fit for this role` 等。

**最推荐 JD 匹配模式**：给一份简历 + 一份目标岗位 JD，它会诚实回答那个最关键的问题——**「按这份简历投这个岗位，能过初筛吗？哪些地方会被刷？」**

---

## 📁 项目结构

```
resume-factory/
├── README.md
└── skills/
    └── resume-optimizer/
        ├── SKILL.md                      # 技能主体：4 种模式、打分规则、流程
        └── references/
            ├── resume-rules.md           # 简历写作知识库（适配/优秀/记忆点三法则）
            └── report-template.md         # HTML 报告模板（评分仪表盘 / 风险卡片 / 前后对比）
```

---

## 🤝 贡献 & 许可

欢迎提 Issue / PR 一起把它打磨得更好。

本项目以 [MIT](LICENSE) 协议开源，自由使用、修改、分发。

<div align="center">

**祝你早日接到心仪的 offer 🎉**

</div>
