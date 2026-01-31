# SurrealDB Knowledge Graph Memory Skill - Research & Plan

**Date:** 2025-01-31
**Status:** Research Complete, Ready for Implementation

---

## Executive Summary

Build a Clawdbot skill that replaces/augments the current SQLite+OpenAI embeddings memory system with a **SurrealDB vectorized knowledge graph**. This provides:
- **Graph relationships** between facts (not just flat chunks)
- **Confidence scoring** for each fact
- **Temporal decay** and pruning of stale information
- **Conflict resolution** when facts contradict

---

## Current Memory System (Baseline)

| Component | Current Implementation |
|-----------|----------------------|
| Storage | SQLite (`~/.clawdbot/memory/{agentId}.sqlite`) |
| Embeddings | OpenAI `text-embedding-3-small` (1536 dims) |
| Chunks | ~500-1500 chars, line-bounded from markdown files |
| Search | Vector similarity (sqlite-vec) + FTS fallback |
| Sources | `MEMORY.md` + `memory/*.md` files |

**Limitations:**
- Flat chunks, no relationships between facts
- No confidence/certainty tracking
- No automatic conflict detection
- No temporal decay (old facts same weight as new)
- Manual curation required (human edits files)

---

## SurrealDB Advantages

1. **Multi-model in one DB**: Document + Graph + Vector natively
2. **Graph traversal**: `->relates_to->` syntax for connected facts
3. **Vector search**: Built-in HNSW indexing, cosine/euclidean distance
4. **Record-level permissions**: Security for multi-agent setups
5. **Single binary**: Easy deployment, no external dependencies
6. **Real-time subscriptions**: Could enable live memory updates

---

## Proposed Architecture

### Data Model

```surql
-- Facts: Individual pieces of knowledge
DEFINE TABLE fact SCHEMAFULL;
DEFINE FIELD content ON fact TYPE string;
DEFINE FIELD embedding ON fact TYPE array<float>;
DEFINE FIELD source ON fact TYPE string;           -- file path or "inferred"
DEFINE FIELD confidence ON fact TYPE float DEFAULT 1.0;  -- 0.0-1.0
DEFINE FIELD created_at ON fact TYPE datetime DEFAULT time::now();
DEFINE FIELD last_confirmed ON fact TYPE datetime DEFAULT time::now();
DEFINE FIELD access_count ON fact TYPE int DEFAULT 0;
DEFINE FIELD tags ON fact TYPE array<string> DEFAULT [];

-- Vector index for semantic search
DEFINE INDEX fact_embedding ON fact FIELDS embedding MTREE DIMENSION 1536 DIST COSINE;

-- Entities: People, projects, concepts mentioned in facts
DEFINE TABLE entity SCHEMAFULL;
DEFINE FIELD name ON entity TYPE string;
DEFINE FIELD type ON entity TYPE string;  -- person, project, concept, place, etc.
DEFINE FIELD aliases ON entity TYPE array<string> DEFAULT [];
DEFINE FIELD embedding ON entity TYPE array<float>;

-- Relationships between facts
DEFINE TABLE relates_to SCHEMAFULL;
DEFINE FIELD relationship ON relates_to TYPE string;  -- supports, contradicts, updates, etc.
DEFINE FIELD strength ON relates_to TYPE float DEFAULT 0.5;

-- Facts mention entities
DEFINE TABLE mentions SCHEMAFULL;
DEFINE FIELD role ON mentions TYPE string;  -- subject, object, context
```

### Graph Structure

```
[Fact: "Charles prefers direct communication"]
    |
    |--mentions--> [Entity: Charles (person)]
    |--relates_to(supports)--> [Fact: "Charles named me Koda"]
    |--relates_to(contradicts)--> [Fact: "Charles likes verbose explanations"]
```

### Confidence Flow Diagram

