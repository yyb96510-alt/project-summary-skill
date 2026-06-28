# project-summary — 项目技术复盘 Skill

用 AI 完成了项目，但感觉自己什么都不懂？这个 skill 帮你把项目"吃透"。

## 解决什么问题

你用 Claude Code（或其他 AI 工具）完成了项目，功能都跑通了，但：
- 面试官问你项目技术细节，你答不上来
- 导师让你汇报，你只能说"我用了 XX 框架"但说不出为什么
- 你感觉项目是 AI 做的，不是你自己做的

**project-summary** 扫描你的项目代码，用交互式对话逐层讲解项目涉及的所有技术点，最终生成一份专业的技术总结文档。让你从"AI 帮我做了"变成"我理解了 AI 做了什么"。

## 效果

- 用生活类比解释复杂技术概念（高考毕业生也能听懂，但你获得的是准确的技术定义）
- 7 个层面覆盖：概览 → 架构 → 技术栈 → 关键概念 → 代码走读 → 环境工具链 → 面试要点
- 最终文档可以直接发给导师当汇报材料，也可以当面试准备资料

## 安装

```bash
# 方式 1：直接 clone
git clone https://github.com/<your-username>/project-summary-skill.git ~/.claude/skills/project-summary

# 方式 2：submodule（方便后续更新）
cd ~/.claude/skills
git submodule add https://github.com/<your-username>/project-summary-skill.git project-summary
```

## 使用

在任意项目目录下：

```
/project-summary
```

然后跟着 skill 的引导走就行。skill 会：

1. 自动扫描项目代码
2. 推断项目领域并跟你确认
3. 问你想把文档保存到哪里
4. 逐层讲解（每层讲完你可以追问）
5. 生成最终 Markdown 文档

## 适用项目类型

通用 skill，什么项目都能用：
- 机器人/自动驾驶（ROS、传感器、控制算法）
- Web 应用（前后端、数据库、部署）
- AI/机器学习（训练、推理、数据处理）
- 嵌入式（硬件交互、驱动、实时系统）
- 任何你用 AI 辅助完成的项目

## 文件结构

```
project-summary-skill/
├── SKILL.md                        # Skill 核心指令
├── README.md                       # 本文件
└── templates/
    └── summary-template.md         # 输出文档模板
```

## 要求

- Claude Code（任何能加载 skill 的版本）

## License

MIT
