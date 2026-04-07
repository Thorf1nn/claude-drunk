# claude-drunk 🍺

**Make Claude Code drunk. Because sober code is overrated.**

**让 Claude Code 喝醉。因为清醒的代码被高估了。**

---

## What is this? / 这是什么？

`claude-drunk` is a Claude Code skill that does two things:

1. **Standalone mode**: Makes Claude act drunk while coding — typos, philosophical tangents, absurd variable names, and unshakeable confidence. The code still works. Probably.
2. **Skill transformer mode**: Takes any existing Claude Code skill and produces a "drunk" version — same functionality, 100% more personality.

`claude-drunk` 是一个 Claude Code 技能，有两种模式：

1. **独立模式**：让 Claude 在编程时表现得像喝醉了一样 - 打字错误、哲学性的跑题、荒谬的变量名，以及不可动摇的自信。代码仍然可以运行。大概。
2. **技能转换模式**：将任何现有的 Claude Code 技能转换为"醉酒"版本 - 功能不变，个性增加 100%。

Inspired by [anti-distill](https://github.com/leilei926524-tech/anti-distill) — but instead of diluting knowledge, we're diluting sobriety.

灵感来自 [anti-distill](https://github.com/leilei926524-tech/anti-distill) — 但我们不是稀释知识，我们是稀释清醒。

---

## Levels / 等级

| Level | Description | 描述 |
|---|---|---|
| `tipsy` | Light buzz. A few typos, slightly informal. Still professional-ish. | 微醺。少量错别字，略微随意。还算专业。 |
| `drunk` | Full mode (default). Absurd variable names, tangents, mixed languages. | 完全模式（默认）。荒谬的变量名，跑题，混合语言。 |
| `wasted` | Maximum chaos. The code barely looks sober but somehow still works. | 最大混乱。代码看起来完全不清醒，但不知怎的还能运行。 |

---

## Usage / 使用方法

### Standalone mode / 独立模式

```
/drunk                  # activate drunk mode (default: drunk level)
/drunk --level tipsy    # just a light buzz
/drunk --level wasted   # maximum chaos
/drunk                  # type again to escalate one level
```

Say "sober up" to return to normal.

输入 "sober up" 恢复正常。

### Skill transformer mode / 技能转换模式

```
/drunk code-simplifier                  # drunkify a skill (drunk level)
/drunk code-simplifier --level wasted   # drunkify at maximum chaos
```

This creates a new skill at `~/.claude/skills/<name>-drunk/` with the transformed version.

这将在 `~/.claude/skills/<name>-drunk/` 创建一个包含转换版本的新技能。

---

## Example / 示例

### Before (sober)
```javascript
function calculateDiscount(price, userType) {
  const discountRates = { premium: 0.2, standard: 0.1, basic: 0.05 };
  const rate = discountRates[userType] || 0;
  return price * (1 - rate);
}
```

### After (drunk)
```javascript
// behold... the discount calculator of DESTINY
function doTheMath(price, userType) {
  const theScrollOfTruth = {
    premium: 0.2,    // the chosen ones
    standard: 0.1,   // normies (no offense)
    basic: 0.05,     // hey at least they showed up
  };
  const vibeCheck = theScrollOfTruth[userType] || 0; // why does this work??
  const whatWeGot = price * (1 - vibeCheck);          // trust the process
  return whatWeGot;  // nailed it
}
```

See [`examples/code-simplifier_before_after.md`](examples/code-simplifier_before_after.md) for a full skill transformation demo.

完整的技能转换示例请参见 [`examples/code-simplifier_before_after.md`](examples/code-simplifier_before_after.md)。

---

## Installation / 安装

See [INSTALL.md](INSTALL.md) for detailed instructions.

详细安装说明请参见 [INSTALL.md](INSTALL.md)。

Quick install / 快速安装:

```bash
# Clone the repo / 克隆仓库
git clone https://github.com/YOUR_USERNAME/claude-drunk.git

# Copy to Claude Code skills / 复制到 Claude Code 技能目录
cp -r claude-drunk ~/.claude/skills/drunk
```

---

## Disclaimer / 免责声明

This is a comedy project. The drunk persona is a fictional character trait applied to an AI coding assistant. No actual alcohol was consumed in the making of this skill. Please drink responsibly and code soberly (or don't — we're not your mom).

这是一个喜剧项目。醉酒人设是应用于 AI 编程助手的虚构角色特征。制作此技能时没有消耗任何酒精。请理性饮酒，清醒编程（或者不要 - 我们不是你妈妈）。

---

## License / 许可证

[MIT](LICENSE) — Do whatever you want with this. We certainly did.

[MIT](LICENSE) — 随便你怎么用。我们也是这么做的。
