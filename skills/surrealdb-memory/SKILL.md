---
name: surrealdb-memory
description: Graph-based knowledge memory using SurrealDB with confidence scoring, contradiction detection, and automatic pruning. Use for long-term memory management, fact storage with relationships, "remember this", "what do you know about X", memory maintenance, knowledge graph queries, or when facts need confidence tracking and conflict resolution.
---

# SurrealDB Knowledge Graph Memory

A graph-based memory system that stores facts as interconnected nodes with confidence scoring, automatic contradiction detection, and temporal decay.

## Quick Start

### Option A: Web UI (Recommended)

```bash
# Launch the management UI
python3 scripts/web-ui.py

# Open http://localhost:8765
# Click "Auto-Repair" for one-click setup
```

### Option B: Manual CLI

```bash
# 1. Install SurrealDB
./scripts/install.sh

# 2. Start the database
surreal start --user root --pass root file:~/.clawdbot/memory/knowledge.db &

# 3. Initialize schema
./scripts/init-db.sh

# 4. (Optional) Migrate existing memory
python3 scripts/migrate-sqlite.py
```

## Web Management UI

The skill includes a standalone web UI for easy management:

```bash
python3 scripts/web-ui.py [--port 8765]
```

**Features:**
- 📊 **Statistics Dashboard** - Facts, entities, relationships, avg confidence
- 🏥 **Health Monitoring** - Binary, server, schema, Python deps status
- 🔧 **One-Click Install** - Auto-repair installs and configures everything
- 🔄 **Maintenance** - Decay, prune, full maintenance from UI
- 📈 **Real-time Updates** - Refresh stats after operations

## Architecture

Facts are nodes in a graph with edges representing relationships:

```
[Fact A] ──supports──▶ [Fact B] ◀──contradicts── [Fact C]
    │                      │
    └──mentions──▶ [Entity: Charles]
```

### Confidence Formula

```
effective_confidence = base + inherited_boost + entity_boost - contradiction_drain - time_decay
```

| Factor | Effect |
|--------|--------|
| Supported by fact >0.7 | +15% of supporter conf (max +0.2) |
| Mentions entity >0.8 | +2% per entity |
| Contradicted by fact >0.7 | -20% of contradictor conf |
| Time decay | -5% per month stale |

## Core Operations

### Store a Fact

```bash
python3 scripts/memory-cli.py store "Charles prefers direct communication" \
  --source "explicit" \
  --confidence 0.9 \
  --tags "preference,communication"
```

### Query Facts

```bash
# Semantic search
python3 scripts/memory-cli.py search "What does Charles like?"

# Get fact with context (related facts)
python3 scripts/memory-cli.py get fact:abc123 --with-context
```

### Maintenance

```bash
# Apply time decay to all facts
python3 scripts/memory-cli.py decay

# Prune low-confidence stale facts
python3 scripts/memory-cli.py prune

# Consolidate near-duplicate facts
python3 scripts/memory-cli.py consolidate

# Full maintenance run
python3 scripts/memory-cli.py maintain
```

## Conflict Resolution

When storing a new fact:
1. Embed and search for similar facts (cosine > 0.85)
2. Detect contradictions via negation patterns
3. Create `contradicts` edge if found
4. Drain confidence from contradicted fact

See [references/conflict-patterns.md](references/conflict-patterns.md) for detection rules.

## Configuration

Create `~/.clawdbot/surrealdb-memory.yaml`:

```yaml
connection: "file:~/.clawdbot/memory/knowledge.db"
# Or remote: "ws://localhost:8000/rpc"

embedding:
  provider: openai
  model: text-embedding-3-small

confidence:
  initial_explicit: 0.9
  initial_inferred: 0.6
  support_threshold: 0.7
  support_transfer: 0.15
  contradict_drain: 0.20
  decay_rate: 0.05

maintenance:
  prune_after_days: 30
  min_confidence: 0.2
```

## Database Schema

See [scripts/schema.surql](scripts/schema.surql) for full schema. Key tables:

- `fact` - Individual knowledge items with embeddings
- `entity` - People, projects, concepts
- `relates_to` - Edges: supports, contradicts, updates
- `mentions` - Fact-to-entity connections

## Integration with Clawdbot

The skill provides a replacement for `memory_search`:

```python
# In agent tool, replace sqlite search with:
from surrealdb_memory import search_facts

results = search_facts(query, max_results=10)
# Returns facts + related context + effective confidence
```

## References

- [surql-examples.md](references/surql-examples.md) - Query patterns
- [conflict-patterns.md](references/conflict-patterns.md) - Contradiction detection
