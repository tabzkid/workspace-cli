# workspace-cli — Protocol Specification

**Version:** 0.1
**Status:** Draft
**Author:** Tabo Kidane (tabzkid)

---

## 1. Overview

workspace-cli is an open protocol for structuring and navigating local knowledge graphs. It defines:

- A semantic URI format for addressing any resource
- A universal node model
- Standardized storage strategies
- An implementation-independent command semantics
- An identity and cross-workspace reference system

This document defines the protocol — not the implementation. Any language or tool can implement workspace-cli and remain compatible with this protocol.

---

## 2. Core Concepts

### 2.1 The Workspace

A workspace is a locally anchored knowledge graph. It is:

- **Declared** by a semantic contract (`config.yaml`)
- **Versionable** — designed to be managed by git
- **Identified** by a globally unique UUID v4
- **Autonomous** — operable without a central service

A workspace combines two simultaneous representations over the same local space:

**The URI structure** — a node's path encodes its meaning. Navigating the filesystem is navigating the ontology.

**The knowledge graph** — every node can reference any other, regardless of where its data physically lives.

### 2.2 The Node

The fundamental unit of the protocol. A node is a semantic entity — typed, dimensioned, addressable, referenceable. A node is not data. It is a pointer to data, enriched with semantic context.

### 2.3 The Source

The actual data behind a node. The source is sovereign — the protocol never moves it. It can live in the local workspace, a database, an API, or an external filesystem.

### 2.4 The Local Ontology

Declared in `config.yaml`. Defines the workspace's dimensions, spaces, and types. Stable and versioned. The protocol requires that the ontology never changes destructively — additions only.

---

## 3. Identity

### 3.1 UUID v4

Every identifier in the workspace-cli protocol uses UUID v4 (RFC 4122). A UUID v4 is globally unique by nature — 128 random bits, no coordination required.

- **Node `_id`**: UUID v4, generated at creation, never modified
- **Workspace `id`**: UUID v4, generated at `ws init`, never modified

### 3.2 Workspace Identity

```yaml
# .ws/workspace.yaml — versioned, shared
id: 7f3a9c2b-4a5b-4c3d-8e9f-1a2b3c4d5e6f
name: "my-workspace"
protocol: "workspace-cli/0.1"
created: "2026-01-15"
```

### 3.3 External Workspace Resolution

The location of referenced workspaces is declared locally and never versioned:

```yaml
# .ws/local.yaml — never versioned, machine-specific
workspaces:
  7f3a9c2b-...: /home/user/workspaces/finance
  9a3b2c1d-...: /mnt/fileshare/company-knowledge
```

---

## 4. The Semantic URI

### 4.1 Principle

A node's path encodes its meaning. Each path segment maps to an element of the ontology declared in `config.yaml`.

```
{space}/{dim_value_1}/{dim_value_2}/.../{name}.{ext}

clients/acme/abc/initial-brief.md
│        │    │   └── name + extension
│        │    └────── "project" dimension value
│        └─────────── "client" dimension value
└──────────────────── "clients" space
```

### 4.2 URI Schemes

**Semantic URI — navigation within the current workspace**
```
{space}/{dim_values}/{name}
clients/acme/abc/initial-brief
```
Path relative to the workspace root. Human-readable, navigable.

**Routable URI — cross-workspace reference**
```
ws://{workspace-uuid}/{semantic-path}
ws://7f3a9c2b-.../clients/acme/abc/initial-brief
```
The workspace UUID serves as the routing key. The path identifies the node within that workspace.

**Permanent URI — indestructible reference by _id**
```
ws:node:{node-uuid}
ws:node:9a3b2c1d-4a5b-4c3d-8e9f-1a2b3c4d5e6f
```
Globally unique. Stable even if the node changes dims, name, or adapter. Used for internal node-to-node references.

**External source URI — standard schemes**
```
file:///home/user/documents/report.pdf
https://github.com/org/repo/issues/142
pg://host/database/table/42
s3://bucket/prefix/object
```
The protocol reuses standard schemes for external sources. No custom scheme.

