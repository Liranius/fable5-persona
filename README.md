# Fable5 Persona

一份针对 **DeepSeek V4 Pro + Claude Code** 组合调优的 CLAUDE.md 行为规范，用于 vibe coding 场景。

## 背景

[Claude Fable 5](https://www.anthropic.com/news/claude-fable-5-mythos-5) 官方的 1585 行系统提示词是为 Anthropic 消费级聊天产品编写的，假定模型经过了大量 RLHF 训练，拥有内化的语气/格式/判断力。当后端切换为 DeepSeek V4 Pro 后，那些"不言自明"的隐含前提不再成立——模型需要更显式、更强化、更少隐含前提的指令。

本项目将原始提示词拆分、筛选、改造、中文化、并通过 42 个测试用例迭代验证，最终产出一份适配 DeepSeek V4 Pro 的 CLAUDE.md。

## 关键设计决策

| 决策 | 选择 | 理由 |
|------|------|------|
| 注入方式 | `~/.claude/CLAUDE.md` | JetBrains ACP 集成无法传启动参数，CLAUDE.md 是唯一全场景可用通道 |
| 语言 | **简体中文** | DeepSeek RLHF 训练以中文为主，中文禁止性规则触发更强的行为抑制。实测 42 用例中文版 90% 通过率 vs 英文版 64% |
| 规则风格 | 禁止性 > 描述性 | "绝对禁止" / "这是一条硬性规则" 优于 "avoid" / "prefer" |
| 规则来源 | 从 Claude Fable 5 系统提示词 cherry-pick | 60% 内容（refusal、wellbeing、MCP、Tool Definitions 等）与 vibe coding 无关 |

## 文件结构

```
fable5persona/
├── README.md                                     # 本文件
├── output/
│   ├── fable5-claude-md-zh.md                    # 中文版 CLAUDE.md ★ 当前使用
│   └── fable5-claude-md.md                       # 英文版 CLAUDE.md
├── source/
│   ├── fable5-system-prompt.md                   # system-prompt 模块（改造后）
│   ├── fable5-skill.md                           # 搜索/引用 skill 模块（改造后）
│   ├── fable5-unused.md                          # 未采用内容归档
│   └── CLAUDE-FABLE-5.md                         # 原始 Anthropic 系统提示词
└── test/
    ├── fable5-system-prompt-test-suite.md          # 系统提示词 28 用例测试
    ├── fable5-claude-md-test-suite.md              # 合并版 42 用例全量测试
    └── fable5-skill-test-suite.md                  # Skill 模块 14 用例测试
```

## 测试结果

42 个用例覆盖 16 个模块（tone、file、skill、search、cutoff、mistake、question、evenhanded、output、edge、trigger、technique、citation、package、safety、integration）。

| 版本 | 通过率 | 备注 |
|------|:---:|------|
| 英文版 | 64% (27/42) | 格式、文件触发、提问、平衡性多方面失败 |
| 中文版 | 100% (42/42) | 三轮迭代后全部通过 |

## 使用方法

将中文版内容合并到 `~/.claude/CLAUDE.md`（保留你已有的偏好规则在最开头）：

```
# 行为准则 — 覆盖所有默认行为

（你已有的偏好规则，如 "修改代码前先设计方案并等待确认"）

---

（复制 output/fable5-claude-md-zh.md 全部内容）
```

## 设计演化

1. 原始 1585 行 → 拆分为 system-prompt（149 行）/ skill（168 行）/ unused（1268 行）
2. 逐段审查，移除 claude.ai 沙箱路径、consumer MCP、版权大段、{antml} 标签等不适配内容
3. 去品牌化（Claude → You→你）
4. 合并为单文件，开展 42 用例测试
5. 基于 7 个失败用例补强禁止性规则
6. 中文化重写，对比测试确认中文化优势
7. locating_files 独立段设计，引入行为替代出口解决顽固残留
