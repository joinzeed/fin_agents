# Multi-Scout Architecture

## Overview
Each scout is an independent monitoring project with its own:
- Research topics and requirements
- Shared memory (isolated)
- Run history
- Schedule and configuration

## Updated Folder Structure

```
fin_agents/
├── agents/                          # Agent definitions (shared by all scouts)
│   └── [agent definitions...]
│
├── scouts/                          # All scout projects
│   ├── tech_monitor/               # Example scout project
│   │   ├── config.json            # Scout-specific configuration
│   │   ├── requirements.json      # What this scout monitors
│   │   ├── shared_memory/         # Scout's isolated memory
│   │   │   ├── current.json
│   │   │   └── archive/
│   │   └── runs/                  # This scout's run history
│   │       ├── 2025-01-30_14-30/
│   │       └── 2025-01-31_14-30/
│   │
│   ├── crypto_tracker/            # Another scout project
│   │   ├── config.json
│   │   ├── requirements.json
│   │   ├── shared_memory/
│   │   └── runs/
│   │
│   └── market_scanner/            # Yet another scout
│       └── [same structure...]
│
└── scripts/                       # Global automation scripts
    └── run_all_scouts.sh         # Master scheduler
```

## Scout Configuration (config.json)

```json
{
  "scout_name": "tech_monitor",
  "created": "2025-01-30",
  "description": "Monitors tech sector developments and earnings",
  "schedule": {
    "daily": "14:30",
    "weekly": null,
    "on_demand": true
  },
  "time_budget": {
    "total_minutes": 90,
    "max_preliminary_topics": 10,
    "max_deep_topics": 3
  },
  "active": true
}
```

## Workflow Changes

### 1. Scout Initialization (User Requirements Agent)
When creating a new scout:
- Create scout directory structure
- Initialize config.json
- Set up empty shared memory
- Define initial requirements

### 2. Daily Runs (Lead Orchestrator)
For each active scout:
- Navigate to scout directory
- Load scout-specific requirements
- Check scout's shared memory (not other scouts')
- Create timestamped run folder
- Execute research workflow
- Update scout's shared memory

### 3. Scout Isolation
- Each preliminary researcher only sees topics from their scout
- Shared memory is completely isolated per scout
- No cross-contamination between scout projects

## Implementation Updates

### User Requirements Agent Enhancement
```
When user says "Create new scout for crypto monitoring":
1. Prompt for scout name
2. Create directory: scouts/[scout_name]/
3. Initialize folder structure
4. Gather requirements specific to this scout
5. Save to scouts/[scout_name]/requirements.json
6. Set schedule in scouts/[scout_name]/config.json
```

### Lead Orchestrator Enhancement
```
When executing scheduled run:
1. Identify which scout triggered the run
2. Change context to scouts/[scout_name]/
3. Load only that scout's:
   - requirements.json
   - shared_memory/current.json
   - Previous runs history
4. Create new run folder under scouts/[scout_name]/runs/
5. Execute workflow with scout-specific context
6. Update only that scout's shared memory
```

## Example Commands

### Create New Scout
```
claude --agent research-requirements-analyst "Create new scout called 'tech_monitor' for tracking FAANG stocks and AI companies"
```

### Run Specific Scout
```
claude --agent research-orchestrator "Execute daily run for scout 'tech_monitor'"
```

### Run All Scouts
```bash
#!/bin/bash
# scripts/run_all_scouts.sh
for scout_dir in scouts/*/; do
    scout_name=$(basename "$scout_dir")
    if [ -f "$scout_dir/config.json" ]; then
        # Check if scout is active and scheduled for now
        claude --agent research-orchestrator "Execute scheduled run for scout '$scout_name'"
    fi
done
```