### 4.3 Naming Rules

All protocol identifiers follow the pattern `[a-z0-9\-\_]+`:
- Lowercase only
- Digits, hyphens, underscores allowed
- No spaces, uppercase, accented characters, dots, or special characters

Applies to: dimension names, spaces, types, catalog values, node names.

Free-form fields (`description`, `name`, content) accept full Unicode.

### 4.4 Name and Uniqueness

The `name` is a node's human-readable identifier — typed by the user in the CLI, and used as the filename when the node is materialized in the workspace. It is not globally unique by default.

Two nodes may share the same name in different spaces or dimensions:
```
clients/acme/abc/initial-brief.md     ← name: initial-brief
clients/globex/xyz/initial-brief.md   ← name: initial-brief — valid
```

**`filename_unique: true`** enforces global uniqueness of `name` within the current workspace. The core always manages relationships by `_id` internally — this option only affects name resolution in the CLI and wikilink compatibility (Obsidian-compatible mode).

Name resolution in the CLI:
```
unique name    → direct resolution
ambiguous name → explicit error, user must specify dims
_id (prefix)   → direct resolution, always unambiguous
```

---

## 5. The Node Model

A node is structured in four field groups. This organization reflects the nature of each piece of information — its origin, mutability, and role in the protocol.

### 5.1 Permanent Identity

Generated at creation. Never changes. Independent of any ontology.

```yaml
_id:        string    # UUID v4 — globally unique, permanent
created:    string    # ISO 8601 — date indexed into the workspace
created_by: string    # creator identity
```

### 5.2 Semantic Context

Derived from `config.yaml` and the user's intent. Defines the node's meaning in the graph. `type`, `mode`, and `space` come directly from the declared ontology — they are not mere technical metadata; they carry the node's significance within the protocol.

```yaml
type:         string    # type declared in config.yaml — carries the ontology
mode:         string    # extension mode — determines behavior
space:        string    # space declared in config.yaml — ontology anchor
dims:         object    # {dim_name: dim_value} — position in the ontology
name:         string    # node name — becomes the filename if materialized
extension:    string    # file extension (md, sql, pdf, csv…) — null if none
status:       string    # node state (open, in-progress, done, archived…)
tags:         array     # free-form tags
refs:         array     # references to other nodes
date_context: string    # ISO 8601 — date of the source content (default: created)
                        # a document from 2023 indexed in 2026 keeps date_context: 2023
```

### 5.3 System Tracking

Automatically managed by the core on every modification.

```yaml
updated:    string    # ISO 8601 — last workspace modification
updated_by: string    # modifier identity
```

### 5.4 Physical Location

Indicates where the source lives and how to access it. `path` and `uri` may coexist — an externally indexed file with dims has a semantic position in the workspace (sidecar) AND an actual source URI.

```yaml
path:     string    # semantic path in the workspace
                    # → embedded source  : clients/acme/report.pdf
                    # → visible sidecar  : clients/acme/report.pdf.sidecar
                    # → null if hidden sidecar only
uri:      string    # source URI if external
                    # → file:///home/user/documents/report.pdf
                    # → https://github.com/org/repo/issues/142
                    # → null if source is in the workspace
storage:  string    # adapter managing the source
                    # → filesystem, postgresql, s3, github-api…
```

**Path + URI coexistence cases:**

```
Externally indexed PDF with dims
  path    = clients/acme/report.pdf.sidecar        ← sidecar in workspace
  uri     = file:///home/user/documents/report.pdf ← actual source
  storage = filesystem

GitHub issue
  path    = knowledge/issues/142.sidecar
  uri     = https://github.com/org/repo/issues/142
  storage = github-api

PDF embedded in workspace
  path    = clients/acme/report.pdf                ← source and semantic position
  uri     = null
  storage = filesystem

DB record
  path    = finance/acme/invoice-42.sidecar        ← if visible sidecar
  uri     = null                                   ← located by adapter + type_config
  storage = postgresql
```

