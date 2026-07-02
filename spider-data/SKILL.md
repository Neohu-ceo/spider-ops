---
name: spider-data
description: "Use when: the user needs to clean scraped data, validate records, deduplicate, export to CSV/JSON/SQLite, set up data pipelines, or handle encoding issues. Post-scraping data engineering."
license: MIT
metadata:
  author: a-ma
  version: "1.0.0"
---

# Spider Data — 数据清洗入库

Parse, clean, validate, deduplicate, and store scraped data. Handles encoding nightmares, schema enforcement, and incremental sync.

## Data Pipeline

```
Raw HTML/JSON → parse_extract → clean_normalize → validate → deduplicate → store
```

## Parse & Extract

### HTML → Structured Records
```python
from bs4 import BeautifulSoup
import re

def extract_text(el, selector, default=""):
    """Safe text extraction with fallback."""
    target = el.select_one(selector) if selector else el
    return target.get_text(strip=True) if target else default

def extract_attr(el, selector, attr, default=""):
    target = el.select_one(selector) if selector else el
    return target.get(attr, default) if target else default

def extract_num(text):
    """Extract first number from string. '1,234.56元' → 1234.56"""
    cleaned = re.sub(r"[^\d.]", "", text.replace(",", ""))
    try:
        return float(cleaned)
    except ValueError:
        return None
```

### JSON API → Flat Records
```python
def flatten_json(nested, parent_key="", sep="_"):
    """Flatten nested JSON for CSV export."""
    items = {}
    for k, v in nested.items():
        new_key = f"{parent_key}{sep}{k}" if parent_key else k
        if isinstance(v, dict):
            items.update(flatten_json(v, new_key, sep))
        elif isinstance(v, list):
            items[new_key] = json.dumps(v, ensure_ascii=False)  # keep as string
        else:
            items[new_key] = v
    return items
```

## Clean & Normalize

```python
import unicodedata

CLEANERS = {
    "text": lambda s: s.strip() if s else "",
    "url": lambda s: s.strip().split("?")[0] if s else "",  # strip tracking params
    "price": lambda s: float(re.sub(r"[^\d.]", "", str(s))) if s else 0.0,
    "date": lambda s: dateparser.parse(s).isoformat() if s else None,
    "unicode": lambda s: unicodedata.normalize("NFKC", s) if s else "",
    "whitespace": lambda s: re.sub(r"\s+", " ", s).strip() if s else "",
}

def clean_record(record, field_map):
    """Apply cleaners by field name. field_map: {field: [cleaner_names]}"""
    cleaned = {}
    for field, cleaners in field_map.items():
        val = record.get(field, "")
        for c in cleaners:
            val = CLEANERS[c](val)
        cleaned[field] = val
    return cleaned
```

## Validate

```python
from dataclasses import dataclass
from typing import Any, Callable

@dataclass
class FieldRule:
    name: str
    required: bool = True
    type_check: type = str
    min_len: int = 0
    max_len: int = 10000
    pattern: str | None = None  # regex
    custom: Callable[[Any], bool] | None = None

def validate(records, rules):
    """Validate records against schema. Returns (passed, failed_with_reasons)."""
    passed, failed = [], []
    for i, rec in enumerate(records):
        errors = []
        for rule in rules:
            val = rec.get(rule.name)
            if val is None or val == "":
                if rule.required:
                    errors.append(f"{rule.name}: required but missing")
                continue
            if not isinstance(val, rule.type_check):
                errors.append(f"{rule.name}: expected {rule.type_check}, got {type(val)}")
            if isinstance(val, str):
                if len(val) < rule.min_len:
                    errors.append(f"{rule.name}: too short ({len(val)} < {rule.min_len})")
                if len(val) > rule.max_len:
                    errors.append(f"{rule.name}: too long ({len(val)} > {rule.max_len})")
                if rule.pattern and not re.match(rule.pattern, val):
                    errors.append(f"{rule.name}: pattern mismatch")
            if rule.custom and not rule.custom(val):
                errors.append(f"{rule.name}: custom validation failed")
        if errors:
            failed.append({"index": i, "record": rec, "errors": errors})
        else:
            passed.append(rec)
    return passed, failed
```

## Deduplicate

```python
def deduplicate(records, key_fields=None):
    """Dedup by key fields, keeping first occurrence."""
    if key_fields is None:
        seen = set()
        unique = []
        for r in records:
            h = hash(json.dumps(r, sort_keys=True, default=str))
            if h not in seen:
                seen.add(h)
                unique.append(r)
        return unique
    seen = set()
    unique = []
    for r in records:
        key = tuple(str(r.get(f, "")) for f in key_fields)
        if key not in seen:
            seen.add(key)
            unique.append(r)
    return unique
```

## Storage Backends

### JSON (default — small datasets)
```python
def save_json(records, path):
    path = Path(path)
    path.parent.mkdir(parents=True, exist_ok=True)
    path.write_text(json.dumps(records, ensure_ascii=False, indent=2))
    return path
```

### CSV (spreadsheet-friendly)
```python
def save_csv(records, path):
    if not records:
        return None
    path = Path(path)
    path.parent.mkdir(parents=True, exist_ok=True)
    keys = list(records[0].keys())
    with open(path, "w", newline="", encoding="utf-8-sig") as f:  # BOM for Excel
        writer = csv.DictWriter(f, fieldnames=keys)
        writer.writeheader()
        writer.writerows(records)
    return path
```

### SQLite (incremental / large datasets)
```python
import sqlite3

def init_db(db_path, table_name, schema_sql):
    """CREATE TABLE IF NOT EXISTS."""
    conn = sqlite3.connect(db_path)
    conn.execute(schema_sql)
    conn.commit()
    return conn

def upsert_sqlite(conn, table, records, unique_keys):
    """INSERT OR REPLACE by unique_keys."""
    if not records:
        return
    keys = list(records[0].keys())
    placeholders = ", ".join(["?"] * len(keys))
    cols = ", ".join(keys)
    sql = f"INSERT OR REPLACE INTO {table} ({cols}) VALUES ({placeholders})"
    rows = [[r.get(k) for k in keys] for r in records]
    conn.executemany(sql, rows)
    conn.commit()
    return len(rows)
```

## Encoding Issues

```python
# Auto-detect encoding
import chardet

def read_with_encoding(raw_bytes):
    detected = chardet.detect(raw_bytes)
    encoding = detected["encoding"] or "utf-8"
    return raw_bytes.decode(encoding, errors="replace")

# Response decoding
resp = requests.get(url)
resp.encoding = resp.apparent_encoding  # auto-detect from content
html = resp.text
```
