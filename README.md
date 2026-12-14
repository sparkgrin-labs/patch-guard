# Patch-Guard: Atomic Code-Patch Engine & Multi-File Rollback Guard

[![Python](https://img.shields.io/badge/Python-3.10%2B-blue.svg)](https://python.org)
[![Dependencies](https://img.shields.io/badge/Dependencies-0%20Pip-emerald.svg)](#deliverables)
[![QA](https://img.shields.io/badge/QA%20Audit-100%25%20Pass-green.svg)](#deliverables)
[![License](https://img.shields.io/badge/License-As--Is%20Commercial-blueviolet.svg)](LICENSE)
[![Whop](https://img.shields.io/badge/Whop-Instant%20Access-cyan.svg)](https://whop.com/checkout/plan_yv2PxX3RZqAYj)

![Architecture Banner](banner.jpg)

> **Official Technical Specification & Architecture Hub**  
> **Instant Access & Full Uncompiled Source Code:** [Patch-Guard: Atomic Code-Patch Engine & Multi-File Rollback Guard on Whop ($29 USD)](https://whop.com/checkout/plan_yv2PxX3RZqAYj)  
> **Interactive Portal & Documentation:** [https://sparkgrin-labs.github.io/articles/patch-guard.html](https://sparkgrin-labs.github.io/articles/patch-guard.html)

---

## Overview
When autonomous Python coding agents apply multi-file edits, raw `git apply` fails on off-by-one hunk line numbers or whitespace drift, naive fuzzy matchers silently corrupt duplicate functions, mid-batch Python `SyntaxError`s leave repositories half-mutated, and parallel agent/IDE writes trigger silent TOCTOU overwrites. **Patch-Guard** executes Unified Diffs and `SEARCH/REPLACE` blocks inside all-or-nothing, syntax-verified, SQLite WAL-journaled multi-file transactions in **100% Python 3.10+ Standard Library** (zero pip dependencies).

### Core Failure Modes Eliminated
| Failure Mode | Standard Naive Patch Tool | Patch-Guard Guarantee |
|---|---|---|
| **Stale Diffs & Silent Duplicate Edits** | `git apply` breaks on stale line numbers; fuzzy match guesses wrong function | 4-tier matcher (`EXACT_AT_HINT` -> `EXACT_UNIQUE` -> `WHITESPACE_NORMALIZED` -> `INDENT_SHIFTED`) strictly rejects ambiguity (`REJECTED_AMBIGUOUS_MATCH`) with exact `candidate_lines` |
| **Partial Multi-File & Syntax Corruption** | File #3 `SyntaxError` or write crash leaves files #1-#2 mutated on disk | Memory staging + pre-commit Python `ast.parse()` / `json.loads()` + custom hooks + atomic `os.replace()` + auto-reverse on error + SQLite WAL `rollback(tx_id)` |
| **TOCTOU Concurrent Clobbering** | Parallel agents or IDE saves silently overwrite newer edits | SHA-256 optimistic concurrency (`snapshot_hash()` / `expected_sha256`) enforced inside SQLite WAL `BEGIN IMMEDIATE` lock (`REJECTED_STALE_FILE`) |
| **Workspace Escape & Encoding Destruction** | `../`, symlink escapes, `.env`/`.git` overwrites, binary corruption, CRLF flips | Canonical workspace jail, protected glob deny-lists, NUL-byte/UTF-8 guard, and byte-exact CRLF + UTF-8 BOM preservation |

### Quickstart Integration Snippet
```python
from patch_guard import PatchGuard, GuardConfig

config = GuardConfig.from_json_file("patch-guard_config.json")

with PatchGuard(config) as guard:
    expected = {"src/service.py": guard.snapshot_hash("src/service.py")}
    res = guard.apply_search_replace(llm_patch_output, expected_hashes=expected)
    if not res.ok:
        print(res.status.value, [d.to_dict() for d in res.diagnostics])
    else:
        print(f"Committed {res.tx_id} ({len(res.files)} files)")
        # Roll back every touched file atomically if downstream tests fail:
        # guard.rollback(res.tx_id)
```

### Transparent Capability Boundaries
- **What it IS:** Deterministic, zero-dependency Python 3.10+ code-patch engine (Unified Diff + `SEARCH/REPLACE`), pre-commit Python AST / JSON / custom validator gate, SHA-256 optimistic concurrency lock, and SQLite WAL multi-file rollback journal.
- **What it IS NOT:** Not an LLM code generator, not a full Git VCS replacement (no branch/3-way merge history), and built-in syntax checks cover Python + JSON (other languages plug in via `register_validator()`).

### Empirical Benchmarks
- **Zero Pip Dependencies:** 100% Python 3.10+ Standard Library (`ast`, `sqlite3`, `hashlib`, `difflib`, `json`, `tempfile`, `threading`).
- **Dry-Run Validation + AST/Diff Preview (n=200):** `~0.5 ms` average (`~0.6 ms` p95).
- **2-File Atomic SQLite WAL Commit + AST/JSON Check (n=100, Windows NTFS):** `~15.9 ms` average (`~27.7 ms` p95, `~63 tx/sec`).
- **Concurrency Safety:** 8-thread simultaneous barrier race commits strictly 1/8 caller and cleanly rejects 7/8 with `REJECTED_STALE_FILE`.
- **Test Suite:** 20/20 certified black-box assertion harness (100% pass).

---

## Deliverables in Paid Commercial Package ($29 USD)
Purchasing this standalone codebase grants perpetual, royalty-free commercial access to:
- **Full Uncompiled Source Code:** 100% Python Standard Library implementation.
- **Certified QA Test Harness:** Standalone assertion suite verifying all edge cases.
- **Schema & Configurations:** Production-ready JSON configuration schemas.
- **Lifetime As-Is Commercial License:** Modify, inspect, and embed in unlimited individual and commercial deployments.

**[Download Complete Codebase on Whop ($29 USD)](https://whop.com/checkout/plan_yv2PxX3RZqAYj)**

---

## Legal & License Terms
Distributed under the **As-Is (No Support Included)** Commercial License by **Open Automation Collective / Sparkgrin@Labs**.  
The software is provided 'as is', without warranty of any kind. This purchase grants lifetime source code access for individual/commercial deployment. No ongoing maintenance, feature requests, or technical support tickets are included.
