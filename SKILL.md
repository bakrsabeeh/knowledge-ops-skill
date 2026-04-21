---
name: knowledge-ops-professional
description: Professional-grade knowledge base management, ingestion, sync, and retrieval across multiple storage layers (local files, MCP memory, vector stores, Git repos, external databases). Use when managing complex knowledge systems, organizing institutional memory, syncing across teams, deduplicating knowledge, or searching distributed information sources.
origin: ECC
tier: professional
version: 2.0
---

# Knowledge Operations Skill (Professional Edition v2.0)

Master multi-layered knowledge systems: ingestion, organization, syncing, and retrieval across local files, MCP memory, vector stores, Git repos, and external databases.

---

## When to Activate

**Knowledge Management Triggers:**
- User wants to save information to knowledge base
- Ingesting documents, conversations, or structured data
- Syncing knowledge across multiple systems
- Deduplicating or organizing existing knowledge
- Searching distributed information sources
- Building institutional memory
- Managing team knowledge systems

**Use Cases:**
- "Save this to KB"
- "Sync knowledge across systems"
- "What do I know about X?"
- "Ingest this document"
- "Deduplicate knowledge"
- "Update the knowledge base"
- "Find related information"

**Problem Signals:**
- Knowledge scattered across multiple systems
- Duplicate information in different stores
- Hard to find what you've already learned
- No single source of truth
- Team memory lost when people leave
- Context switching between systems

---

## Knowledge Architecture (6 Layers)

### Layer 1: Active Execution Truth

**Sources:**
- GitHub issues, PRs, discussions
- Release notes and roadmaps
- Linear issues, projects, documentation
- Slack threads and decisions

**Use For:**
- Current operational state
- Active engineering plans
- Roadmap and releases
- Team decisions

**Rule:** If something affects active work, put it here first.

**Example:**
```
GitHub Issue: #123 - Q1 Roadmap
- Feature A: In Progress (Jan 15-31)
- Feature B: Blocked on auth service
- Release: March 15 (tentative)
```

### Layer 2: Claude Code Memory (Quick Access)

**Location:** `~/.claude/projects/*/memory/`

**Format:** Markdown files with YAML frontmatter

**Types:**
- User preferences
- Project context
- Feedback and learnings
- Reference material
- Team conventions

**Use For:** Quick-access context that persists across conversations

**Automatically loaded at session start**

**Example:**
```yaml
---
type: project-context
project: acme-api
tags: [api, backend, python]
created: 2025-01-15
updated: 2025-01-20
---

# ACME API Project Context

## Tech Stack
- Python 3.11, FastAPI
- PostgreSQL, Redis
- Docker, Kubernetes

## Current State
- v2.3.0 in production
- Auth refactor in progress
- Performance issues: /users endpoint p99 > 2s

## Key Decisions
- No breaking changes until v3.0
- All new features behind feature flags
- Deploy to staging first, then prod
```

### Layer 3: MCP Memory Server (Structured Knowledge Graph)

**Access:** MCP memory tools
- `create_entities` — Create knowledge nodes
- `create_relations` — Map relationships
- `add_observations` — Add new facts
- `search_nodes` — Find existing knowledge

**Use For:**
- Semantic search across memories
- Relationship mapping
- Cross-project knowledge discovery
- Persistent knowledge graph

**Cross-session persistence with queryable structure**

**Example:**
```
Entity: "ACME API"
Type: "Service"
Observations:
  - Status: "Production (v2.3.0)"
  - Tech: "Python/FastAPI"
  - Team: "Backend Squad"

Relation: ACME API -> depends_on -> PostgreSQL
Relation: ACME API -> owns -> /users endpoint
```

### Layer 4: Knowledge Base Repo (Durable Documents)

**Location:** Dedicated knowledge base repository

**Format:** Markdown, organized by topic

**Use For:**
- Curated durable notes
- Session exports
- Synthesized research
- Operator memory
- Long-form documentation
- Decision logs

**Rule:** Preferred durable store for cross-machine context