```
                    BOOST (+)                         DRAIN (-)
                       │                                  │
                       ▼                                  ▼
┌─────────────────────────────────────────────────────────────────────┐
│                                                                     │
│  [High-Conf Fact A]  ──supports──▶  [Fact B]  ◀──contradicts── [High-Conf Fact C]
│     conf: 0.85                      base: 0.50                    conf: 0.90
│                                     +0.13 (inherited)                        
│                                     -0.18 (drain)                            
│                                     ─────────                                
│                                     eff: 0.45                                
│                                                                     │
│  [Entity: Charles]  ◀──mentions──  [Fact B]                        │
│     conf: 0.95                      +0.02 (entity boost)           │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘

Effective Confidence = base + inherited_boost + entity_boost - contradiction_drain - time_decay
                     = 0.50 + 0.13 + 0.02 - 0.18 - 0.00
                     = 0.47
```

---

## Core Features

### 1. Confidence Scoring

Each fact has a `confidence` score (0.0-1.0) with **graph-aware propagation**:

| Event | Confidence Change |
|-------|------------------|
| Explicitly stated by user | +0.3 (max 1.0) |
| Inferred from context | Set to 0.5-0.7 |
| Confirmed by repetition | +0.1 per confirmation |
| **Supported by high-conf fact (>0.7)** | **+0.15 × supporter_conf × edge_strength (max +0.2)** |
| **Contradicted by high-conf fact (>0.7)** | **-0.20 × contradictor_conf × edge_strength** |
| Contradicted by new info | -0.2 |
| Time decay (>30 days unused) | -0.05/month |
| Accessed in successful query | +0.02 |
| **Mentions high-conf entity (>0.8)** | **+0.02 per entity** |

#### Effective Confidence Formula

```
effective_confidence = min(1.0, max(0.0,
    base_confidence 
    + inherited_boost        # from high-conf supporters
    + entity_boost           # from established entities
    - contradiction_drain    # from high-conf contradictors
    - time_decay            # from staleness
))
```

#### Graph-Aware Confidence Functions

```surql
-- Inherited boost from supporting high-confidence facts
DEFINE FUNCTION fn::inherited_boost($fact_id: record) {
  LET $threshold = 0.7;
  LET $transfer_rate = 0.15;
  LET $max_boost = 0.2;
  
  LET $supporters = (
    SELECT in.confidence AS conf, strength 
    FROM relates_to 
    WHERE out = $fact_id 
      AND relationship = "supports"
      AND in.confidence >= $threshold
  );
  
  RETURN math::min($max_boost, 
    math::sum($supporters.map(|$s| $s.conf * $s.strength * $transfer_rate))
  );
};

-- Confidence drain from contradicting high-confidence facts
DEFINE FUNCTION fn::contradiction_drain($fact_id: record) {
  LET $threshold = 0.7;
  LET $drain_rate = 0.20;
  
  LET $contradictors = (
    SELECT in.confidence AS conf, strength 
    FROM relates_to 
    WHERE out = $fact_id 
      AND relationship = "contradicts"
      AND in.confidence >= $threshold
  );
  
  RETURN math::sum($contradictors.map(|$c| $c.conf * $c.strength * $drain_rate));
};

-- Entity-based boost (mentions well-established entities)
DEFINE FUNCTION fn::entity_boost($fact_id: record) {
  LET $boost_per_entity = 0.02;
  LET $entity_threshold = 0.8;
  
  LET $strong_entities = (
    SELECT count() FROM mentions 
    WHERE in = $fact_id AND out.confidence > $entity_threshold
  );
  
  RETURN $strong_entities * $boost_per_entity;
};

-- Final effective confidence
DEFINE FUNCTION fn::effective_confidence($fact_id: record) {
  LET $fact = (SELECT confidence FROM $fact_id);
  LET $months_stale = duration::months(time::now() - $fact.last_confirmed);
  LET $time_decay = $months_stale * 0.05;
  
  RETURN math::min(1.0, math::max(0.0,
    $fact.confidence 
    + fn::inherited_boost($fact_id)
    + fn::entity_boost($fact_id)
    - fn::contradiction_drain($fact_id)
    - $time_decay
  ));
};
```