### 5.5 Immutable Fields

```
_id, type, mode, space, created, created_by
```

### 5.6 Mutable Fields

```
status, tags, refs, name, dims, date_context
updated, updated_by, path, uri
```

Any modification triggers an update to `updated` and `updated_by`.

### 5.7 Ref Structure

```yaml
refs:
  - id: 9a3b2c1d-...       # permanent _id — always used for resolution
    name: budget-2025       # human-readable label — never used for resolution
    workspace: 7f3a9c2b-... # workspace UUID if cross-workspace, omitted otherwise
```

The protocol requires that refs always use `_id`. The `name` is a display convenience for the user.

---

## 6. Storage Strategies

### 6.1 Principle

The node's source is sovereign. The protocol never moves it. The storage strategy defines where the node's ws metadata lives — not the source itself.

### 6.2 Embedded

The ws metadata is embedded inside the source itself.

Only possible if the source can carry metadata:
- Text file → YAML frontmatter at the top of the file
- DB record → `_ws_metadata` JSONB column

```yaml
# Markdown — frontmatter
---
_id: 7f3a9c2b-...
type: brief
dims:
  client: acme
status: active
refs:
  - id: 9a3b2c1d-...
    name: budget-2025
---
Document body...
```

```sql
-- DB record — JSONB column
INSERT INTO invoices (client_id, amount, _ws_metadata)
VALUES ('acme', 5000, '{"_id": "7f3a9c2b-...", "dims": {...}}');
```

Embedded is only available when the source is in the workspace or when the adapter controls the source schema.

### 6.3 Visible Sidecar

A companion file in the workspace path carries the ws metadata. The source remains where it is.

**Naming convention:**
```
{filename}.{ext}.sidecar

annual-report.pdf.sidecar
schema.json.sidecar
```

The visible sidecar follows the node in the workspace — if the node changes path, the sidecar changes path too.

**ws index --uri case** — external source:
The sidecar carries the filename of the remote source. The source stays at its location.
```
inbox/annual-report-2025.pdf.sidecar   ← filename from the remote file
```

The extension defines the format and content of the visible sidecar. For `db-views` with `extensions: [sql]`, the visible sidecar is a `.sql` file. For `db-views` with `extensions: [csv]`, the visible sidecar is a `.csv` file accompanied by a `.csv.sidecar`.

### 6.4 Hidden Sidecar

The ws metadata is stored in `.ws/` — invisible in the workspace root. One file per mode.

**Naming convention:**
```
.ws/{mode}.nodes.yaml

.ws/node.nodes.yaml
.ws/markdown.nodes.yaml
.ws/pdf.nodes.yaml
.ws/db-views.nodes.yaml
.ws/db-record.nodes.yaml
```

Each file contains the list of nodes of that mode using the hidden sidecar strategy.

### 6.5 Parallel

Multiple strategies active simultaneously, kept in sync by the core. Used for redundancy or specific requirements.

```
db-record : embedded (_ws_metadata JSONB) + hidden sidecar (offline access)
markdown  : embedded (frontmatter) + hidden sidecar (machine-readable backup)
```

### 6.6 Matrix by Mode

| Mode | Embedded | Visible Sidecar | Hidden Sidecar |
|---|---|---|---|
| `node` | ✗ | `filename.ext.sidecar` | `.ws/node.nodes.yaml` |
| `markdown` | ✓ frontmatter | `filename.md.sidecar` | `.ws/markdown.nodes.yaml` |
| `pdf` | ✗ | `filename.pdf.sidecar` | `.ws/pdf.nodes.yaml` |
| `image` | ✗ | `filename.ext.sidecar` | `.ws/image.nodes.yaml` |
| `db-views` | ✗ | `.sql` / `.csv` + `.sidecar` | `.ws/db-views.nodes.yaml` |
| `db-record` | ✓ JSONB | `filename.sidecar` | `.ws/db-record.nodes.yaml` |

