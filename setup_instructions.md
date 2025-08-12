# Financial Research Monitoring System - Setup Instructions

## Agent Setup Using Claude Code

### 1. Create Each Agent

Use the `/agents` command in Claude Code to create each specialized agent:

```bash
# Create User Requirements Agent
/agents create user_requirements "Agent for understanding and defining user research requirements"

# Create Preliminary Researcher  
/agents create prelim_researcher "Fast scout for surface-level research without context"

# Create Deep Researcher
/agents create deep_researcher "Thorough researcher building on preliminary findings"  

# Create Synthesizer
/agents create synthesizer "Formats research and fills gaps for final output"

# Create Lead Orchestrator
/agents create lead_orchestrator "Manages workflow and coordinates all other agents"
```

### 2. Configure Agent Prompts

For each agent, update their system prompts using the definitions in the `agents/` folder:

```bash
# Edit each agent to include the full prompt from the corresponding .md file
/agents edit user_requirements
/agents edit prelim_researcher  
/agents edit deep_researcher
/agents edit synthesizer
/agents edit lead_orchestrator
```

### 3. Create Directory Structure

```bash
# Create the required directories
mkdir -p runs shared_memory/archive requirements/history scripts

# Create initial empty shared memory
echo '{"date": "'$(date +%Y-%m-%d)'", "insights": [], "persistent_tracking": []}' > shared_memory/current.json
```

### 4. Set Up Automation Scripts

Create the daily run script:
```bash
#!/bin/bash
# scripts/run_daily.sh

TIMESTAMP=$(date +%Y-%m-%d_%H-%M-%S)
RUN_DIR="runs/$TIMESTAMP"
mkdir -p "$RUN_DIR"

# Invoke Lead Orchestrator with daily schedule
claude --agent lead_orchestrator "Execute daily research run for $TIMESTAMP with requirements from requirements/active.json"
```

Create the cleanup script:
```bash
#!/bin/bash  
# scripts/cleanup_memory.sh

# This should run daily at midnight via cron
python3 scripts/cleanup_shared_memory.py
```

### 5. Define Your Requirements

Create `requirements/active.json`:
```json
{
  "objectives": [
    "Monitor tech sector movements",
    "Track Federal Reserve decisions",
    "Identify emerging market risks"
  ],
  "topics": [
    {"name": "FAANG stocks", "priority": "high"},
    {"name": "Fed policy", "priority": "high"},
    {"name": "Crypto regulation", "priority": "medium"}
  ],
  "schedule": {
    "daily": "14:30",
    "weekly": "Monday 09:00"
  },
  "output_preferences": {
    "format": "executive_summary",
    "length": "2-3 pages",
    "include_metrics": true
  }
}
```

### 6. Test the System

Run a test to ensure everything works:
```bash
# First, get user requirements
claude --agent user_requirements "Define monitoring for tech stocks and Fed policy"

# Run a manual test of the full workflow
claude --agent lead_orchestrator "Execute test run with current requirements"
```

### 7. Schedule Automation

Add to crontab for daily runs:
```bash
# Daily run at 2:30 PM
30 14 * * * /path/to/fin_agents/scripts/run_daily.sh

# Daily cleanup at midnight  
0 0 * * * /path/to/fin_agents/scripts/cleanup_memory.sh
```

## Usage Workflow

1. **Initial Setup**: Use User Requirements Agent to define what you want to monitor
2. **Daily Runs**: Lead Orchestrator automatically executes based on schedule
3. **Review Outputs**: Check `runs/[timestamp]/synthesis/` for your reports
4. **Shared Insights**: System automatically maintains memory between runs
5. **On-Demand**: Run manually anytime with specific topics

## Monitoring

Check system health:
- Review `runs/*/metadata.json` for performance metrics
- Check `shared_memory/cleanup.log` for cleanup status
- Monitor `runs/*/orchestration.log` for workflow decisions