---
name: spider-fix
description: "Use when: a spider is broken, returning errors, getting blocked (403/429), returning empty results, or throwing selector/exceptions. Auto-diagnoses root cause and rewrites the fix with minimal changes."
license: MIT
metadata:
  author: a-ma
  version: "1.0.0"
---

# Spider Fix — 爬虫自修复

Autonomous spider diagnosis and repair. Run the broken spider, capture the error, fetch the live page, and rewrite only the broken parts.

## Fix Protocol

```
1. RUN    → Execute spider, capture full stderr/stdout
2. DIAG   → Classify error into one of 5 categories
3. FETCH  → Pull live target page HTML
4. REWRITE → Apply the matching fix template below
5. TEST   → Run twice. Both passes = fixed.
6. RECORD → Append fix case to knowledge base
```

## Error Categories & Fix Templates

### 1. Selector Drift (CSS/XPath → empty results)

**Symptoms**: No errors, but `items=[]` or specific fields are `None`.
**Diagnosis**: Compare old selector vs live DOM.

**Fix**:
```python
# Fetch the live page, re-inspect target elements
# Generate new selector from current DOM structure
# Common patterns to try first (in order):
#  1. data-testid or data-* attributes (most stable)
#  2. Class names that look auto-generated → switch to structural selectors
#  3. XPath containing text() for text-anchored elements

# OLD (broken):
items = soup.select(".product-card-v2")

# NEW (fixed — after inspecting live DOM):
items = soup.select("[data-testid='product-card']")  # prefer data-attrs
# or: items = soup.select("div.product-list > div[class*='card']")
```

**Verification**: Print `len(items)` before/after — must be > 0.

### 2. HTTP 403 / Anti-Bot Block

**Symptoms**: `requests.exceptions.HTTPError: 403` or Cloudflare/challenge page HTML.
**Diagnosis**: Check response headers for `cf-chl-*`, `Server: cloudflare`.

**Fix (apply in order until one works)**:
```python
# Level 1: Update headers
session.headers.update({
    "User-Agent": "Mozilla/5.0 (Macintosh; Intel Mac OS X 10_15_7) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/131.0.0.0 Safari/537.36",
    "Accept": "text/html,application/xhtml+xml,application/xml;q=0.9,image/avif,image/webp,*/*;q=0.8",
    "Accept-Language": "en-US,en;q=0.9",
    "Cache-Control": "max-age=0",
    "Sec-Fetch-Dest": "document",
    "Sec-Fetch-Mode": "navigate",
    "Sec-Fetch-Site": "none",
    "Sec-Fetch-User": "?1",
    "sec-ch-ua": '"Google Chrome";v="131"',
    "sec-ch-ua-mobile": "?0",
    "sec-ch-ua-platform": '"macOS"',
})

# Level 2: Add request delay (if not already present)
# Before each request:
time.sleep(random.uniform(3, 7))  # was: 2-5 → bump to 3-7

# Level 3: Rotate proxy (if available)
session.proxies = {"http": random.choice(PROXY_POOL), "https": random.choice(PROXY_POOL)}

# Level 4: Switch to Playwright (last resort)
# If static approach keeps getting blocked, rewrite to Playwright template
# Add: stealth.min.js injection, viewport randomization, mouse movement
```

### 3. HTTP 429 / Rate Limiting

**Symptoms**: `429 Too Many Requests`.
**Fix**:
```python
# Add Retry-After header reading
if resp.status_code == 429:
    retry_after = int(resp.headers.get("Retry-After", 60))
    log.warning(f"Rate limited. Backing off {retry_after}s")
    time.sleep(retry_after)
    continue

# Also: increase base delay
MIN_DELAY = 5  # was: 2
MAX_DELAY = 10 # was: 5
time.sleep(random.uniform(MIN_DELAY, MAX_DELAY))
```

### 4. API Signature / JSON Structure Change

**Symptoms**: `KeyError`, `TypeError` on JSON field access, different response shape.
**Diagnosis**: Compare old vs new API response schema.

**Fix**:
```python
# Use .get() with defaults instead of direct key access
# OLD: title = item["title"]
# NEW: title = item.get("title") or item.get("name") or item.get("productTitle", "")

# For nested changes, add schema versioning:
def parse_v2(response_json):
    """Handle new API schema."""
    return [{
        "id": r.get("productId") or r.get("id"),
        "title": r.get("title") or r.get("productName", ""),
        "price": float(r.get("price", {}).get("current", 0)),
    } for r in response_json.get("data", {}).get("items", response_json)]

# Auto-detect schema version from response keys
if "data" in response_json and "items" in response_json["data"]:
    return parse_v2(response_json)
else:
    return parse_v1(response_json)
```

### 5. Dependency Missing

**Symptoms**: `ModuleNotFoundError`, `ImportError`.
**Fix**:
```bash
pip install {missing_package}
# If version conflict:
pip install {missing_package}=={compatible_version}
```

## Post-Fix Test

```bash
# Must pass 2 consecutive runs
python spider.py && python spider.py
echo "Exit: $?"
# Both must return 0 and output non-empty data
```

## Knowledge Base Entry

After successful fix, append to knowledge base:
```
## {date} - {error_type} - {target_domain}
**Error**: {error_summary}
**Root cause**: {diagnosis}
**Fix**: {one-line fix description}
**Diff**: {key lines changed}
```
