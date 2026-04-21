# Knowledge Operations Skill

**Master multi-layered knowledge systems: ingestion, organization, syncing, and retrieval across local files, MCP memory, vector stores, Git repos, and external databases.**

---

## Why This Matters

Knowledge is power. But scattered knowledge is chaos.

You've got information everywhere:
- GitHub issues and discussions
- Linear tasks and docs
- Local notes and memories
- Slack decision threads
- External documentation
- Your brain (unreliable)

When you need something, where do you look? How do you know what you already know?

**Knowledge Operations solves this.** It's the system for capturing, organizing, finding, and leveraging everything you learn.

---

## What You Get

**862 lines of professional guidance** covering:

### 🏗️ 6-Layer Architecture
- **Layer 1:** Active Execution (GitHub, Linear)
- **Layer 2:** Quick Access (Claude Memory)
- **Layer 3:** Semantic Graph (MCP Memory)
- **Layer 4:** Durable Storage (KB Repo)
- **Layer 5:** Structured Data (External Store)
- **Layer 6:** Local Notes (Archive Folder)

### 📥 Ingestion Workflow
- Classify knowledge by type
- Deduplicate against existing entries
- Store in appropriate layer(s)
- Index for retrieval

### 🔄 Sync Operations
- Conversation exports
- Workspace state snapshots
- GitHub/Linear synchronization
- Cross-source consolidation

### 💾 Memory Patterns
- Short-term: Session context
- Medium-term: Project memory
- Long-term: GitHub/Linear/KB
- Semantic: MCP knowledge graph

### ✅ Quality Gate
- No duplicates
- No secrets in Git
- Complete indexes
- Cross-references linked

---

## The Problem It Solves

### Before Knowledge Operations

```
😡 Information scattered across 5+ systems
😡 Can't remember what you learned
😡 Duplicate information in different places
😡 Team knowledge disappears when people leave
😡 Context switching between tools
😡 No way to find related information
😡 Institutional memory lost
😡 Time spent re-learning the same things
```

### After Knowledge Operations

```
✅ Single decision-making framework
✅ Know what you know, find it fast
✅ One source of truth per fact
✅ Capture and retain team learning
✅ Seamless information flow
✅ Semantic search across all knowledge
✅ Documented institutional memory
✅ Never re-learn the same lesson
```

---

## Real-World Impact

### Example 1: Product Decision (Before)
```
Slack: "We should use Auth0"
Meeting: "I thought we were using custom auth?"
Email: "Decision was to migrate in Q1"
GitHub: No issue tracking this
Memory: Forgot by next sprint
Result: Decision made 3 times
```

### Example 1: Product Decision (After)
```
GitHub Issue #456 (source of truth)
├─ Decision: Auth0, Q1 timeline
├─ Link to: KB decision doc
├─ Link to: Memory file (quick access)
├─ Link to: MCP entity (semantic search)
└─ Committed with: timestamp, owner, rationale
```

---

## How It Works

### 1. Classify
Is this a business decision? Active work? Reference info? Personal preference?

### 2. Deduplicate
Search all layers. If it exists, update it. Don't create duplicates.

### 3. Store
Write to the appropriate layer based on type and use case.

### 4. Index
Update relevant indexes and create cross-references.

### The Result
- Information flows from GitHub → Memory → MCP → KB
- Nothing gets duplicated
- Everything is findable
- Context is never lost

---

## Key Principles

### ✋ One Source of Truth Per Fact
Don't duplicate the same information across systems. Maintain one canonical home, link from everywhere else.

### 🎯 Match Storage to Data Type
- Active work → GitHub first
- Quick access → Memory files
- Searchable → MCP memory
- Durable → KB repo
- Structured → External store

### 🔍 Search Before You Store
Deduplicate against existing knowledge. If it exists, update. If it's new, create it once.

### 🔗 Keep Everything Connected
Link GitHub → Memory → MCP → KB. Make knowledge discoverable from multiple angles.

### 🔐 Redact Before Committing
No API keys, passwords, or secrets in Git. Keep sensitive data safe.

### 📦 Archive, Don't Bloat
Memory files should stay concise. Archive old data regularly. Keep everything focused.

---

## The 6 Layers Explained

### Layer 1: Active Execution (GitHub + Linear)
Where the work actually happens. Source of truth for what's being done right now.

**Use:**
- Track active projects and roadmaps
- Document decisions that affect work
- Monitor deployments and releases
- Coordinate with team

**Example:**
```
GitHub Issue #456: Auth Migration Strategy
- Decision: Use Auth0
- Timeline: Q1 2025
- Owner: Backend Squad
- Status: In Progress
```

### Layer 2: Quick Access (Claude Memory)
Persistent context that loads automatically at session start.

**Use:**
- Project summaries
- Team conventions
- Key contact info
- Current priorities

**Example:**
```yaml
---
type: project-context
project: acme-api
tags: [api, backend, python]
---

# ACME API Project

**Status:** v2.3.0 in production

**Current Work:** Auth refactor (Q1 2025)

**Team:** Backend Squad (3 people)

**Blockers:** Performance issue in /users endpoint
```

