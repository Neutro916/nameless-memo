---
description: Windows Manufacturing Config System with Re-indexing
limit: 20000
---

# NEMO Manufacturing Config System v3.1 (Windows)

## Overview
Windows-optimized manufacturing configuration management with re-indexing, recovery, and validation.

## File Structure
```
.skills/nemo-conductor/manufacturing/
├── config/
│   ├── reindex-manufacturing.ps1    # Main re-indexer
│   └── recover-deleted.ps1          # Deleted config recovery
├── templates/
│   └── windows-production.json      # Windows manufacturing template
└── manufacturing-cli.js             # CLI entry point
```

## Quick Start

### 1. Re-index Manufacturing Configs
```powershell
# Using PowerShell directly
.\config\reindex-manufacturing.ps1 -ConfigPath ".\templates" -CreateBackup

# Using CLI
node manufacturing-cli.js reindex --config-path .\templates --create-backup
```

### 2. Recover Deleted Configs
```powershell
# Scan and recover
.\config\recover-deleted.ps1 -ScanPath "." -DeepScan -AutoRecover

# Using CLI
node manufacturing-cli.js recover --deep-scan --auto-recover
```

### 3. Validate Configs
```powershell
# Validate only
.\config\reindex-manufacturing.ps1 -ConfigPath ".\templates" -ValidateOnly

# Using CLI
node manufacturing-cli.js validate --config-path .\templates
```

## Windows Production Template

### Schema: `windows-production.json`

```json
{
  "_schema": "nemo-manufacturing-config-v3.1",
  "_platform": "windows",
  "_converted_from": "macos",
  "manufacturing": {
    "facility": {
      "id": "FAC-001",
      "name": "Production Line Alpha",
      "location": "Main Campus",
      "timezone": "America/Chicago",
      "shifts": [
        {
          "id": "SHIFT-1",
          "name": "Day Shift",
          "start": "06:00",
          "end": "14:00",
          "days": ["Monday", "Tuesday", "Wednesday", "Thursday", "Friday"]
        }
      ]
    },
    "production_lines": [
      {
        "id": "LINE-001",
        "name": "Assembly Line A",
        "type": "automated",
        "status": "active",
        "capacity": {
          "units_per_hour": 120,
          "max_workers": 8,
          "current_workers": 6
        },
        "equipment": [
          {
            "id": "ROBOT-001",
            "type": "industrial_robot",
            "model": "IRB-2600",
            "ip_address": "192.168.1.101",
            "status": "operational"
          }
        ]
      }
    ],
    "inventory": {
      "warehouses": [
        {
          "id": "WH-001",
          "name": "Raw Materials Warehouse",
          "capacity": 10000,
          "current_utilization": 0.75
        }
      ]
    },
    "workforce": {
      "total_employees": 145,
      "certifications_required": ["OSHA-10", "Forklift Operator"]
    },
    "kpis": {
      "oee": { "target": 0.85, "current": 0.82 }
    },
    "windows_integration": {
      "domain": "MANUFACTURING.CORP",
      "active_directory_enabled": true,
      "sccm_deployed": true,
      "wsus_configured": true,
      "iot_core_devices": [],
      "power_shell_scripts": [
        "config/restart-services.ps1",
        "config/backup-configs.ps1",
        "config/health-check.ps1"
      ]
    }
  },
  "reindex_metadata": {
    "last_reindex": null,
    "reindex_count": 0,
    "version_history": []
  }
}
```

## Re-index Features

### Validation Checks:
1. **Schema Validation** - Ensures `_schema` field exists
2. **Platform Check** - Verifies Windows-specific fields
3. **Facility ID** - Unique identifier validation
4. **Production Lines** - Equipment and capacity checks
5. **Windows Integration** - AD, SCCM, WSUS configuration

### Repair Operations:
1. **Add Missing Sections** - Windows integration, metadata
2. **Fix Corruption** - Remove null bytes, fix JSON syntax
3. **Update Metadata** - Reindex count, version history
4. **Backup Creation** - Timestamped backups before changes

## Recovery Features

### Scan Locations:
1. **Pattern Matching** - `*.deleted`, `*.bak`, `*.backup`
2. **Deep Scan** - All JSON files with manufacturing content
3. **Recycle Bin** - Windows `$Recycle.Bin` scanning
4. **Shadow Copies** - Previous versions (if available)

### Recovery Process:
1. **Integrity Check** - Validate before recovery
2. **Auto-Repair** - Fix corruption during recovery
3. **Metadata Update** - Track recovery in version history
4. **Supabase Sync** - Log recovery to atoms table

## CLI Commands

```bash
# Re-index with backup
node manufacturing-cli.js reindex --config-path .\templates --create-backup

# Recover deleted configs
node manufacturing-cli.js recover --deep-scan --auto-recover

# Validate only
node manufacturing-cli.js validate --config-path .\templates

# Create new template
node manufacturing-cli.js template new-facility

# Launch GUI panel
node manufacturing-cli.js gui
```

## PowerShell Direct Usage

```powershell
# Re-index
.\config\reindex-manufacturing.ps1 -ConfigPath ".\templates" -CreateBackup

# Recover
.\config\recover-deleted.ps1 -ScanPath "." -DeepScan -AutoRecover

# Validate only
.\config\reindex-manufacturing.ps1 -ConfigPath ".\templates" -ValidateOnly
```

## Integration with NEMO GUI

The manufacturing panel integrates with the main NEMO GUI:
- Dashboard shows facility status
- Real-time production line monitoring
- Config editor with validation
- Recovery tools accessible from GUI
- Reports export to Supabase

## Next Steps

1. Run SQL in Supabase to create manufacturing tables
2. Configure environment variables
3. Test re-indexer: `node manufacturing-cli.js reindex`
4. Launch GUI: `node manufacturing-cli.js gui`
5. Activate 5-Key Council for full functionality