---

## 7. ws create vs ws index

The protocol distinguishes two ways of bringing a node into the graph.

### 7.1 ws create

Creates both the source AND the node simultaneously. The source is born in the workspace. The sidecar is created according to the configured strategy.

```
ws create {type} {dim=value...} [--name text] [--from file]

→ source created in the workspace at the semantic path
→ sidecar created per strategy
→ node indexed in the graph
```

`--from` allows copying an existing file as the source instead of creating an empty file.

### 7.2 ws index

The source already exists. It is integrated into the graph with semantic context. The source remains where it is.

```
ws index {type} {dim=value...} [--name text]
         [--uri scheme://...]
         [--record-id id]

→ source unmodified, not moved
→ sidecar created per strategy
→ node indexed in the graph
```

**Without type or dims** — the node lands in the space declared for uncontextualized capture in `system.reserved`. The user enriches it later via `ws set`.

```bash
ws index --uri "file:///home/user/documents/report.pdf"
→ lands in system.reserved space
→ sidecar per strategy
→ enriched later via ws set
```

---

## 8. The Config Contract

`config.yaml` is the workspace's semantic contract. It defines the local ontology.

### 8.1 Minimal Structure

```yaml
version: "0.1"

dimensions:
  {name}:
    description: string       # optional
    parent: string            # optional — parent dimension

spaces:
  {name}:
    description: string       # optional
    tree: []                  # ordered dimensions — [] for flat space
    physical: []              # tree subset for physical path
    folder: true              # creates a root folder (default: true)

types:
  {name}:
    space: string             # existing space
    at: string                # anchoring dimension in the tree
    mode: string              # extension mode
    filename: string          # filename pattern
    extensions: []            # accepted extensions
    storage: string           # named adapter (default: filesystem)
    metadata: string          # metadata strategy (embedded, sidecar, ws, parallel)

system:
  reserved: string            # space name for ws index without context
  editor: string
  locale: string
  storage:
    default: filesystem
    adapters:
      {name}:
        type: string
        # adapter-specific properties
```

### 8.2 Type Properties

Each mode may declare additional properties in the type definition. These properties are defined by the extension via its `config_schema()`.

```yaml
# Example — db-views mode
types:
  budget-view:
    mode: db-views
    storage: postgresql
    space: finance
    at: project
    extensions: [sql]
    table_source: v_budgets                                    # type property
    where_clause: "client='{client}' AND project='{project}'" # type property
```

The node's dimensions are injected into `where_clause` at execution time.

---

## 9. Command Semantics

The protocol defines the semantics of each command independently of the implementation.

### Core Commands — Universal

| Command | Semantics |
|---|---|
| `ws init` | Initializes a workspace. Generates `.ws/` and `workspace.yaml`. |
| `ws create` | Creates source + node. Source is born in the workspace. |
| `ws index` | Integrates an existing source into the graph. Source unmodified. |
| `ws set` | Modifies mutable fields of a node. |
| `ws list` | Lists nodes by metadata filter. No source access. |
| `ws find` | Searches metadata (name, tags). No source access. |
| `ws refs` | Returns a node's relations (inbound and/or outbound). |
| `ws delete` | Removes the node from the graph. Backup before deletion if configured. |
| `ws rebuild` | Reconstructs the index from sources. Idempotent operation. |
| `ws connect` | Declares an external workspace in `local.yaml`. |
| `ws catalog` | Manages dimension values. |

### Extension Commands — Declared by Mode

Extensions may register additional commands, namespaced by the extension.

```bash
ws execute {id}     # db-views — executes the view live
ws edit {id}        # markdown, db-views/sql — opens in editor
ws show {id}        # any mode — displays metadata and context
ws open {id}        # any mode — opens the source in its native application
```

### Identifier Resolution

Every command accepts `{id}` resolved in this order:

1. UUID `_id` prefix → direct resolution
2. Exact `name` → resolved if unique, error if ambiguous
3. `ws:node:{uuid}` → permanent resolution

