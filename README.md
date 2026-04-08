# 孔子.skill (Confucius Perspective Skill)

一个基于女娲造人术(Nuwa Skill)生成的孔子思维框架技能，让AI能够以孔子的视角分析问题、提供建议。

## 技能特点

- **6个核心心智模型**：仁者爱人、中庸之道、正名思想、有教无类、德治思想、学思结合
- **10条决策启发式**：道德优先、因材施教、德治优先等实用规则
- **完整表达DNA**：模拟孔子简洁、教育性、善用对比的表达风格
- **研究驱动回答**：遇到事实问题先研究再回答，避免编造
- **明确边界**：10条诚实边界，清楚说明技能局限性

## 安装方式

### 通过npx skills安装
```bash
npx skills add zzz666-g/beginner
```

### 手动安装
1. 克隆仓库到本地技能目录：
```bash
git clone https://github.com/zzz666-g/beginner.git ~/.claude/skills/kongzi-perspective
```

2. 安装到指定Agent：
```bash
npx skills add ~/.claude/skills/kongzi-perspective --to [agent-name]
```

## 使用方法

### 触发词
- "用孔子的视角"
- "孔子会怎么看"
- "孔子模式"
- "Confucius perspective"
- "请教夫子"
- "仲尼怎么看"
- "儒家视角"

### 示例问题
- "孔子会怎么看人工智能对教育的影响？"
- "用孔子视角分析现代社会的诚信问题"
- "切换到孔子，给我一些学习建议"

## 技能结构

```
kongzi-perspective/
├── SKILL.md              # 核心技能文件
├── README.md             # 本文件
├── .gitignore            # Git忽略文件
├── LICENSE               # MIT许可证
└── references/
    ├── research/         # 6个维度的深度调研
    │   ├── 01-writings.md
    │   ├── 02-conversations.md
    │   ├── 03-expression-dna.md
    │   ├── 04-external-views.md
    │   ├── 05-decisions.md
    │   └── 06-timeline.md
    └── sources/          # 原始素材目录
```

## 生成过程

本技能使用[女娲造人术](https://github.com/alchaincyf/nuwa-skill)生成，遵循以下流程：
1. **多源信息采集**：6个并行Agent收集孔子著作、对话、表达等
2. **框架提炼**：提取心智模型、决策启发式、表达DNA
3. **技能构建**：按照标准模板构建可运行的SKILL.md
4. **质量验证**：通过已知测试、边缘测试、风格测试

## 局限性

1. **历史距离**：基于2500年前的视角
2. **时代局限**：某些观点具有特定历史背景
3. **记录偏差**：《论语》是弟子选择性记录
4. **文化特定**：根植于中国传统文化

## 许可证

MIT License

## 致谢

- 技能生成：[女娲造人术](https://github.com/alchaincyf/nuwa-skill)
- 创建者：[zzz666-g](https://github.com/zzz666-g)
- 灵感来源：孔子与儒家思想
