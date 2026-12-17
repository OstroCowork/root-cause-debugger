# Systematic Root-Cause Debugger (`root-cause-debugger`)

[![License: Apache-2.0](https://img.shields.io/badge/License-Apache--2.0-blue.svg)](https://www.apache.org/licenses/LICENSE-2.0)
[![Version](https://img.shields.io/badge/Version-v1.0.0-brightgreen.svg)](./CHANGELOG.md)
[![Type](https://img.shields.io/badge/Type-skills-7c3aed.svg)](https://marketplace.ostrojs.com/skills/root-cause-debugger)
[![Category](https://img.shields.io/badge/Category-debugging-f59e0b.svg)](https://marketplace.ostrojs.com/skills/root-cause-debugger)
[![Marketplace](https://img.shields.io/badge/Marketplace-Ostro%20Cowork-0ea5e9.svg)](https://marketplace.ostrojs.com/skills/root-cause-debugger)
[![Team](https://img.shields.io/badge/Team-%40OstroCowork%2Fskills-1f2937.svg)](https://github.com/OstroCowork/root-cause-debugger)

Guides hypothesis-driven root-cause debugging: reproduce, trace data flow, apply minimal surgical fix, and lock with a regression test.

---

## Package Files

| File | Purpose |
| :--- | :--- |
| [`ostro.manifest.json`](./ostro.manifest.json) | Canonical skill package manifest, governance metadata, and repository links |
| [`SKILL.md`](./SKILL.md) | Primary skill instructions, frontmatter metadata, and 4-step debugging loop |
| [`references/triage-matrix.md`](./references/triage-matrix.md) | Common root-cause failure categories for structured triage |
| [`CHANGELOG.md`](./CHANGELOG.md) | Release history (`1.0.0` baseline) |
| [`README.md`](./README.md) | Package overview and documentation |

---

## Scope & Activation

- **Extension Type:** `skills`
- **Category:** `debugging`
- **Publisher Tier:** `official_default`
- **Audience:** `agent_callable`
- **Removable:** `true`
- **Activation Tags:** `debugging`, `bugfix`, `performance`, `triage`

---

## Core Rules & Checklists (`SKILL.md`)

Never guess or apply band-aid patches. Follow this 4-step debugging loop:

1. **Reproduce & Observe**
   - Capture the exact error stack, failing input, HTTP status, or state transition.
2. **Trace Upstream Root Cause**
   - Inspect data contracts from producer to consumer to find where the invariant first breaks.
3. **Minimal Blast-Radius Fix**
   - Fix the root cause cleanly without unrelated churn or silent `catch {}` swallowing.
4. **Verify & Guard**
   - Add or run a targeted regression test and re-verify the full build.

---

## Included References (`references/`)

- **[`references/triage-matrix.md`](./references/triage-matrix.md)** — *Root-Cause Triage Matrix*:
  1. Contract mismatch (DTO vs SQL column)
  2. Stale cache / missing invalidation
  3. Async race / unhandled rejection
  4. Path / URL normalization edge case

---

## Install & Links

- **Ostro Marketplace:** [https://marketplace.ostrojs.com/skills/root-cause-debugger](https://marketplace.ostrojs.com/skills/root-cause-debugger)
- **Repository:** [https://github.com/OstroCowork/root-cause-debugger](https://github.com/OstroCowork/root-cause-debugger)
- **Issues:** [https://github.com/OstroCowork/root-cause-debugger/issues](https://github.com/OstroCowork/root-cause-debugger/issues)

---

Copyright © 2026 Amar Kumar Singh (OstroJS / Ostro Cowork) — Apache-2.0