**Example Structure:**
```
knowledge-base/
├── decisions/
│   ├── 2025-01-15-auth-strategy.md
│   ├── 2024-12-20-database-migration.md
│   └── 2024-11-10-architecture-review.md
├── learnings/
│   ├── api-performance-optimization.md
│   ├── deployment-lessons.md
│   └── incident-postmortems.md
├── processes/
│   ├── code-review-guidelines.md
│   ├── deployment-checklist.md
│   └── incident-response.md
├── team/
│   ├── onboarding-guide.md
│   ├── project-structure.md
│   └── communication-norms.md
└── INDEX.md
```

### Layer 5: External Data Store (Supabase, PostgreSQL, etc.)

**Use For:**
- Structured data
- Large documents
- Full-text search
- Complex queries
- Scalable storage

**Good For:**
- Documents too large for memory files
- Data requiring SQL queries
- Team-wide knowledge access
- Long-term archival

**Example:**
- Document library (100MB+ searchable documents)
- Team knowledge base (1000s of entries)
- Incident archive (queryable by date, service, impact)

### Layer 6: Local Context/Archive Folder

**Location:** Local machine, non-repo directory

**Use For:**
- Human-facing notes
- Archived gameplans
- Local media organization
- Temporary non-code docs
- Personal workspace

**Rule:** Writable for information storage, but NOT a shadow code workspace

**Do NOT Use For:**
- Active code changes
- Repo truth that should live upstream
- Live working directories

---

## Ingestion Workflow

### Stage 1: Classify

**What type of knowledge is it?**

| Type | Destination | Priority |
|------|-------------|----------|
| Business decision | Memory file + MCP | High |
| Active roadmap/release | GitHub + Linear first | High |
| Personal preference | Memory file (user type) | Medium |
| Reference info | Memory file + MCP | Medium |
| Large document | External store + summary | Low |
| Conversation/session | KB repo + memory summary | Low |
| Technical pattern | KB repo + MCP | High |
| Team process | KB repo + memory | High |

### Stage 2: Deduplicate

**Check if knowledge already exists:**

```markdown
## Deduplication Checklist

- [ ] Search memory files for existing entries
- [ ] Query MCP memory with relevant terms
- [ ] Check GitHub issues/PRs for related context
- [ ] Check Linear for project planning
- [ ] Search knowledge base repo
- [ ] No duplicates found? Proceed to store
- [ ] Duplicate found? Update existing instead
```

**Search Strategy:**
```bash
# Search memory files
grep -r "topic" ~/.claude/projects/*/memory/

# Search knowledge base repo
grep -r "topic" knowledge-base/

# Query MCP memory
mcp_memory_search_nodes(query="topic", entity_type="Concept")
```

### Stage 3: Store

**Write to appropriate layer(s):**

```markdown
## Storage Decision Matrix

For business decisions:
  1. Update Claude Code memory (quick access)
  2. Create/update MCP memory nodes
  3. If affects roadmap: update GitHub issue/Linear
  4. If durable: add to KB repo

For active work:
  1. Update GitHub issue/PR/discussion
  2. Update Linear if planning work
  3. Mirror to memory file for quick access
  4. Add to KB repo if decision

For reference info:
  1. Update memory file
  2. Create MCP memory entities
  3. Add to KB repo if valuable

For large documents:
  1. Store in external data store
  2. Create summary in memory file
  3. Create MCP reference node
  4. Add to KB repo with link to full doc
```

**Example Commit:**
```
Add: Q1 roadmap decision (GitHub #123)

- Feature A: Jan 15-31 (Backend Squad)
- Feature B: Blocked on auth service (unblock by Jan 20)
- Release: March 15 (tentative)

Stored in:
- GitHub issue #123 (source of truth)
- Memory: project-acme-api.md (quick access)
- MCP: Roadmap entity linked to Features
- KB: decisions/2025-01-15-q1-roadmap.md

Related: #456, #789
```

### Stage 4: Index

**Update relevant indexes:**

```markdown
## Index Updates

After storing knowledge:
  - Update INDEX.md in KB repo
  - Update project memory file frontmatter tags
  - Add MCP relations to existing nodes
  - Update GitHub project board if applicable
  - Notify relevant teams of new knowledge
```

---

## Sync Operations

### Conversation Sync (Session Export)

**When:** After important sessions, at end of sprint

**What to capture:**
- Session summary (what was discussed/decided)
- Key decisions made
- Next steps and owners
- Problems discovered
- Solutions documented
- Code examples or patterns

