# ProTrader Skills

A Claude Code skill that serves as a crypto trading advisor and coach, powered by the **Donut Trader Handbook** — distilling wisdom from 14 top crypto traders across 6 trading system types.

> Based on [穿越浪潮：2026 年币圈顶流交易员生存手册](https://traderbook.donutbrowser.ai/donut-trader-handbook.pdf) by Donut Labs (@MondisCool)

## What It Does

ProTrader Skills helps you:

- **Analyze trades** using the expected value framework: `Total Return = Σ (Win Rate × Avg Profit − Loss Rate × Avg Loss) × Frequency`
- **Build your trading system** by identifying your natural edge and matching you to trader archetypes
- **Manage risk** with position sizing frameworks from professional traders
- **Improve trading psychology** with mindset coaching drawn from real trader experiences

## The 14 Traders & 6 System Types

| System Type | Traders | Core Edge |
|---|---|---|
| Spread Arbitrage (价差套利) | 9527 | Cross-chain price dislocations, sub-2s execution |
| Meme Trading (链上 Meme) | Wendy, 安然 | Liquidity flow sensing, narrative + K-line |
| Value Investing (价值投资) | 浣熊 | Early-stage narrative, buy/sell pressure framework |
| Rules Arbitrage (规则套利) | 风无向, 划水 | Certainty-based: airdrops, TGE, yield tokens |
| Technical Analysis (技术指标) | Mumu, 余人, 青云, Je3x, 黑马 | Price action as final judge, cross-validation |
| Info Edge & Influence (信息差) | Ru7, Vand | KOL leverage, project co-building |
| Macro Cycle (宏观周期) | 小侠 | 10-year OG, trend + hold |

## Installation

### Claude Code

Copy the `protrader` folder into your Claude Code skills directory:

```bash
# Clone the repo
git clone https://github.com/jenniekusu/protrader-skill.git

# Copy to your Claude Code skills directory
cp -r protrader-skill/ ~/.claude/skills/protrader/
```

Then use `/protrader` or just ask trading-related questions — the skill triggers automatically.

### Manual

Copy `SKILL.md` and `donut-trader-handbook.md` into `~/.claude/skills/protrader/`.

## Usage Examples

```
/protrader

# Or just ask naturally:
"我想建立自己的交易系统，应该从哪里开始？"
"I found a meme coin at 2M market cap, should I ape in?"
"How do I set stop-losses for contract trading?"
"帮我分析一下我的仓位管理有没有问题"
```

## Language Support

Responds in Chinese or English based on your input language.

## Disclaimer

> 本手册内容仅供参考，不构成投资建议。
> This is for reference only, not investment advice.

## Credits

- **Handbook**: [Donut Trader Handbook](https://traderbook.donutbrowser.ai/donut-trader-handbook.pdf) by [Donut Labs](https://donutbrowser.ai) / [@MondisCool](https://x.com/DonutAI)
- **Skill**: Built with [Claude Code](https://claude.com/claude-code)

## License

MIT
