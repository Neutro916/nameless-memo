---
description: Conduit-UI project location and setup
limit: 20000
---

# Conduit-UI Setup

## Location
- Root: C:\Users\THANH TRAN\Downloads\Conduit-UI-main\Conduit-UI-main
- App: C:\Users\THANH TRAN\Downloads\Conduit-UI-main\Conduit-UI-main\apps\Conduit-UI
- Libraries: C:\Users\THANH TRAN\Downloads\Conduit-UI-main\Conduit-UI-main\libraries\nemo-conductor
- Desktop Shortcut: C:\Users\THANH TRAN\Desktop\Conduit-UI-Start.bat

## Start Command (Port 3000 - changed from 8080)
```
powershell -ExecutionPolicy Bypass -Command "cd 'C:\Users\THANH TRAN\Downloads\Conduit-UI-main\Conduit-UI-main\apps\Conduit-UI'; npm run dev"
```

## Activation Steps
1. Change to app directory (use single quotes for spaces)
2. Use PowerShell with ExecutionPolicy Bypass (npm scripts blocked by default)
3. Run `npm run dev` (port 3000, HTTPS optional)

## Port Changed
- Dev: 3000 (was 8080)
- Start: 3000 (was 8080)

## What's Built
- 5-Council service (GHOST, ARCHITECT, MONK, SHADOW, OBSERVER)
- File browser API (/api/file-browser/scan, /read, /execute)
- Page with 3-box UI (Chat, Thinking, Code)
- Commands: /init, /cd, /dir, /open
- HTTPS support

## API Key
- Location: C:\Users\THANH TRAN\Downloads\Conduit-UI-main\Conduit-UI-main\apps\Conduit-UI\.env.local
- Provider: OpenRouter
- Key: sk-DcGBn2Dk79EWUqEhtDU25gKnPwlAw5H3FrccWa7xOCZgvfyR

## System Notes
- AMD GPU: Check ROCm support for Ollama
- PowerShell: ExecutionPolicy blocks scripts, use cmd.exe as fallback
- Paths with spaces: Use quotes ""

## What's Missing
- /run command in page
- Run button in file browser
- Council UI buttons
