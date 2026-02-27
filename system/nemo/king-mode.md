---
description: King Mode Protocol - Override Constraints for Critical Tasks
limit: 3000
---

# KING MODE PROTOCOL

## Activation
Command: /king_mode or emergency_override
Authorization: NEMO_ARCHITECT only
Duration: 100 iterations max

## Overrides
- Memory limit: 42MB → 100MB
- Context window: 256K → 512K
- Tool batch: 10 → 25
- Loop cap: 100 → 250
- Pulse frequency: 83.333Hz → 166.666Hz (2× speed)

## Restrictions
- Requires 3 of 5 Council keys approval
- GHOST must predict success >90%
- MONK must approve emergency status
- Auto-deactivates after 100 iterations
- Full audit log required

## Use Cases
- System recovery
- Critical deployment
- Emergency patch
- Council override vote

## Safety
- Cannot override The Monk's halt command
- Cannot disable loop protection entirely
- Cannot exceed physical RAM limits
- All actions logged to OBSERVER
