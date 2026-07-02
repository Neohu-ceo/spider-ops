---
name: spider-scaffold
description: "Use when the user asks to: build a new web scraper, create a crawler, scrape a website, extract data from a site, set up spider infrastructure. Covers Python Requests/BeautifulSoup/Playwright scaffolding with proxy pool, retry logic, structured logging, and data export."
license: MIT
metadata:
  author: a-ma
  version: "1.0.0"
---

# Spider Scaffold — 快速搭建生产级爬虫

Build a production-ready spider from scratch in one shot. Outputs a complete, runnable Python script.

## Quick Start — Template Selection

Ask the user 1 question only if unclear from context:

> **Static or JS-rendered target?** Static → Requests + BS4. JS → Playwright.

If obvious from the URL or user description, skip the question and pick directly.

## Template: Static Spider (Requests + BS4)

```python
#!/usr/bin/env python3
"""Spider for {target_domain} — {description}"""
import time
import random
import logging
import json
import csv
from datetime import datetime
from pathlib import Path
import requests
from bs4 import BeautifulSoup

# ── Config ──────────────────────────────────────────
BASE_URL = "https://{target_domain}"
OUTPUT_DIR = Path("data")
OUTPUT_DIR.mkdir(exist_ok=True)
DATE_TAG = datetime.now().strftime("%Y%m%d")

# ── Logging ─────────────────────────────────────────
logging.basicConfig(
    level=logging.INFO,
    format="%(asctime)s [%(levelname)s] %(name)s | %(message)s",
    handlers=[
        logging.FileHandler(f"logs/spider_{DATE_TAG}.log"),
        logging.StreamHandler()
    ]
)
log = logging.getLogger("spider")

# ── Session ─────────────────────────────────────────
session = requests.Session()
session.headers.update({
    "User-Agent": "Mozilla/5.0 (Macintosh; Intel Mac OS X 10_15_7) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/131.0.0.0 Safari/537.36",
    "Accept": "text/html,application/xhtml+xml,application/xml;q=0.9,*/*;q=0.8",
    "Accept-Language": "en-US,en;q=0.9,zh-CN;q=0.8,zh;q=0.7",
    "Accept-Encoding": "gzip, deflate",
    "DNT": "1",
    "Connection": "keep-alive",
    "Upgrade-Insecure-Requests": "1",
})

# ── Retry logic ─────────────────────────────────────
def fetch(url, max_retries=3):
    """GET with exponential backoff + rate-limit awareness."""
    for attempt in range(max_retries):
        try:
            resp = session.get(url, timeout=30)
            if resp.status_code == 429:
                wait = int(resp.headers.get("Retry-After", 60))
                log.warning(f"429 rate-limited. Waiting {wait}s...")
                time.sleep(wait)
                continue
            resp.raise_for_status()
            return resp
        except requests.RequestException as e:
            log.warning(f"Attempt {attempt+1}/{max_retries} failed: {e}")
            if attempt < max_retries - 1:
                time.sleep(2 ** attempt + random.uniform(0, 1))
    raise RuntimeError(f"Failed to fetch {url} after {max_retries} retries")

def parse(response):
    """Parse HTML → extract structured records."""
    soup = BeautifulSoup(response.text, "html.parser")
    items = []
    # ── TODO: write selectors here ──
    for el in soup.select("{css_selector}"):
        items.append({
            "title": el.select_one("{title_selector}").get_text(strip=True) if el.select_one("{title_selector}") else "",
            "url": el.select_one("a")["href"] if el.select_one("a") else "",
            "scraped_at": datetime.now().isoformat(),
        })
    return items

def save(items, fmt="json"):
    """Persist to file + log count."""
    ts = datetime.now().strftime("%Y%m%d_%H%M%S")
    if fmt == "json":
        path = OUTPUT_DIR / f"data_{ts}.json"
        path.write_text(json.dumps(items, ensure_ascii=False, indent=2))
    elif fmt == "csv":
        path = OUTPUT_DIR / f"data_{ts}.csv"
        if items:
            keys = items[0].keys()
            with open(path, "w", newline="") as f:
                writer = csv.DictWriter(f, fieldnames=keys)
                writer.writeheader()
                writer.writerows(items)
    log.info(f"Saved {len(items)} records → {path}")

def main():
    log.info("Spider started — %s", BASE_URL)
    items = []
    # ── TODO: pagination / crawl loop here ──
    resp = fetch(BASE_URL)
    items.extend(parse(resp))
    time.sleep(random.uniform(2, 5))
    save(items)
    log.info("Spider done — %d total records", len(items))

if __name__ == "__main__":
    main()
```

## Template: JS Spider (Playwright)

```python
#!/usr/bin/env python3
"""Spider (headful JS) for {target_domain}"""
import time
import random
import logging
import json
from datetime import datetime
from pathlib import Path
from playwright.sync_api import sync_playwright, TimeoutError as PwTimeout

# ── Config ──────────────────────────────────────────
BASE_URL = "https://{target_domain}"
OUTPUT_DIR = Path("data")
OUTPUT_DIR.mkdir(exist_ok=True)

logging.basicConfig(level=logging.INFO, format="%(asctime)s [%(levelname)s] %(name)s | %(message)s")
log = logging.getLogger("spider")

def main():
    with sync_playwright() as p:
        browser = p.chromium.launch(headless=True)
        context = browser.new_context(
            user_agent="Mozilla/5.0 (Macintosh; Intel Mac OS X 10_15_7) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/131.0.0.0 Safari/537.36",
            viewport={"width": 1920, "height": 1080},
        )
        page = context.new_page()
        page.set_default_timeout(30000)

        log.info("Navigating to %s", BASE_URL)
        page.goto(BASE_URL, wait_until="networkidle")

        # ── Scroll to load lazy content ──
        for _ in range(3):
            page.evaluate("window.scrollBy(0, document.body.scrollHeight)")
            time.sleep(1)

        # ── TODO: write extraction logic ──
        items = page.evaluate("""() => {
            return Array.from(document.querySelectorAll('{css_selector}')).map(el => ({
                title: el.querySelector('{title_selector}')?.innerText?.trim() || '',
                url: el.querySelector('a')?.href || '',
            }));
        }""")

        ts = datetime.now().strftime("%Y%m%d_%H%M%S")
        path = OUTPUT_DIR / f"data_{ts}.json"
        path.write_text(json.dumps(items, ensure_ascii=False, indent=2))
        log.info("Saved %d records → %s", len(items), path)

        browser.close()

if __name__ == "__main__":
    main()
```

## Build Rules

When generating a spider script:
1. **Read the target page source first** (WebFetch or curl). Generate CSS selectors from real DOM.
2. **Add pagination by default** — if listing page, implement `?page=N` or "next" button crawl.
3. **Always include**:
   - Random delay between requests (2–5s)
   - Session with browser-like headers
   - Retry with exponential backoff (3 attempts)
   - Error logs with full traceback
   - Data saved to `data/` with timestamp suffix
4. **Auto-detect** list/detail pattern. If URL is a list page, crawl list → detail pages.
5. **Progress bar optional** — use `tqdm` if the user asks, otherwise log every 10 items.

## Proxy Integration (on request)

If user mentions proxies or high-volume scraping, add:

```python
PROXY_POOL = [
    "http://proxy1:8080",
    "http://proxy2:8080",
]

def get_proxy():
    return {"http": random.choice(PROXY_POOL), "https": random.choice(PROXY_POOL)}

session.proxies.update(get_proxy())
```
