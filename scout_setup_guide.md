# Scout Setup Guide

## Creating a New Scout

### Step 1: Initialize Scout Project
```bash
# Tell the requirements agent to create a new scout
claude --agent research-requirements-analyst "Create a new scout called 'tech_monitor' to track FAANG stocks, AI developments, and semiconductor industry"
```

The agent will:
- Create `scouts/tech_monitor/` directory structure
- Initialize configuration files
- Set up isolated shared memory
- Define monitoring requirements

### Step 2: Scout Directory Structure
Each scout gets:
```
scouts/tech_monitor/
├── config.json           # Scout metadata and schedule
├── requirements.json     # What to monitor
├── shared_memory/        # Isolated memory for this scout
│   ├── current.json     # Today's insights
│   └── archive/         # Historical insights
└── runs/                # All research runs
    └── [timestamped folders]
```

### Step 3: Configure Scout Schedule
The config.json will contain:
```json
{
  "scout_name": "tech_monitor",
  "description": "Monitors tech sector developments",
  "schedule": {
    "daily": "14:30",    // 2:30 PM daily
    "weekly": null,      // Not weekly
    "on_demand": true    // Can be triggered manually
  },
  "active": true,
  "time_budget": {
    "total_minutes": 90,
    "max_preliminary_topics": 10,
    "max_deep_topics": 3
  }
}
```

## Running Scouts

### Manual Run for Specific Scout
```bash
claude --agent research-orchestrator "Execute research run for scout 'tech_monitor'"
```

### Automated Daily Runs
Create a cron job that runs each scout:
```bash
# In crontab
30 14 * * * claude --agent research-orchestrator "Execute daily run for scout 'tech_monitor'"
30 15 * * * claude --agent research-orchestrator "Execute daily run for scout 'crypto_tracker'"
```

### Run All Active Scouts
```bash
#!/bin/bash
# scripts/run_active_scouts.sh
for scout_dir in scouts/*/; do
    scout_name=$(basename "$scout_dir")
    if [ -f "$scout_dir/config.json" ] && grep -q '"active": true' "$scout_dir/config.json"; then
        echo "Running scout: $scout_name"
        claude --agent research-orchestrator "Execute scheduled run for scout '$scout_name'"
    fi
done
```

## Scout Isolation

Each scout:
- Has completely separate shared memory
- Cannot see other scouts' research topics
- Maintains independent run history
- Has own requirements and schedule

## Managing Multiple Scouts

### List All Scouts
```bash
ls -la scouts/
```

### Deactivate a Scout
Edit `scouts/[scout_name]/config.json`:
```json
{
  "active": false
}
```

### View Scout's Latest Run
```bash
ls -la scouts/tech_monitor/runs/ | tail -1
```

### Check Scout's Shared Memory
```bash
cat scouts/tech_monitor/shared_memory/current.json
```

## Example: Setting Up Three Scouts

### 1. Tech Monitor Scout
```bash
claude --agent research-requirements-analyst "Create scout 'tech_monitor' for FAANG, AI companies, semiconductors. Daily at 2:30 PM."
```

### 2. Crypto Tracker Scout  
```bash
claude --agent research-requirements-analyst "Create scout 'crypto_tracker' for Bitcoin, Ethereum, DeFi protocols, regulatory news. Daily at 3:30 PM."
```

### 3. Market Scanner Scout
```bash
claude --agent research-requirements-analyst "Create scout 'market_scanner' for S&P 500 movements, VIX, bond yields, Fed policy. Weekly on Mondays at 9 AM."
```

Each scout operates independently with its own:
- Research topics
- Schedule
- Shared memory
- Run history
- Output preferences