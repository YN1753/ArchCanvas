English | [简体中文](README_ZH.md)

# ArchCanvas

<p align="center">
  <strong>AI-Powered Visual Database Architecture & ER Design Studio with Warm Papercraft Neo-Brutalism Aesthetics</strong>
</p>

<p align="center">
  <strong>Live Demo (Zero-Login Sandbox): <a href="https://arch.starryheavens.uk">https://arch.starryheavens.uk</a> &middot; Ecosystem Portal: <a href="https://starryheavens.uk">https://starryheavens.uk</a></strong>
</p>

<p align="center">
  <a href="https://github.com/YN1753/ArchCanvas/releases"><img src="https://img.shields.io/github/v/release/YN1753/ArchCanvas?style=flat-square&color=blue&label=Release" alt="Latest Release" /></a>
  <a href="https://github.com/YN1753/ArchCanvas/actions"><img src="https://img.shields.io/github/actions/workflow/status/YN1753/ArchCanvas/ci.yml?style=flat-square&label=CI" alt="CI" /></a>
  <img src="https://img.shields.io/badge/Platform-Windows%20%7C%20macOS%20%7C%20Linux-orange?style=flat-square" alt="Platform" />
  <img src="https://img.shields.io/badge/Arch-x86__64%20%7C%20ARM64-blueviolet?style=flat-square" alt="Architecture" />
  <img src="https://img.shields.io/badge/Go-1.27+-00ADD8?style=flat-square&logo=go" alt="Go Version" />
  <img src="https://img.shields.io/badge/React-19-61DAFB?style=flat-square&logo=react" alt="React Version" />
  <img src="https://img.shields.io/badge/Database-SQLite-003B57?style=flat-square&logo=sqlite" alt="SQLite" />
  <img src="https://img.shields.io/badge/License-MIT-green?style=flat-square" alt="License" />
</p>

---

## Overview

**ArchCanvas** (`v1.5.1`) is a visual database modeling and Go architecture workbench built for modern software engineers. Instead of generic glassmorphism, it adopts a **Warm Papercraft & Neo-Brutalist Studio** aesthetic (`#faf7f0` warm paper, `1.5px` crisp ink borders, terracotta accents) and embeds a **white-box two-stage AI derivation pipeline** on top of CloudWeGo `eino`.

It introduces a seamless **Dual-View Model** switching cleanly between **Standard Chen's Conceptual ER Diagrams** and **Physical Relational Tables**, plus one-click compilation-verified **Go Project Scaffold Generation**.

```text
+--------------------------------------------------------------------------+
|                         ArchCanvas Studio Canvas                         |
|                                                                          |
|  [ Conceptual View - Standard Chen's ER ]                                |
|    (Username)  (Email)                                                   |
|         \       /                                                        |
|      +-----------+           < Publish >          +-----------+          |
|      |   User    |---- 1 -------[1:N]------ N ----|  Article  |          |
|      |   users   |                                | articles  |          |
|      +-----------+                                +-----+-----+          |
|            | (id [PK])                               /     \             |
|                                                (id [PK]) (Title)         |
|  [ Relational View - Physical SQL Tables ]                               |
|  +-----------------+       1             N       +-----------------+     |
|  | users           |---------------------------->| articles        |     |
|  +-----------------+                             +-----------------+     |
|  | PK id: BIGINT   |                             | PK id: BIGINT   |     |
|  |    name: STRING |                             | FK author_id    |     |
|  +-----------------+                             +-----------------+     |
|                                                                          |
|  [Top Bar]:  Conceptual (Chen)  <->  Physical (Tables)  <->  Source DSL  |
|  [Command Dock]: "Add many-to-many tags for articles and moderated ..."  |
+--------------------------------------------------------------------------+
```

---

## Key Features