### Layer 3: Semantic Search (MCP Memory)
Structured knowledge graph with relationship mapping. Find information semantically.

**Use:**
- Create entities for concepts
- Map relationships between ideas
- Query across all knowledge
- Discover connections

**Example:**
```
Entity: "Auth Migration"
Type: "Project"
Status: "In Progress"
Relations:
  - requires → Auth0 setup
  - blocks → Mobile v2 release
  - owner → Backend Squad
```

### Layer 4: Durable Storage (KB Repo)
Long-form documentation and synthesized knowledge. Git-tracked and archived.

**Use:**
- Decision logs
- Lessons learned
- Incident postmortems
- Process documentation
- Team onboarding

**Example:**
```
knowledge-base/
├── decisions/
│   ├── 2025-01-15-auth0-migration.md
│   └── 2024-12-20-database-strategy.md
├── learnings/
│   ├── api-performance.md
│   └── incident-post-mortems.md
└── processes/
    ├── code-review.md
    └── deployment.md
```

### Layer 5: Structured Data (External Store)
When you have too much data or need SQL queries.

**Use:**
- Large document libraries
- Full-text searchable content
- Complex data relationships
- Team-wide knowledge base

**Example:**
- Document library (100MB+)
- Incident archive (queryable)
- Customer feedback database

### Layer 6: Local Notes (Archive)
Personal workspace for temporary notes and organization.

**Use:**
- Session notes
- Temporary planning
- Local media organization
- Draft documents

**Rule:** Not for active code or upstream truth.

---

## The Workflow

```
New Knowledge
    ↓
Classify (what type is it?)
    ↓
Deduplicate (does it exist?)
    ↓
Store (right layer for this type)
    ↓
Index (update summaries and links)
    ↓
Verify Quality Gate
    ↓
✅ Complete
```

---

## Key Sections in SKILL.md

1. **When to Activate** — Recognize when to use this skill
2. **6-Layer Architecture** — Understand each storage layer
3. **Ingestion Workflow** — Step-by-step: classify → deduplicate → store → index
4. **Sync Operations** — Keep knowledge in sync across systems
5. **Memory Patterns** — Short/medium/long-term strategies
6. **Quality Gate** — Verification checklist
7. **Decision Tree** — Pick the right storage layer
8. **Anti-Patterns** — What NOT to do
9. **Real-World Examples** — Product decisions, performance problems
10. **Workflow Checklist** — Before, during, and after

---

## Who This Helps

### 👨‍💼 Product Managers
- Track decisions across multiple systems
- Build institutional memory
- Coordinate with engineering

### 👨‍💻 Engineers
- Know what you've already learned
- Avoid duplicate work
- Share knowledge with team

### 🏢 Team Leads
- Document team processes
- Capture lessons learned
- Onboard new team members

### 📚 Researchers
- Organize research findings
- Link related discoveries
- Synthesize information

### 👥 Teams
- Share collective knowledge
- Prevent knowledge loss
- Improve communication

---

## Quick Example

### Scenario: Performance Problem Discovery

**Before Knowledge Operations:**
```
Slack message: "The /users endpoint is slow"
GitHub issue: Opened by someone else
Claude session: Discussed 3 possible causes
Brain: Will forget by tomorrow
Result: Problem re-reported twice more
```

**With Knowledge Operations:**
```
1. GitHub Issue #123 (source of truth)
   └─ Problem: p99 > 2s
   └─ Root cause: Missing DB index
   └─ Solution: Add cache layer

2. Memory file: project-acme-api.md
   └─ Quick reference: endpoint slow (see #123)

3. MCP Entity: "/users endpoint"
   └─ Status: degraded
   └─ Needs: caching

4. KB Repo: learnings/users-performance.md
   └─ Full analysis and lessons learned

Result: Complete context, discoverable, saved for future
```

---

## Getting Started

1. **Read SKILL.md** — Understand the architecture and workflow
2. **Map your systems** — Where does your knowledge live now?
3. **Design your layers** — Which layer for each type of knowledge?
4. **Start small** — Pick one project or team
5. **Build the habit** — Deduplicate before storing every time
6. **Sync regularly** — Weekly or bi-weekly synchronization

---

## Key Takeaways

✅ **One source of truth** — Each fact has a canonical home  
✅ **Match storage to type** — Right layer for each data type  
✅ **Search before storing** — Deduplicate first, always  
✅ **Keep it connected** — Link everything together  
✅ **Automate retrieval** — Make information discoverable  
✅ **Retain team memory** — Capture and preserve knowledge  

---

## License

MIT — Use, modify, share freely with attribution.

---

## Version History

**v2.0** (Current) — Enhanced with 6-layer architecture, detailed workflows, real examples, 862 lines  
**v1.0** — Original Knowledge Operations skill by ECC (~250 lines)

---

**Master your knowledge. Control your context. Build lasting institutional memory.**