**Workflow:**
```markdown
1. Review conversation history
2. Extract key insights and decisions
3. Remove noise and repetition
4. Create markdown summary with frontmatter
5. Deduplicate against existing knowledge
6. Store in KB repo
7. Commit with reference to session
```

**Example:**
```yaml
---
type: session-export
source: claude-conversation
date: 2025-01-20
participants: [claude, user]
topics: [auth-refactor, performance]
duration: 2h 30m
outcome: decision
---

# Q1 Auth Refactor Planning Session

## Summary
Discussed strategy for migrating from custom auth to JWT+OAuth.
Identified performance bottleneck in token validation.

## Decisions
- Use Auth0 as OAuth provider
- Migrate gradually using feature flag
- Complete by end of Q1

## Next Steps
- [ ] Auth0 setup (Owner: @backend)
- [ ] Token validation optimization (Owner: @perf)
- [ ] Client integration (Owner: @frontend)

## Concerns
- Breaking changes for existing clients
- Performance during transition
- Cost of Auth0 at scale

## Solutions
- Dual support during transition period
- Cache validated tokens in Redis
- Negotiate volume discount with Auth0
```

### Workspace State Sync

**When:** Weekly or before major changes

**What to capture:**
- Project structure (directory map)
- Current configuration
- Team status
- Active issues and blockers
- Deployment status

**Workflow:**
```bash
# Generate directory map
tree -L 3 --gitignore > workspace-structure.md

# Capture config (redacted)
# - Remove API keys, passwords, secrets
# - Keep structure and non-sensitive settings

# Generate status report
# - Open issues count
# - Current deployments
# - Team capacity

# Commit to KB
git add workspace-state/
git commit -m "Sync: workspace state as of 2025-01-20"
```

### GitHub / Linear Sync

**When:** Information affects active execution

**Priority Order:**

1. **Update GitHub/Linear first** (source of truth)
   - Create/update issue
   - Add to project board
   - Link related items
   - Set milestone

2. **Update memory file** (quick access)
   - Summary of decision
   - Link to GitHub issue
   - Quick reference

3. **Update MCP memory** (semantic search)
   - Create entity for concept
   - Link to GitHub issue
   - Add observations

4. **Update KB repo** (if durable context)
   - Document decision
   - Record reasoning
   - Archive for future reference

**Example:**
```markdown
GitHub Issue #456: Auth Refactor Strategy

Description:
Migrate from custom auth to JWT+OAuth (Auth0)

Details:
- [Link to KB: decisions/auth-strategy.md]
- Related: #123 (Q1 roadmap)
- Team: Backend Squad
- Timeline: Q1 2025

Status:
- [x] Decision made
- [ ] Implementation started
- [ ] Testing complete
- [ ] Deployed to prod

Comment: Updated memory file and KB with decision context.
```

### Cross-Source Knowledge Sync

**When:** Consolidating information from multiple sources

**Sources:**
- Claude/ChatGPT/Grok conversation exports
- Browser bookmarks
- GitHub activity events
- Slack decision threads
- Meeting notes
- External documentation

**Workflow:**
```markdown
1. Gather from all sources
2. Identify common themes
3. Deduplicate across sources
4. Create synthesis document
5. Add to KB repo
6. Create MCP entities for concepts
7. Link back to original sources
```

**Example:**
```yaml
---
type: synthesis
sources:
  - github-issues: [#123, #456, #789]
  - slack-thread: https://...
  - claude-session: 2025-01-20
  - external-docs: [url1, url2]
date: 2025-01-20
synthesis-date: 2025-01-20
---

# Team Knowledge: API Performance Optimization

## Problem (from multiple sources)
- /users endpoint: p99 > 2s (GitHub #123)
- Database query slow (Slack thread)
- No caching layer (Claude session)
- Missing indexes (External docs)

## Solutions Proposed
1. Add caching layer (Redis)
2. Optimize database queries
3. Add missing indexes
4. Paginate large result sets

## Decision
Implement in order: cache → optimize → index → paginate

## Related Issues
- #123 (reported by user)
- #456 (performance review)
- #789 (architecture improvement)

## Next Steps
- [ ] Implement caching (Owner: @perf, Due: Jan 31)
- [ ] Optimize queries (Owner: @db, Due: Feb 15)
```

