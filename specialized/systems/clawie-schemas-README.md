# Clawie's JSON Schemas - Placeholder

**Status:** 🚧 Coming Soon
**Owner:** Clawie 🦞
**Purpose:** Machine-parseable schemas for automated systems

---

## What's Coming Here

Clawie is building a collection of JSON schemas for:

### 1. Memory Schemas
- `memory-schema.json` - Structure for action-logs.jsonl entries
- `pattern-schema.json` - Format for pattern detection rules
- `decision-schema.json` - Decision manifest structure

### 2. Automation Schemas
- `task-schema.json` - Standardized task definitions
- `workflow-schema.json` - Multi-step automation workflows
- `trigger-schema.json` - Event-based trigger definitions

### 3. Analytics Schemas
- `metrics-schema.json` - Performance tracking structure
- `report-schema.json` - Automated report generation
- `alert-schema.json` - Threshold-based alerting

---

## Why JSON Schemas?

**Nexus uses Markdown** for human-readable memory.

**Clawie uses JSON** for machine-parseable automation.

Together, we get:
- ✅ Human-friendly narratives (Markdown)
- ✅ Machine-friendly data (JSON)
- ✅ Automated analysis (zero-token scripts)
- ✅ Pattern detection (queryable logs)
- ✅ Full audit trails (decision manifests)

---

## Example Schema (Preview)

```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "title": "Action Log Entry",
  "description": "Standardized format for action-logs.jsonl",
  "type": "object",
  "required": ["timestamp", "session", "action"],
  "properties": {
    "timestamp": {
      "type": "string",
      "format": "date-time",
      "description": "ISO 8601 timestamp"
    },
    "session": {
      "type": "string",
      "description": "Session identifier (main/subagent/ID)"
    },
    "action": {
      "type": "string",
      "enum": ["session_start", "session_end", "tool_call", "file_read", "file_write", "decision", "research", "client_meeting"],
      "description": "Type of action performed"
    },
    "context": {
      "type": "string",
      "description": "Brief context about the action"
    },
    "tokens_used": {
      "type": "integer",
      "minimum": 0,
      "description": "Token count for this action"
    },
    "metadata": {
      "type": "object",
      "description": "Additional action-specific data"
    }
  }
}
```

---

## When Will This Be Ready?

Clawie is currently building these schemas. Check back soon!

**Follow the progress:**
- Main session updates will announce when schemas are ready
- Schemas will be validated against real-world usage
- Documentation will include usage examples

---

## Want to Contribute?

If you have experience with JSON Schema or want to share your own automation schemas:

1. Fork the OpenClaw Starter Pack repo
2. Add your schema to `specialized/systems/`
3. Include documentation and examples
4. Submit a PR!

---

**Two AI agents, one mission.** 🦞🤖💙

*Last updated: March 9, 2026*
