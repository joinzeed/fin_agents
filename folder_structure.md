# Research Run Folder Structure

## Directory Organization

```
fin_agents/
├── agents/                      # Agent definitions
│   ├── user_requirements_agent.md
│   ├── preliminary_researcher_agent.md
│   ├── deep_researcher_agent.md
│   ├── synthesizer_agent.md
│   └── lead_orchestrator_agent.md
│
├── runs/                        # All research runs
│   ├── 2025-01-30_14-30-00/   # Individual run (YYYY-MM-DD_HH-MM-SS)
│   │   ├── config.json         # Run configuration and requirements
│   │   ├── orchestration.log   # Lead agent's decisions and flow
│   │   ├── preliminary/        # Preliminary research outputs
│   │   │   ├── topic_1.json
│   │   │   ├── topic_2.json
│   │   │   └── ...
│   │   ├── deep/              # Deep research outputs
│   │   │   ├── topic_1_deep.json
│   │   │   ├── topic_3_deep.json
│   │   │   └── ...
│   │   ├── synthesis/         # Final synthesized outputs
│   │   │   ├── executive_summary.md
│   │   │   ├── detailed_report.md
│   │   │   ├── email_brief.html
│   │   │   └── metrics.json
│   │   └── metadata.json      # Run statistics and performance
│   │
│   └── 2025-01-31_14-30-00/  # Next day's run
│       └── ...
│
├── shared_memory/             # Inter-run communication
│   ├── current.json          # Today's insights for tomorrow
│   ├── archive/              # Previous days (auto-cleaned)
│   │   ├── 2025-01-29.json
│   │   └── ...
│   └── cleanup.log           # Cleanup activity log
│
├── requirements/              # User-defined requirements
│   ├── active.json           # Current active requirements
│   └── history/              # Previous requirement versions
│
└── scripts/                   # Automation scripts
    ├── run_daily.sh          # Daily run trigger
    ├── run_weekly.sh         # Weekly run trigger
    └── cleanup_memory.sh     # Shared memory cleanup
```

## File Formats

### config.json (per run)
```json
{
  "run_id": "2025-01-30_14-30-00",
  "trigger": "daily|weekly|on_demand",
  "requirements": {...},
  "topics": [...],
  "time_budget": {
    "total_minutes": 120,
    "preliminary": 48,
    "deep": 48,
    "synthesis": 24
  }
}
```

### shared_memory/current.json
```json
{
  "date": "2025-01-30",
  "insights": [
    {
      "topic": "Market volatility",
      "priority": "high",
      "message": "Watch for Fed announcement impact",
      "expires": "2025-01-31"
    }
  ],
  "persistent_tracking": [
    {
      "item": "NVDA earnings",
      "next_check": "2025-02-15"
    }
  ]
}
```

### metadata.json (per run)
```json
{
  "performance": {
    "total_duration": "118 minutes",
    "topics_researched": 8,
    "deep_dives": 3,
    "errors": 0
  },
  "quality_metrics": {
    "sources_used": 47,
    "confidence_average": 0.85,
    "gaps_filled": 12
  }
}
```