---

## 10. The Extension Contract

An extension implements a mode. It declares three contracts.

### 10.1 Node Schema

The properties this mode adds to the base node. These properties are stored in the sidecar or via embedded — never in the index.

### 10.2 Config Schema

The `type_properties` valid in `config.yaml` for this mode. The core validates the config against this schema on startup.

### 10.3 Required Protocols

The protocols the adapter must implement for this mode. Compatibility is verified on every command.

---

## 11. The Adapter Contract

An adapter implements the physical storage of one or more modes. It declares the protocols it supports.

### 11.1 Standard Protocols

| Protocol | Meaning | Adapters |
|---|---|---|
| `CanWriteFiles` | Binary and text file storage | filesystem, s3 |
| `CanWriteRecords` | DB record creation and reading | postgresql, sqlite |
| `CanQueryViews` | View and query execution | postgresql, sqlite |
| `CanStream` | Streaming read/write | filesystem, s3 |
| `CanIndexExternal` | Reference an external URI | all |

### 11.2 Adapter × Mode Compatibility

```
filesystem  × node          ✓ CanWriteFiles
filesystem  × markdown      ✓ CanWriteFiles
filesystem  × pdf           ✓ CanWriteFiles, CanStream
filesystem  × image         ✓ CanWriteFiles
filesystem  × db-views      ✗ requires CanQueryViews
filesystem  × db-record     ✗ requires CanWriteRecords
postgresql  × db-views      ✓ CanQueryViews
postgresql  × db-record     ✓ CanWriteRecords
postgresql  × markdown      ✓ CanWriteFiles (text as column)
s3          × pdf           ✓ CanWriteFiles, CanStream
s3          × image         ✓ CanWriteFiles
```

Verification is systematic on every command. If the config changes without `ws reload`, the inconsistency is detected before any operation.

---

## 12. The Index

The index is a context cache — not a source of truth. Always reconstructible via `ws rebuild`.

### 12.1 What the Index Stores

```
_id, type, mode, space, dims, status, tags, refs
path and/or uri
name, extension, storage
created, created_by, updated, updated_by, date_context
lightweight metadata extracted at indexing time:
  → pdf       : page_count, title, author
  → image     : width, height, format
  → db-record : display_name (value of a business column)
```

### 12.2 What the Index Never Stores

```
markdown file body content
SQL view result data
binary content of a PDF or image
DB record columns beyond display_name
```

---

## 13. Protocol Invariants

These rules must hold at all times. A conformant implementation guarantees them.

**Node**
1. Every node has a UUID v4 `_id` unique within the workspace
2. Immutable fields (`_id`, `type`, `mode`, `space`, `created`, `created_by`) never change after creation
3. `updated` and `updated_by` reflect the last system modification
4. `path` and `uri` may coexist when a node has both a semantic workspace position and an external source
5. Every node ref points to an `_id` that exists in the graph

**Workspace**
6. `.ws/` always exists on the local filesystem — regardless of the adapter
7. `config.yaml`, `catalog.yaml`, `workspace.yaml` are never delegated to an adapter
8. `local.yaml` is never versioned
9. `index.db` is never versioned — always reconstructible

**Config**
10. The ontology changes by addition only — no breaking changes
11. Every type references an existing space
12. Every type references a mode declared by an available extension
13. Adapter × mode compatibility is verified on every command

**Refs**
14. Refs always use `_id` as identifier — never name alone
15. `filename_unique: true` enforces global uniqueness of `name` within the workspace

---

## 14. Protocol Versioning

The protocol is semantically versioned (`MAJOR.MINOR`).

- **MINOR**: backwards-compatible additions (new optional fields, new modes)
- **MAJOR**: breaking changes (modification of required fields, semantic changes)

A workspace declares its protocol version in `workspace.yaml`. A workspace-cli tool verifies version compatibility at startup.

---

© 2026 Tabo Kidane (tabzkid) — workspace-cli Protocol Specification v0.1
Released under the MIT License.
