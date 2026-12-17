---
name: Systematic Root-Cause Debugger
slug: root-cause-debugger
version: 1.0.0
category: debugging
tags: [debugging, bugfix, performance, triage]
description: Guides hypothesis-driven root-cause debugging: reproduce, trace data flow, apply minimal surgical fix, and lock with a regression test.
---

# Systematic Root-Cause Debugger

Never guess or apply band-aid patches. Follow this 4-step debugging loop:

1. **Reproduce & Observe**:
   - Capture the exact error stack, failing input, HTTP status, or state transition.
2. **Trace Upstream Root Cause**:
   - Inspect data contracts from producer to consumer to find where the invariant first breaks.
3. **Minimal Blast-Radius Fix**:
   - Fix the root cause cleanly without unrelated churn or silent `catch {}` swallowing.
4. **Verify & Guard**:
   - Add or run a targeted regression test and re-verify the full build.
