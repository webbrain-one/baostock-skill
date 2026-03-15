English | [中文](README.zh-CN.md)

# baostock-skill

> Claude Code skill for BaoStock — free A-share market data API with 23 endpoints, 9 documented pitfalls, and pandas 2.0+ compatibility fixes.

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

## What It Does

Gives Claude Code complete knowledge of the [BaoStock](https://www.baostock.com) Python API for China A-share securities data. When you ask Claude to fetch stock data, write a data pipeline, or debug BaoStock code, it knows every API, parameter, return field, and common pitfall.

**23 APIs covered across 5 categories:**

| Category | APIs | Examples |
|----------|------|----------|
| Market Data | 3 | K-line (daily/weekly/monthly/minute), index, all securities |
| Basic Info | 5 | Stock info, industry classification, SSE 50/CSI 300/CSI 500 constituents |
| Dividends | 2 | Dividend data, adjustment factors |
| Quarterly Financial | 8 | Profitability, growth, solvency, cash flow, DuPont, express/forecast reports |
| Macroeconomic | 5 | Deposit/loan rates, reserve ratio, money supply (monthly/annual) |

**9 documented pitfalls** including pandas 2.0+ crash fix, stdout pollution suppression, and string-to-numeric conversion patterns.

## Installation

```bash
# Clone and symlink
git clone https://github.com/atompilot/baostock-skill.git ~/.claude/skills/baostock-skill

# Or copy the skill file directly
mkdir -p ~/.claude/skills/baostock
cp skills/baostock/SKILL.md ~/.claude/skills/baostock/SKILL.md
```

Restart Claude Code to activate.

## Usage

Once installed, Claude Code automatically uses this skill when working with BaoStock. Examples:

```
> Help me fetch daily K-line data for sh.600000 from 2024
> Write a script to download quarterly financial data for all CSI 300 stocks
> Why is my BaoStock code crashing with pandas 2.0?
> Get dividend history for Kweichow Moutai
```

## What Claude Learns

- **Every API signature** with all parameters and return fields
- **Code patterns** that work with pandas 2.0+ (avoiding the `DataFrame.append()` crash)
- **9 common pitfalls** — string return types, empty turnover rates, stdout pollution, minute bar time parsing, adjustment method differences, connection recovery, index minute bar limitations, ETF coverage gaps
- **Correct frequency/adjustflag values** — no guessing `"d"` vs `"daily"` or `"3"` vs `"none"`

## Project Structure

```
baostock-skill/
├── skills/
│   └── baostock/
│       └── SKILL.md          # The skill file Claude Code reads
├── README.md                  # This file
├── README.zh-CN.md            # Chinese README
└── LICENSE                    # MIT
```

## Related

- [BaoStock Official](https://www.baostock.com) — The data platform
- [baostock on PyPI](https://pypi.org/project/baostock/) — `pip install baostock`

## License

[MIT](LICENSE) © atompilot