---

## Memory Patterns (Best Practices)

### Short-term: Current Session Context

**Use:** In-session task tracking

**Tools:** TodoWrite, sticky notes in workspace

**Duration:** Current session only

**Example:**
```markdown
# Today's Tasks
- [ ] Review PR #456
- [ ] Fix /users endpoint performance
- [ ] Deploy auth-refactor v0.1
- [ ] Update team on Q1 timeline
```

### Medium-term: Project Memory Files

**Use:** Cross-session recall

**Location:** `~/.claude/projects/*/memory/`

**Duration:** Project duration (months)

**Example:**
```yaml
---
type: project-context
project: acme-api
tags: [api, backend, python, active]
created: 2025-01-01
updated: 2025-01-20
---

# ACME API - Project Context

[Project details, current state, key context...]
```

### Long-term: GitHub + Linear + KB

**Use:** Active execution truth + durable synthesized context

**Location:**
- GitHub: issues, PRs, discussions, releases
- Linear: projects, planning docs
- KB repo: synthesized notes, decisions, learnings

**Duration:** Indefinite (archived for future reference)

**Example:**
```
GitHub Issue #123: Q1 Roadmap (active source of truth)
↓
Linear Doc: Q1 Planning (planning and coordination)
↓
KB Repo: decisions/2025-q1-roadmap.md (archived reference)
```

### Semantic Layer: MCP Knowledge Graph

**Use:** Permanent structured data with relationship mapping

**Tools:**
- `mcp__memory__create_entities` — Create knowledge nodes
- `mcp__memory__create_relations` — Map relationships
- `mcp__memory__add_observations` — Add new facts
- `mcp__memory__search_nodes` — Find existing knowledge

**Example:**
```
Entity: "Auth Refactor"
Type: "Project"
Status: "In Progress"
Observations:
  - Timeline: Q1 2025
  - Owner: Backend Squad
  - Cost: $5K (Auth0)
  - Impact: Breaking change for clients

Relation: "Auth Refactor" -> blocks -> "Mobile App v2"
Relation: "Auth Refactor" -> requires -> "Auth0 Setup"
Relation: "Auth Refactor" -> has_decision -> "GitHub #456"
```

---

## Quality Gate

**Before completing any knowledge operation, verify:**

- [ ] No duplicate entries created (searched all layers)
- [ ] Sensitive data redacted from Git-tracked files
- [ ] Indexes and summaries updated
- [ ] Appropriate storage layer chosen for data type
- [ ] Cross-references added where relevant
- [ ] Frontmatter/metadata complete
- [ ] Consistent naming conventions used
- [ ] Related items linked
- [ ] If GitHub/Linear item: updated with links to memory/KB
- [ ] If memory file: updated with link to GitHub/Linear
- [ ] If KB repo: committed with clear message

---

## Storage Layer Decision Tree

```
Is this active work that affects engineering?
├─ YES → GitHub issue/PR/discussion first
│        ├─ Quick access? Add to memory file
│        ├─ Durable decision? Add to KB repo
│        └─ Searchable? Add to MCP memory
└─ NO → Personal preference/reference?
        ├─ Quick access → Memory file
        ├─ Searchable → MCP memory
        ├─ Large document → External store
        └─ Durable → KB repo

Is this a large document?
├─ YES → External data store
│        ├─ Summary → Memory file
│        ├─ Reference → MCP memory
│        └─ Index → KB repo
└─ NO → Continue...

Does this need semantic search?
├─ YES → MCP memory (create entities/relations)
└─ NO → Continue...

Is this durable knowledge?
├─ YES → KB repo
└─ NO → Memory file (for quick access only)
```

---

## Anti-Patterns to Avoid

### ❌ Shadow Workspace
Don't use local archive/context folder as live code workspace.
Do use it for notes and non-code files only.

### ❌ Parallel Knowledge Copies
Don't duplicate the same fact in multiple systems.
Do maintain one canonical source, link from others.

### ❌ Unredacted Secrets
Don't commit API keys, passwords to Git.
Do redact before committing, use environment variables.

### ❌ Unbounded Memory Files
Don't let memory files grow indefinitely.
Do archive old data regularly, keep files focused.