#### Query with Effective Confidence

```surql
SELECT *, 
  vector::similarity::cosine(embedding, $query_vec) * fn::effective_confidence(id) AS weighted_score
FROM fact
WHERE weighted_score > 0.5
ORDER BY weighted_score DESC
LIMIT 10;
```

### 2. Periodic Updating (Heartbeat Integration)

Add to `HEARTBEAT.md` or cron job:

```markdown
## Memory Maintenance (weekly)
- Run `surrealdb-memory prune` to remove low-confidence facts
- Run `surrealdb-memory decay` to apply temporal decay
- Run `surrealdb-memory consolidate` to merge duplicate facts
```

**Decay formula:**
```
new_confidence = confidence * (0.95 ^ months_since_last_access)
```

### 3. Pruning Strategy

```surql
-- Delete facts with effective confidence < 0.2 that haven't been accessed in 30 days
DELETE FROM fact WHERE 
  fn::effective_confidence(id) < 0.2 AND 
  last_confirmed < time::now() - 30d;

-- Archive (not delete) heavily contradicted facts for audit trail
UPDATE fact SET archived = true WHERE
  fn::effective_confidence(id) < 0.3 AND
  fn::contradiction_drain(id) > 0.3;

-- Cascade cleanup: remove orphaned edges and entities
DELETE FROM relates_to WHERE in.archived = true OR out.archived = true;
DELETE FROM mentions WHERE in.archived = true;
DELETE FROM entity WHERE count(<-mentions) = 0 AND created_at < time::now() - 30d;
```

**Pruning triggers:**
- Effective confidence < 0.2 + 30 days stale → **hard delete**
- Heavy contradiction drain (>0.3) + low confidence → **archive** (recoverable)
- Orphaned entities with no mentions after 30 days → **cleanup**

### 4. Conflict Resolution

When inserting a new fact:

1. **Embed the new fact** using OpenAI/local model
2. **Search for similar facts** (cosine > 0.85)
3. **Detect contradictions** via:
   - Negation patterns ("X is Y" vs "X is not Y")
   - LLM-based contradiction check (expensive, use sparingly)
   - Entity overlap + opposing sentiment
4. **Resolution strategies:**

| Scenario | Action |
|----------|--------|
| New fact has higher confidence source | Create `contradicts` edge, lower old fact confidence |
| Old fact is well-established | Ask user to confirm before updating |
| Facts are time-dependent | Both valid, add temporal context |
| Genuine ambiguity | Keep both, flag for human review |

```surql
-- Link contradicting facts
RELATE $new_fact->relates_to->$old_fact SET 
  relationship = "contradicts",
  detected_at = time::now();

-- Lower confidence of contradicted fact
UPDATE $old_fact SET confidence = confidence * 0.7;
```

---

## Skill Structure

```
surrealdb-memory/
├── SKILL.md                    # Main instructions
├── scripts/
│   ├── install.sh              # Download and setup SurrealDB
│   ├── init-schema.surql       # Database schema
│   ├── migrate-sqlite.py       # Import existing memory
│   ├── memory-cli.py           # CLI for maintenance tasks
│   └── embed.py                # Embedding generation
├── references/
│   ├── surql-examples.md       # Query patterns
│   ├── conflict-patterns.md   # Contradiction detection rules
│   └── maintenance.md          # Pruning/decay procedures
└── assets/
    └── config-template.yaml    # Default configuration
```

### SKILL.md Outline

```markdown
---
name: surrealdb-memory
description: Knowledge graph memory with SurrealDB. Use for memory management, 
  fact storage, confidence-scored recall, and long-term knowledge maintenance.
  Triggers: "remember", "update memory", "what do you know about", "memory maintenance"
---

# SurrealDB Memory

## Quick Start
1. Install: `./scripts/install.sh`
2. Initialize: `surreal start --user root --pass root file:~/.clawdbot/memory/knowledge.db`
3. Load schema: `surreal import --conn http://localhost:8000 scripts/init-schema.surql`

