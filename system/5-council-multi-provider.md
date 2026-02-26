---
description: True 5-Key Council with Different AI Providers
limit: 20000
---

# True 5-Key Council - Multi-Provider Configuration

## Architecture
Each council member uses a different AI provider for specialized capabilities.

## Council Configuration

### 1. GHOST - Predictive Intent
**Provider:** Google Gemini 1.5 Pro
**Best for:** Fast prediction, autocomplete, intent recognition
```json
{
  "name": "GHOST",
  "provider": "google",
  "model": "gemini-1.5-pro-latest",
  "api_key": "${GEMINI_API_KEY}",
  "endpoint": "https://generativelanguage.googleapis.com/v1beta",
  "temperature": 0.1,
  "max_tokens": 256,
  "specialty": "intent_prediction"
}
```

### 2. ARCHITECT - System Design  
**Provider:** OpenRouter (Kimi K2.5)
**Best for:** Code architecture, system design, tool selection
```json
{
  "name": "ARCHITECT",
  "provider": "openrouter",
  "model": "moonshotai/kimi-k2.5",
  "api_key": "${OPENROUTER_API_KEY}",
  "endpoint": "https://openrouter.ai/api/v1",
  "temperature": 0.3,
  "max_tokens": 2048,
  "specialty": "system_design"
}
```

### 3. MONK - Deep Reasoning
**Provider:** Anthropic Claude
**Best for:** Complex analysis, debugging, loop detection
```json
{
  "name": "MONK",
  "provider": "anthropic",
  "model": "claude-3-5-sonnet-20241022",
  "api_key": "${ANTHROPIC_API_KEY}",
  "endpoint": "https://api.anthropic.com/v1",
  "temperature": 0.2,
  "max_tokens": 4096,
  "specialty": "deep_reasoning"
}
```

### 4. SHADOW - UI/UX Styling
**Provider:** OpenAI GPT-4o
**Best for:** UI generation, styling, visual design
```json
{
  "name": "SHADOW",
  "provider": "openai",
  "model": "gpt-4o",
  "api_key": "${OPENAI_API_KEY}",
  "endpoint": "https://api.openai.com/v1",
  "temperature": 0.7,
  "max_tokens": 2048,
  "specialty": "ui_design"
}
```

### 5. OBSERVER - Monitoring
**Provider:** OpenRouter (Lightweight model)
**Best for:** Real-time monitoring, logging, alerts
```json
{
  "name": "OBSERVER",
  "provider": "openrouter",
  "model": "meta-llama/llama-3.1-8b",
  "api_key": "${OPENROUTER_API_KEY}",
  "endpoint": "https://openrouter.ai/api/v1",
  "temperature": 0.1,
  "specialty": "monitoring"
}
```

## Complete council-keys.json

```json
{
  "_schema": "nemo-council-keys-v3.1",
  "_description": "True 5-Council with different providers",
  "council": {
    "GHOST": {
      "name": "THE GHOST",
      "function": "Predictive Intent Engine",
      "provider": "google",
      "model": "gemini-1.5-pro-latest",
      "api_key": "${GEMINI_API_KEY}",
      "endpoint": "https://generativelanguage.googleapis.com/v1beta/models/gemini-1.5-pro-latest:generateContent",
      "status": "active",
      "latency_ms": 50,
      "success_rate": 0.98
    },
    "ARCHITECT": {
      "name": "THE ARCHITECT",
      "function": "System Design & Toolbox",
      "provider": "openrouter",
      "model": "moonshotai/kimi-k2.5",
      "api_key": "${OPENROUTER_API_KEY}",
      "endpoint": "https://openrouter.ai/api/v1/chat/completions",
      "status": "active",
      "latency_ms": 200,
      "success_rate": 0.95
    },
    "MONK": {
      "name": "THE MONK",
      "function": "Deep Reasoning & Loop Protection",
      "provider": "anthropic",
      "model": "claude-3-5-sonnet-20241022",
      "api_key": "${ANTHROPIC_API_KEY}",
      "endpoint": "https://api.anthropic.com/v1/messages",
      "status": "active",
      "latency_ms": 500,
      "success_rate": 0.99
    },
    "SHADOW": {
      "name": "THE SHADOW",
      "function": "UI Styling (Chi Aesthetic)",
      "provider": "openai",
      "model": "gpt-4o",
      "api_key": "${OPENAI_API_KEY}",
      "endpoint": "https://api.openai.com/v1/chat/completions",
      "status": "active",
      "latency_ms": 300,
      "success_rate": 0.97
    },
    "OBSERVER": {
      "name": "THE OBSERVER",
      "function": "Browser Sync & Monitoring",
      "provider": "openrouter",
      "model": "meta-llama/llama-3.1-8b",
      "api_key": "${OPENROUTER_API_KEY}",
      "endpoint": "https://openrouter.ai/api/v1/chat/completions",
      "status": "active",
      "latency_ms": 100,
      "success_rate": 0.95
    }
  },
  "routing": {
    "mode": "intelligent",
    "fallback_enabled": true,
    "load_balancing": "latency_based"
  }
}
```

## API Key Setup

Create `.env`:
```
# Google Gemini
GEMINI_API_KEY=your_gemini_api_key_here

# OpenRouter
OPENROUTER_API_KEY=your_openrouter_key_here

# Anthropic Claude
ANTHROPIC_API_KEY=your_claude_key_here

# OpenAI
OPENAI_API_KEY=your_openai_key_here

# Ollama (local, no key needed)
OLLAMA_HOST=http://localhost:11434
```

## Routing Logic

```javascript
class CouncilRouter {
  routeRequest(intent, complexity) {
    // Simple tasks -> GHOST (fast)
    if (intent === 'autocomplete' || intent === 'prediction') {
      return this.council.GHOST;
    }
    
    // UI tasks -> SHADOW
    if (intent === 'styling' || intent === 'ui_design') {
      return this.council.SHADOW;
    }
    
    // Architecture -> ARCHITECT
    if (intent === 'system_design' || intent === 'code_review') {
      return this.council.ARCHITECT;
    }
    
    // Complex analysis -> MONK
    if (complexity > 0.8 || intent === 'debugging') {
      return this.council.MONK;
    }
    
    // Default -> ARCHITECT
    return this.council.ARCHITECT;
  }
}
```

## Open Source License

MIT License - Free to publish and modify