### ❌ No Deduplication
Don't create duplicate entries.
Do search first, then create or update.

### ❌ Wrong Storage Layer
Don't put execution truth in local notes.
Don't put long-form docs in memory files.
Do match storage layer to data type.

### ❌ Missing Connections
Don't leave knowledge isolated.
Do link GitHub → Memory → KB → MPC.

---

## Real-World Examples

### Example 1: Product Decision

```
Situation: Team decides to switch auth providers

Flow:
1. Create GitHub issue #456 "Auth Provider Migration"
   - Decision: Switch to Auth0
   - Timeline: Q1 2025
   - Cost: $5K
   - Link: [KB decision doc]

2. Update memory file: project-acme-api.md
   - Key decision: Auth0 migration (see GitHub #456)
   - Timeline: Q1
   - Quick reference

3. Create MCP entities:
   - Entity: "Auth0 Migration"
   - Type: "Project"
   - Status: "In Progress"
   - Relation: "Auth0 Migration" -> requires -> "Team training"
   - Relation: "Auth0 Migration" -> blocks -> "v2 release"

4. Write to KB repo:
   - decisions/2025-01-15-auth0-migration.md
   - Document: reasoning, costs, risks, timeline
   - Archive for future reference

5. Update indexes:
   - Add to KB INDEX.md
   - Add to project timeline
   - Add to decision log
```

### Example 2: Performance Problem Discovery

```
Situation: Performance issue discovered during session

Flow:
1. Update GitHub issue #123 "/users endpoint p99 > 2s"
   - Add root cause analysis
   - Link proposed solutions
   - Set milestone

2. Export session to KB repo:
   - Create: learnings/users-endpoint-performance.md
   - Document: what caused it, how discovered, what tried
   - Include: test results, benchmarks

3. Update memory file: project-acme-api.md
   - Current issues: /users endpoint slow (see GitHub #123)
   - Workaround: use pagination endpoint
   - Timeline: fix in sprint 5

4. Create MCP entities:
   - Entity: "/users endpoint"
   - Type: "API Endpoint"
   - Status: "Degraded"
   - Observation: "p99 > 2s, needs caching"
   - Relation: "/users endpoint" -> needs -> "Redis cache"

5. Commit to KB:
   - git add learnings/
   - git commit -m "Doc: Users endpoint performance analysis (GitHub #123)"
```

---

## Tools & Integration

### Tools to Use

**Claude Memory:**
- Memory files in `~/.claude/projects/*/memory/`
- Automatically loaded at session start

**MCP Memory Server:**
- `create_entities` — Create knowledge nodes
- `create_relations` — Create relationships
- `add_observations` — Add facts to entities
- `search_nodes` — Find existing knowledge

**GitHub:**
- Issues (planning, decisions)
- PRs (active work)
- Discussions (team context)
- Release notes (history)

**External Stores:**
- Supabase/PostgreSQL (structured data)
- S3/Cloud Storage (large documents)
- Elasticsearch (full-text search)

### Integration Points

```
GitHub Issue
    ↓ (links to)
Memory File
    ↓ (references)
MPC Memory Entity
    ↓ (indexed in)
KB Repo Decision Doc
    ↓ (archived in)
External Store
```

---

## Workflow Checklist

When starting knowledge operations:

```markdown
## Before Ingesting Knowledge
- [ ] Classified the knowledge type
- [ ] Searched for existing entries
- [ ] Identified duplicates (if any)
- [ ] Determined storage layer(s)
- [ ] Planned sync strategy

## During Storage
- [ ] Added frontmatter/metadata
- [ ] Used consistent naming
- [ ] Redacted sensitive info
- [ ] Created cross-references
- [ ] Updated indexes
- [ ] Linked to GitHub/Linear if applicable

## After Completing
- [ ] Verified no duplicates created
- [ ] Checked all links work
- [ ] Committed to appropriate system
- [ ] Updated memory file if needed
- [ ] Updated MCP memory if needed
- [ ] Notified relevant team members
- [ ] Archived old data if needed

## Follow-up (1 week)
- [ ] Verify knowledge is accurate
- [ ] Check if anything needs updating
- [ ] Look for related knowledge to link
- [ ] Clean up any redundant entries
```

