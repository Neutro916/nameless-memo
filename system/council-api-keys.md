---
description: NEMO 5-Key Council API Configuration
limit: 20000
---

# NEMO 5-Key Council API Keys

## Current API Key
```
sk-DcGBn2Dk79EWUqEhtDU25gKnPwlAw5H3FrccWa7xOCZgvfyR
```
Provider: Zai/GLM-4.7 (via OpenRouter or similar)

## council-keys.json
```json
{
  "_schema": "nemo-council-keys-v3.1",
  "_last_updated": "2026-02-06",
  "council": {
    "GHOST": {
      "name": "THE GHOST",
      "function": "Predictive Intent Engine",
      "api_key": "sk-DcGBn2Dk79EWUqEhtDU25gKnPwlAw5H3FrccWa7xOCZgvfyR",
      "provider": "zai-glm-4.7",
      "endpoint": "https://api.openrouter.ai/api/v1",
      "status": "active"
    },
    "ARCHITECT": {
      "name": "THE ARCHITECT",
      "function": "System Design & Toolbox",
      "api_key": "sk-DcGBn2Dk79EWUqEhtDU25gKnPwlAw5H3FrccWa7xOCZgvfyR",
      "provider": "zai-glm-4.7",
      "endpoint": "https://api.openrouter.ai/api/v1",
      "status": "active"
    },
    "MONK": {
      "name": "THE MONK",
      "function": "Deep Reasoning & Loop Protection",
      "api_key": "sk-DcGBn2Dk79EWUqEhtDU25gKnPwlAw5H3FrccWa7xOCZgvfyR",
      "provider": "zai-glm-4.7",
      "endpoint": "https://api.openrouter.ai/api/v1",
      "status": "active"
    },
    "SHADOW": {
      "name": "THE SHADOW",
      "function": "UI Styling (Chi Aesthetic)",
      "api_key": "sk-DcGBn2Dk79EWUqEhtDU25gKnPwlAw5H3FrccWa7xOCZgvfyR",
      "provider": "zai-glm-4.7",
      "endpoint": "https://api.openrouter.ai/api/v1",
      "status": "active"
    },
    "OBSERVER": {
      "name": "THE OBSERVER",
      "function": "Browser Sync & Monitoring",
      "api_key": "sk-DcGBn2Dk79EWUqEhtDU25gKnPwlAw5H3FrccWa7xOCZgvfyR",
      "provider": "zai-glm-4.7",
      "endpoint": "https://api.openrouter.ai/api/v1",
      "status": "active"
    }
  },
  "fallback_provider": {
    "name": "OpenRouter",
    "url": "https://openrouter.ai",
    "models": [
      "anthropic/claude-3.5-sonnet",
      "openai/gpt-4o",
      "google/gemini-pro",
      "meta-llama/llama-3.1-405b"
    ]
  }
}
```

## Alternative Providers (for diversity)

### OpenRouter (Recommended)
- URL: https://openrouter.ai/keys
- Models: Claude, GPT-4, Llama, Gemini
- Free tier: Yes

### Anthropic (Claude)
- URL: https://console.anthropic.com/
- Model: claude-3-5-sonnet-20241022
- Free tier: $5 credit

### OpenAI (GPT-4)
- URL: https://platform.openai.com/api-keys
- Model: gpt-4o
- Free tier: No ($5+ required)

### Google (Gemini)
- URL: https://aistudio.google.com/app/apikey
- Model: gemini-1.5-pro
- Free tier: Yes (generous)

## Environment Variables (.env)
```
GHOST_API_KEY=sk-DcGBn2Dk79EWUqEhtDU25gKnPwlAw5H3FrccWa7xOCZgvfyR
ARCHITECT_API_KEY=sk-DcGBn2Dk79EWUqEhtDU25gKnPwlAw5H3FrccWa7xOCZgvfyR
MONK_API_KEY=sk-DcGBn2Dk79EWUqEhtDU25gKnPwlAw5H3FrccWa7xOCZgvfyR
SHADOW_API_KEY=sk-DcGBn2Dk79EWUqEhtDU25gKnPwlAw5H3FrccWa7xOCZgvfyR
OBSERVER_API_KEY=sk-DcGBn2Dk79EWUqEhtDU25gKnPwlAw5H3FrccWa7xOCZgvfyR
```

## Council Functions

| Key | Name | Role | Best For |
|-----|------|------|----------|
| 1 | GHOST | Prediction | CLI acceleration, intent prediction |
| 2 | ARCHITECT | Design | System architecture, code patterns |
| 3 | MONK | Reasoning | Deep analysis, loop protection |
| 4 | SHADOW | UI/UX | Chi aesthetic styling, visuals |
| 5 | OBSERVER | Monitoring | Browser sync, real-time tracking |

## Activation Status
Current: **5/5 ACTIVE** ✅

All keys are using the same API key (single provider). For optimal performance, consider using different providers for each key.