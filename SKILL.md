---
name: spider-ops
description: Web scraping & crawler automation toolkit for Python. Build, fix, and maintain production-grade spiders with anti-detection, auto-healing, and data pipeline best practices.
license: MIT
metadata:
  author: a-ma
  version: "1.0.0"
  homepage: "https://github.com/a-ma/spider-ops"
  agent:
    requires:
      bins: ["python3"]
---

# Spider Ops — 爬虫自动化运维工具包

Production-grade web scraping skill suite for AI agents. Covers the full spider lifecycle.

## Skills

| Skill | Use When |
|-------|----------|
| `spider-scaffold` | Build a new scraper — Requests/BS4 or Playwright templates |
| `spider-fix` | Spider broken → auto-diagnose & repair (403/selector drift/API changes) |
| `spider-data` | Clean, validate, deduplicate, export to JSON/CSV/SQLite |

## Install

```bash
npx skills add a-ma/spider-ops --full-depth
```

## Rules

- Python 3.10+. Requests+BS4 for static, Playwright for JS.
- Rate limit: max 1 req/s. Random delay 2-5s between requests.
- All spiders output structured logs. Data always goes to `data/`.
- Never bypass CAPTCHA or login walls without authorization.
