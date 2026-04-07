# Installation / 安装

## Claude Code / Claude Code 安装

### Option 1: Clone and copy / 克隆并复制

```bash
# Clone the repository / 克隆仓库
git clone https://github.com/YOUR_USERNAME/claude-drunk.git

# Copy to your Claude Code skills directory / 复制到 Claude Code 技能目录
cp -r claude-drunk ~/.claude/skills/drunk
```

### Option 2: Manual download / 手动下载

1. Download this repository as a ZIP / 下载此仓库的 ZIP 文件
2. Extract to `~/.claude/skills/drunk/` / 解压到 `~/.claude/skills/drunk/`
3. Verify the structure looks like this / 确认目录结构如下:

```
~/.claude/skills/drunk/
├── SKILL.md
├── prompts/
│   ├── classifier.md
│   ├── drunkifier_code.md
│   ├── drunkifier_persona.md
│   └── drunkifier_instructions.md
└── examples/
    └── code-simplifier_before_after.md
```

## Activation / 激活

Once installed, use the skill in any Claude Code conversation:

安装完成后，在任何 Claude Code 对话中使用该技能：

```
/drunk                          # Standalone drunk mode / 独立醉酒模式
/drunk code-simplifier          # Drunkify a skill / 醉酒化一个技能
/drunk --level tipsy            # Light mode / 轻度模式
/drunk --level wasted           # Chaos mode / 混乱模式
```

## Deactivation / 停用

- **Standalone mode**: Say "sober up" in the conversation / 在对话中说 "sober up"
- **Skill transformer**: The original skill is never modified. Delete `~/.claude/skills/<name>-drunk/` to remove the drunk version / 原始技能不会被修改。删除 `~/.claude/skills/<name>-drunk/` 即可移除醉酒版本

## Requirements / 要求

- Claude Code (CLI, Desktop, or IDE extension) / Claude Code（CLI、桌面应用或 IDE 扩展）
- A sense of humor / 幽默感
- No actual alcohol required (but we won't judge) / 不需要真正的酒精（但我们不会评判）