## Operations
- **Store fact**: Extract entities, embed, check conflicts, insert
- **Query**: Vector search + graph traversal for context
- **Maintain**: Weekly prune, decay, consolidate

## Conflict Resolution
[See references/conflict-patterns.md]
```

---

## Implementation Phases

### Phase 1: Foundation (2-3 hours)
- [ ] Create skill skeleton with `init_skill.py`
- [ ] Write `install.sh` for SurrealDB installation
- [ ] Define schema in `init-schema.surql`
- [ ] Basic CRUD operations in `memory-cli.py`

### Phase 2: Migration (2-3 hours)
- [ ] `migrate-sqlite.py` to import existing chunks
- [ ] Entity extraction (simple regex + NER)
- [ ] Initial confidence assignment

### Phase 3: Search Integration (3-4 hours)
- [ ] Replace/augment `memory_search` tool
- [ ] Graph-enhanced retrieval (fact + related facts)
- [ ] Confidence-weighted ranking

### Phase 4: Maintenance (2-3 hours)
- [ ] Temporal decay function
- [ ] Pruning logic
- [ ] Conflict detection (pattern-based)
- [ ] Heartbeat integration

### Phase 5: Advanced (optional, 4+ hours)
- [ ] LLM-based conflict resolution
- [ ] Automatic entity linking
- [ ] Real-time subscriptions for multi-agent sync
- [ ] Web UI for knowledge graph visualization

---

## Configuration

```yaml
# In clawdbot config or skill config
surrealdb_memory:
  enabled: true
  connection: "file:~/.clawdbot/memory/knowledge.db"
  # Or remote: "ws://localhost:8000/rpc"
  
  embedding:
    provider: openai  # or local/ollama
    model: text-embedding-3-small
    dimensions: 1536
  
  confidence:
    initial_explicit: 0.9
    initial_inferred: 0.6
    decay_rate: 0.05           # per month of staleness
    min_threshold: 0.2         # below this = pruning candidate
    
    # Graph propagation settings
    propagation:
      support_threshold: 0.7   # min confidence to propagate support
      support_transfer: 0.15   # how much confidence transfers
      support_max_boost: 0.2   # cap on inherited confidence
      contradict_threshold: 0.7
      contradict_drain: 0.20   # how much contradiction costs
      entity_boost: 0.02       # per high-conf entity mentioned
      entity_threshold: 0.8
  
  maintenance:
    prune_after_days: 30       # aggressive cleanup
    archive_contradiction_drain: 0.3  # archive if heavily contradicted
    consolidate_similarity: 0.95
```

---

## Comparison: Current vs Proposed

| Feature | Current (SQLite) | Proposed (SurrealDB) |
|---------|-----------------|---------------------|
| Storage | Flat chunks | Graph of facts + entities |
| Relationships | None | First-class edges (supports/contradicts/mentions) |
| Confidence | None | **Graph-aware**: base + inherited - drain - decay |
| Confidence propagation | N/A | High-conf facts boost connected facts |
| Contradiction handling | Manual | **Auto-drain**: high-conf contradictions reduce confidence |
| Conflicts | Manual | Auto-detected + confidence adjustment |
| Pruning | Manual | **Aggressive**: 30 days + low effective confidence |
| Query | Vector only | Vector + graph traversal + confidence weighting |
| Multi-agent | Separate DBs | Shared with permissions |

---

## Risk Assessment

| Risk | Mitigation |
|------|-----------|
| SurrealDB learning curve | Comprehensive surql-examples.md |
| Migration data loss | Keep SQLite as backup, reversible |
| Performance regression | Benchmark before full switch |
| Embedding cost increase | Local model fallback (fastembed) |
| Over-engineering | Start with Phase 1-2, validate before advancing |

---

## Next Steps

1. **Approve this plan** or request modifications
2. **Create the skill** using skill-creator workflow
3. **Test on secondary agent** before main deployment
4. **Iterate** based on real usage

---

*Research completed 2025-01-31. Ready for implementation on approval.*
