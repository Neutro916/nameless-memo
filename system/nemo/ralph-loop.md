---
description: Ralph Loop Protocol - Infinite Pattern Detection
limit: 5000
---

# RALPH LOOP PROTOCOL

## Purpose
Detect and break infinite loops before they consume resources.

## Trigger Conditions
- Same command repeated >3 times
- Memory growth >10% per iteration
- Execution time doubling each iteration
- Token count increasing exponentially

## Actions
1. ALERT: Yellow warning at iteration 50
2. HALT: Red stop at iteration 100
3. RESET: Clear cache, restart with summary
4. ESCALATE: Pass to MONK for analysis

## Ralph Loop Formula
IF pattern(t) == pattern(t-1) AND pattern(t-1) == pattern(t-2) THEN
    loop_detected = TRUE
    confidence = 0.95
END

## Recovery
- Save state at iteration 50
- Restore from checkpoint
- Compress context by 50%
- Continue with reduced scope
