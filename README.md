# workspace-cli

> A workspace protocol for structured knowledge graphs.

---

## What is workspace-cli?

workspace-cli is an open protocol — not a product, not a platform.

A workspace is a graph of typed, dimensioned nodes. Declared by a contract (`config.yaml`). Operated by a uniform CLI. Independent of where data physically lives.

```bash
ws create note client=acme project=website --slug "initial-brief"
ws set brief-initial status=in-progress
ws refs brief-initial --in
ws find "content strategy"
```

These commands work identically whether nodes are stored as markdown files, PostgreSQL records, S3 objects, or remote API resources.

**The semantics live in the protocol. Not in the interface.**

---

## The Core Insight

In most tools, data and its representation are the same thing. Notion stores and displays. Obsidian stores and displays. Change one, you change the other. You're locked in.

workspace-cli separates them completely.

**The semantic contract is permanent. The physical representation is temporary.**

The index holds the semantic truth — dimensions, types, relationships. The storage adapter holds the physical form — files, records, API resources. Change the adapter, change the form. The knowledge stays intact.

This means:
- A workspace of GitHub issues can become a folder of markdown files navigable in Obsidian
- A markdown vault can migrate to PostgreSQL for collaboration — same CLI, same structure
- A database can be materialized as a file structure and back again

**Same knowledge. Different forms. Zero loss.**

---

## The Three Pillars

### 1. Storage Adapter — Where data lives

Defines the physical layer. Decides how nodes are stored and retrieved.

| Adapter | Nodes are... |
|---|---|
| Filesystem | Files on disk |
| PostgreSQL | Records in tables |
| S3 | Objects in buckets |
| GitHub API | Issues, PRs, discussions |
| HTTP API | Remote resources |
| Custom | Anything a developer imagines |

Swap adapters without touching your semantic structure.

### 2. Index Adapter — How we query

A queryable cache of node metadata. SQLite by default. Always reconstructible. Never the source of truth.

Enables cross-dimension queries, backlinks, full-text search, and full workspace reconstruction from any physical form.

### 3. Extensions & Modes — How nodes behave

A node type has a mode. The mode defines how nodes are created, read, and interacted with.

| Mode | Nodes are... |
|---|---|
| `node` | Generic — indexed only, no content interpretation |
| `markdown` | Text documents with frontmatter and wikilinks |
| `db-views` | SQL view abstractions with dynamic filters |
| `gh-issue` | GitHub issues as navigable nodes |
| `pdf` | Indexed, referenceable documents |
| `workspace` | Embedded child workspaces |

---

## The Compatibility Contract

Storage adapters and extensions are not universally compatible. Each adapter declares which modes it supports. This matrix defines what transitions are possible.

```
filesystem  × markdown   ✓ native
filesystem  × node       ✓ native
postgresql  × markdown   ✓
postgresql  × db-views   ✓ native
github-api  × gh-issue   ✓ native
github-api  × markdown   ✗
s3          × pdf        ✓ native
```

You know exactly what's possible — including future migrations — before you start.

---

## Representation Transitions

Because the index holds semantic truth independently of storage, you can change physical form without losing knowledge.

**GitHub issues → Markdown files:**
```
config: github-api × gh-issue  →  filesystem × markdown
ws rebuild
→ Each issue becomes a .md file
→ Dimensions preserved. Wikilinks preserved.
→ Open in Obsidian. Graph appears.
```

**Markdown vault → PostgreSQL:**
```
config: filesystem × markdown  →  postgresql × markdown
ws rebuild
→ Notes become DB records
→ Same CLI. Same structure. Multi-user now possible.
```

**The semantic contract never changes. Only the physical form does.**

---

## The Constellation

Workspaces reference each other. A markdown note can reference a database view which references a GitHub issue.

```
workspace-notes (filesystem/markdown)
    ↓ refs
workspace-github (github-api/gh-issue)
    ↓ refs
workspace-finance (postgresql/db-views)
```

Semantically unified. Physically distributed. No migration. No centralization.

---

## Humans and AI — One Protocol

```bash
# Human
ws find "expired contracts"
ws refs client-acme --in

# AI agent — exact same commands
ws find "expired contracts"
ws refs client-acme --in
```

No special API for agents. Humans and machines navigate the same knowledge graph with the same protocol.

---

## From a Personal Vault to an Enterprise Constellation

```bash
# One person — 2 commands
ws init my-vault
ws create note --slug "first-note"

# A team — same protocol, different scale
ws init company-knowledge
```

Start small. Grow without starting over.

---

## Status

- [x] Architecture specification V0.1
- [ ] Core CLI (Python — in progress)
- [ ] Filesystem adapter + SQLite index
- [ ] Markdown extension
- [ ] Hub web interface

---

## Learn More

- [WHITEPAPER.md](./WHITEPAPER.md) — Full concept and vision
- [USECASES.md](./USECASES.md) — Real-world implementations


© 2026 Tabo Kidane (tabzkid)
Released under MIT License.