1. **Dual-View Modeling (Standard Chen's ER <-> Physical Relational Tables <-> Source DSL)**
   - **Standard Chen's Conceptual View**: Renders bilingual entity rectangles (`Business Concept` + `physical_table`), diamond relationship nodes with cardinalities (`1:1`, `1:N`, `M:N`), underlined PK attributes, automatic promotion of pure M:N junction tables (e.g., `article_tags`) into conceptual diamonds, and foreign-key pruning.
   - **Topology-Aware 2D Clustered Layout**: Computes graph node degrees to center hub entities and cluster subgraphs into a balanced 16:9 / 4:3 viewport, paired with nearest cardinal handles, midpoint relationship interpolation, and obstacle-avoiding attribute placement.
   - **Relational Table View & Source DSL**: Inspect exact SQL types (`BIGINT`, `VARCHAR(64)`), `PK/UQ/FK` markers, field-level Bezier edges, and copyable JSON DSL specs.

2. **White-Box Two-Stage AI Architecture Agent (`cloudwego/eino`)**
   - **Stage 1 (`propose_requirement`)**: Extracts conceptual entities, attributes, and design operations without immediately mutating physical tables, streaming reasoning tokens over SSE.
   - **Ambiguity Decision Gate**: Dual-layer validation (pre-flight length guard + LLM decision gate + post-check entity floor) triggers structured clarification cards before persisting ambiguous requirements.
   - **Stage 2 (`save_er_design`)**: Derives dialect-specific SQL types, Go mappings, and indexes, then persists atomically with coordinate preservation and self-healing centering.
   - **Model Hot-Switching**: Supports OpenAI, DeepSeek, Qwen, Ollama, and custom OpenAI-compatible endpoints with live `/models` probing and hot-reloaded `config.yaml` / `.env` persistence.

3. **Multi-Dialect SQL DDL Reverse Engineering & Round-Trip Fidelity**
   - Parses `CREATE TABLE` DDL for **MySQL**, **PostgreSQL** (`SERIAL`, `BIGSERIAL`, inline `REFERENCES`), and **SQLite**.
   - Extracts explicit `FOREIGN KEY` constraints and infers logical `*_id` foreign keys while preserving single-line and block comments across SQL round-trips.

4. **HD Export & One-Click Binary Clipboard Copy**
   - Exports crisp rasterized PNG, lossless vector SVG, multi-dialect SQL DDL, and Mermaid ER syntax.
   - Writes binary PNG directly to the system clipboard for instant paste (`Cmd+V` / `Ctrl+V`) into Feishu, Notion, or Markdown docs.

5. **Modular Zustand Slices & RFC 6902 Incremental Patch History**
   - Separates state into orthogonal slices (`erDesignSlice`, `conceptualSlice`, `historySlice`, `projectSlice`, `aiChatSlice`, `uiSlice`).
   - Uses forward/inverse RFC 6902 JSON Patches with 600ms text-input coalescing for synchronized dual-view Undo/Redo.

6. **Production-Grade Go Project Scaffold Generator**
   - Generates a complete Standard Go Layout repository (`cmd/server`, `configs`, `internal/model`, `internal/repository`, `internal/service`, `internal/handler`, `internal/router`, `pkg/response`) from the current schema.
   - Automatically derives GORM `HasMany`, `BelongsTo`, and `many2many` associations, wires explicit constructor dependency injection, validates syntax with `go/format`, escapes Go reserved keywords, and streams a clean ZIP directly from memory (`archive/zip`).

7. **RFC 9562 UUIDv7, Single Portable Binary & Public Showcase Mode**
   - Uses time-sorted RFC 9562 UUIDv7 keys to keep SQLite B+ trees append-friendly.
   - Embeds the React 19 + Vite SPA inside a single Go binary via `//go:embed`, stores `data/archcanvas.db` and `configs/config.yaml` alongside the executable, and supports `-showcase` / `SHOWCASE_MODE=true` for zero-login public sandbox demos with visitor isolation and per-IP rate limiting (powering [https://arch.starryheavens.uk](https://arch.starryheavens.uk)).

---

## Benchmark Evaluation

Automated benchmark suite under `server/testdata/eval/cases.json` and `server/internal/eval` (full report in [docs/benchmark.md](docs/benchmark.md)):

| Metric | Sample Size | Measured | Target | Status | Notes |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Ambiguity False Negative (`FN / P`) | 15 positive (25 total) | **0.00%** (0/15) | <= 5.0% | **PASS** | Pre-flight guard + entity count decision gate catches vague inputs |
| Ambiguity False Positive (`FP / N`) | 10 negative (25 total) | **0.00%** (0/10) | <= 10.0% | **PASS** | Complete requirements and incremental prompts pass cleanly |
| Physical Modeling Rule Pass Rate | 10 business scenarios | **100.00%** (10/10) | 100.0% | **PASS** | Enforces non-null PKs, FK column alignment, and M:N junction tables |
| E2E Scaffold `go build` + AutoMigrate | 10 generated repos | **100.00%** (10/10) | 100.0% | **PASS** | Verified with real `go build`, `go vet`, and in-memory SQLite AutoMigrate |

---

## Architectural Trade-offs & Known Limitations

- **No Vector RAG Pipeline**: Inputs are concise architectural specifications rather than multi-thousand-page private document corpora; avoiding vector DBs keeps memory footprint minimal and latency sub-second through phased workflows + structured JSON self-repair (`pkg/llmjson`).
- **Modular Monolith vs. Microservices**: Embedding React 19 in a single Go binary with side-by-side SQLite storage minimizes deployment friction for local workstations and single-node showcase servers.
- **Generated Scaffold Scope**: Produces production-structured REST handlers, GORM repositories, service skeletons, and migrations; domain-specific payment signing or custom third-party webhooks are intentionally left for developer extension.

---

## System Architecture

```mermaid
flowchart TD
    Client["Web Studio (Vite + React 19 + React Flow + Zustand)"] -->|"HTTP / SSE"| Router["Gin Router (/api/v1)"]
    Router --> Middleware["Security / CORS / Trace / Showcase Guard"]
    Middleware --> Handler["Handlers (Project / Agent / Generator)"]

    Handler -->|"Typed DTO Validation"| DTO["DTO & Validator"]
    Handler -->|"Use Cases"| Service["Services (Project / Agent / Generator)"]

    Service -->|"LLM Inference & /models Probe"| AgentMgr["ModelManager (CloudWeGo Eino)"]
    AgentMgr -->|"Hot Config Writeback"| Config["configs/config.yaml & .env"]
    AgentMgr -->|"OpenAI / DeepSeek / Ollama"| LLM["Remote LLM Endpoints"]
    Service -->|"Agent Tools"| Tools["Eino Tools (save_er_design / propose_requirement)"]

    Service -->|"Go AST Format & ZIP Stream"| GenEng["Scaffold Generator (embed.FS + go/format + archive/zip)"]

    Service -->|"Transactions & Diff Persistence"| Repo["Repositories (ProjectRepo / ERDesignRepo)"]
    Repo -->|"RFC 9562 UUIDv7"| IDPkg["pkg/id"]
    Repo -->|"GORM + Coordinate Memory"| SQLite[("SQLite (archcanvas.db)")]
```

---

## Quick Start

### 1. Run Portable Prebuilt Binary

Download the archive for your OS from [GitHub Releases](https://github.com/YN1753/ArchCanvas/releases) (`darwin-arm64`, `darwin-amd64`, `linux-amd64`, `linux-arm64`, `windows-amd64`):

```bash
# Default local mode (127.0.0.1:8080, data stored beside binary)
./archcanvas

# Custom port and host
ARCHCANVAS_AUTH_TOKEN="your-secret-token" ./archcanvas -host 0.0.0.0 -p 8888 -d /data/archcanvas.db

# Public zero-login showcase sandbox mode
SHOWCASE_MODE=true ./archcanvas -host 0.0.0.0 -port 8080
```

### 2. Build from Source (`Makefile`)

```bash
make build   # Build React SPA + embed + compile single Go binary
make test    # Run backend and frontend test suites
make run     # Build and launch locally
```

---

## Tech Stack

- **Frontend**: React 19, TypeScript, Vite 8, `@xyflow/react` (React Flow 12), Tailwind CSS v4, Zustand 5, Zod 4, `html-to-image`
- **Backend**: Go 1.27+, Gin, GORM, SQLite, CloudWeGo Eino (`github.com/cloudwego/eino`), `text/template` + `go/format` + `archive/zip`, RFC 9562 UUIDv7, Viper

---

## License

Released under the [MIT License](LICENSE).
