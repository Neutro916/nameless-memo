---
description: Nemo Conductor Orchestrator skill - manages NEMO council, API keys, deep codebase analysis, and memory initialization
limit: 20000
---

---
name: nemo-conductor
description: Manages the NEMO v3.1 conductor orchestration system with full GUI, RF spectrum scanning, multi-codebase analysis, Supabase backend integration, and config recovery. Cross-platform CLI+TUI+GUI with 5-Key Council activation.
---

# NEMO Conductor Orchestrator v3.1 - FULL SYSTEM

Complete NEMO system with CLI + TUI + GUI + Supabase Backend + RF Spectrum + Multi-Codebase Analysis + Config Recovery

## Quick Start

### 1. Initialize & Setup Supabase
```bash
# Run the SQL in Supabase SQL Editor to create tables:
# - atoms (brain knowledge)
# - task_queue
# - node_messages

# 2. Configure environment
copy .env.example .env
# Edit .env with your Supabase credentials
```

### 2. Launch Full System
```bash
# Start backend (connects to Supabase)
node .skills/nemo-conductor/gui/backend/server.js

# Open GUI
# http://localhost:7777
```

## Supabase Database Schema

### atoms table - Brain Knowledge
```sql
CREATE TABLE IF NOT EXISTS atoms (
  id SERIAL PRIMARY KEY,
  content TEXT,
  type VARCHAR(50),
  domain VARCHAR(50),
  aspect VARCHAR(50),
  phase VARCHAR(50),
  source VARCHAR(100),
  created TIMESTAMP DEFAULT NOW()
);
```

### task_queue - Task Management
```sql
CREATE TABLE IF NOT EXISTS task_queue (
  id SERIAL PRIMARY KEY,
  task TEXT,
  assignee VARCHAR(50),
  priority INTEGER DEFAULT 5,
  status VARCHAR(20) DEFAULT 'pending',
  created TIMESTAMP DEFAULT NOW()
);
```

### node_messages - Trinity Comms
```sql
CREATE TABLE IF NOT EXISTS node_messages (
  id SERIAL PRIMARY KEY,
  from_node VARCHAR(50),
  to_node VARCHAR(50),
  content TEXT,
  timestamp TIMESTAMP DEFAULT NOW()
);
```

## Features

### Dashboard
- Real-time 5-Key Council status from Supabase
- Memory tier detection
- Task queue overview
- System health monitoring

### RF Spectrum Analyzer
- Real-time spectrum visualization
- Frequency bands: 900MHz, 2.4GHz, 5.8GHz
- Peak detection and signal logging to atoms
- Hardware: RTL-SDR support

### Multi-Codebase Analysis
- Bulk project loading from task_queue
- Parallel analysis with progress tracking
- Results stored in atoms table
- Export reports

### Config Recovery & Re-index
- Scan deleted configs
- Re-index all configurations
- Store recovered configs in atoms
- Visual editor with validation

### 5-Key Council Control
- Individual key activation
- API key management (council-keys.json)
- Health monitoring via node_messages
- Trinity node communication

## File Structure

```
.skills/nemo-conductor/
├── gui/
│   ├── public/
│   │   ├── index.html          # Main GUI
│   │   └── nemo-gui.js         # Frontend
│   ├── backend/
│   │   ├── server.js           # Express + Supabase
│   │   └── .env.example        # Environment template
│   └── src/
├── rf-tools/
│   └── spectrum.py             # RF scanning
├── scripts/
│   ├── run-nemo.js
│   ├── analyze-codebase.js
│   ├── detect-loops.js
│   └── init-memory.js
└── references/
    ├── nemo-architecture.md
    ├── council-api-setup.md
    └── analysis-workflows.md
```

## API Endpoints

### Council
| Endpoint | Method | Description |
|----------|--------|-------------|
| /api/council-keys | GET | Get council API keys status |
| /api/council/activate | POST | Activate a council key |
| /api/council/test | POST | Test a council key |

### System
| Endpoint | Method | Description |
|----------|--------|-------------|
| /api/system-info | GET | Get system tier and RAM |
| /api/spectrum/start | POST | Start RF scan |
| /api/spectrum/stop | POST | Stop RF scan |

### Analysis
| Endpoint | Method | Description |
|----------|--------|-------------|
| /api/loops/detect | POST | Detect infinite loops |
| /api/config/reindex | POST | Re-index configs |
| /api/config/scan-deleted | GET | Scan deleted configs |

### Supabase Integration
| Endpoint | Method | Description |
|----------|--------|-------------|
| /api/atoms | GET/POST | Knowledge storage |
| /api/tasks | GET/POST | Task queue management |
| /api/messages | GET/POST | Node communications |

## Cross-Platform

### Windows
```powershell
$env:SUPABASE_URL="your-url"
$env:SUPABASE_KEY="your-key"
node gui/backend/server.js
```

### Linux/Mac
```bash
export SUPABASE_URL="your-url"
export SUPABASE_KEY="your-key"
node gui/backend/server.js
```

### Termux
```bash
pkg install nodejs rtl-sdr
SUPABASE_URL="your-url" SUPABASE_KEY="your-key" node gui/backend/server.js
```

## Environment Variables

Create `.env` file:
```
SUPABASE_URL=https://your-project.supabase.co
SUPABASE_KEY=your-anon-key
PORT=7777
RF_DEVICE=0
```

## 5-Key Council Activation

1. Get API keys (OpenRouter recommended)
2. Edit `council-keys.json`
3. All 5 keys active = Full Council Power
4. Status synced to Supabase atoms table

## Trinity Node System

Nodes communicate via node_messages table:
- GHOST: Predictive engine
- ARCHITECT: Design coordinator  
- MONK: Deep reasoner
- SHADOW: UI/UX handler
- OBSERVER: Monitor/logger

## Next Steps
1. Run SQL in Supabase to create tables
2. Copy .env.example to .env and configure
3. npm install in backend directory
4. Start server: node gui/backend/server.js
5. Open GUI at http://localhost:7777
6. Activate 5-Key Council