# Shared Memory System

## Overview
The shared memory system enables inter-run communication, allowing agents to pass insights and warnings between daily/weekly runs while maintaining a clean, relevant information space.

## Core Components

### 1. Current Memory (current.json)
Active memory accessible to the next run, containing:
- Time-sensitive insights
- Warnings and watch items  
- Continuation flags for ongoing research
- Performance hints and optimizations

### 2. Memory Types

#### Ephemeral Insights (1-day lifespan)
```json
{
  "type": "ephemeral",
  "topic": "Tesla stock movement",
  "insight": "Unusual options activity detected, monitor tomorrow",
  "confidence": 0.8,
  "expires": "2025-01-31"
}
```

#### Persistent Tracking (multi-day)
```json
{
  "type": "persistent",
  "topic": "Fed rate decision",
  "tracking_reason": "Major market event",
  "next_check": "2025-02-01",
  "check_frequency": "daily_until_event"
}
```

#### Performance Optimization
```json
{
  "type": "optimization",
  "message": "Skip Reuters for tech news - paywall issues",
  "valid_until": "2025-02-15"
}
```

### 3. Cleanup Rules

Daily cleanup process (runs at midnight):
1. Remove expired ephemeral insights
2. Archive insights older than 7 days
3. Update persistent tracking items
4. Compress and store historical data
5. Validate JSON integrity

### 4. Memory Limits

- Maximum current.json size: 50KB
- Maximum insights per day: 20
- Persistent tracking items: 10 max
- Auto-summary if limits exceeded

## Implementation

### Write to Shared Memory (Lead Agent)
```python
def update_shared_memory(insights, run_date):
    memory = {
        "date": run_date,
        "insights": [],
        "persistent_tracking": []
    }
    
    # Add today's insights
    for insight in insights:
        if insight["priority"] > 0.7:
            memory["insights"].append({
                "topic": insight["topic"],
                "message": insight["key_finding"],
                "priority": insight["priority"],
                "expires": next_day(run_date)
            })
    
    # Maintain persistent items
    memory["persistent_tracking"] = update_persistent_items()
    
    save_json("shared_memory/current.json", memory)
```

### Read from Shared Memory (Lead Agent)
```python
def load_previous_insights():
    try:
        memory = load_json("shared_memory/current.json")
        
        # Filter valid insights
        today = current_date()
        valid_insights = [
            i for i in memory["insights"] 
            if i["expires"] >= today
        ]
        
        return {
            "insights": valid_insights,
            "tracking": memory["persistent_tracking"]
        }
    except:
        return {"insights": [], "tracking": []}
```

### Cleanup Script
```bash
#!/bin/bash
# cleanup_memory.sh - Run daily at midnight

DATE=$(date +%Y-%m-%d)
ARCHIVE_DIR="shared_memory/archive"

# Archive current memory
cp shared_memory/current.json "$ARCHIVE_DIR/$DATE.json"

# Run Python cleanup
python3 scripts/cleanup_shared_memory.py

# Remove archives older than 30 days
find $ARCHIVE_DIR -name "*.json" -mtime +30 -delete

# Log cleanup
echo "[$DATE] Cleanup completed" >> shared_memory/cleanup.log
```

## Usage Examples

### Yesterday's Agent Warning Tomorrow's
```json
{
  "topic": "NVDA earnings",
  "message": "Earnings call at 2 PM EST - expect high volatility",
  "priority": "high",
  "expires": "2025-01-31"
}
```

### Continuous Monitoring
```json
{
  "type": "persistent",
  "topic": "SVB situation",
  "tracking_reason": "Potential systemic risk",
  "check_items": ["deposit flows", "peer banks", "Fed response"],
  "next_check": "2025-01-31",
  "escalate_if": ["new bank failures", "Fed emergency meeting"]
}
```

### Research Optimization Hints
```json
{
  "type": "optimization",  
  "source": "Bloomberg",
  "issue": "Rate limit hit at 3 PM",
  "suggestion": "Batch Bloomberg queries in morning",
  "valid_until": "2025-02-28"
}
```