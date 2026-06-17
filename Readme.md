# ⚙️ LogNexus — Distributed Log Aggregation

> A centralized log collection and query engine for distributed environments — agents ship structured logs from multiple nodes, with PostgreSQL as the queryable backend and a minimal HTTP interface for log retrieval and search.

---

## 📌 Overview

LogNexus is a distributed log aggregation system built in C++ that solves the problem of collecting and querying logs across multi-node environments. Lightweight agents run on each node and ship structured log data to a central server, which stores logs in PostgreSQL and exposes them through a minimal HTTP API for real-time querying and search.

---

## ✨ Engineering Highlights

- **Lock-free ring buffer** for high-throughput log ingestion without contention
- **Batched PostgreSQL writes** to minimize I/O overhead under sustained load
- Structured log schema with full-text search support
- Minimal HTTP interface for log retrieval without heavyweight dependencies
- Agent-based architecture — lightweight footprint per node

---

## 🛠️ Tech Stack

| Technology | Role |
|------------|------|
| C++ | Core server & agent engine |
| PostgreSQL | Queryable log storage backend |
| Docker | Containerized deployment |
| Linux | Target runtime environment |

---

## 🏗️ Architecture

```
┌─────────────────────────────────────────┐
│           Distributed Nodes              │
│  ┌──────────┐  ┌──────────┐  ┌────────┐ │
│  │  Agent 1 │  │  Agent 2 │  │ Agent N│ │
│  └────┬─────┘  └────┬─────┘  └───┬────┘ │
└───────┼─────────────┼─────────────┼──────┘
        │             │             │
        ▼             ▼             ▼
   ┌─────────────────────────────────────┐
   │         LogNexus Central Server      │
   │   Lock-Free Ring Buffer (Ingest)     │
   │   Batch Writer → PostgreSQL          │
   │   HTTP Query API                     │
   └─────────────────────────────────────┘
```

---

## 🚀 Getting Started

### Prerequisites

- Linux (Ubuntu 20.04+ recommended)
- PostgreSQL 14+
- Docker & Docker Compose
- `libpqxx` (C++ PostgreSQL client)
- `libmicrohttpd` or similar for HTTP server

### Run with Docker Compose

```bash
git clone https://github.com/yourusername/LogNexus.git
cd LogNexus

# Start the server + PostgreSQL
docker-compose up -d

# Deploy agent on a node
docker run --network=host lognexus-agent \
  --server http://your-server:8080 \
  --node-id node-01
```

### Build from Source

```bash
mkdir build && cd build
cmake .. -DCMAKE_BUILD_TYPE=Release
make -j$(nproc)

# Start server
./lognexus-server --config server.json

# Start agent on each node
./lognexus-agent --server http://server:8080 --node-id node-01
```

---

## 📁 Project Structure

```
LogNexus/
├── server/
│   ├── main.cpp
│   ├── ring_buffer/          # Lock-free ingest buffer
│   ├── writer/               # Batched PostgreSQL write engine
│   └── api/                  # HTTP query interface
├── agent/
│   ├── main.cpp
│   ├── collector/            # Log source collectors
│   └── shipper/              # Log shipping to server
├── schema/
│   └── logs.sql              # PostgreSQL schema
├── docker-compose.yml
├── CMakeLists.txt
└── README.md
```

---

## 🗃️ Database Schema

```sql
CREATE TABLE logs (
    id          BIGSERIAL PRIMARY KEY,
    node_id     TEXT NOT NULL,
    timestamp   TIMESTAMPTZ NOT NULL,
    level       TEXT NOT NULL,      -- INFO, WARN, ERROR, DEBUG
    service     TEXT,
    message     TEXT NOT NULL,
    metadata    JSONB,
    created_at  TIMESTAMPTZ DEFAULT NOW()
);

CREATE INDEX idx_logs_node_timestamp ON logs(node_id, timestamp DESC);
CREATE INDEX idx_logs_level ON logs(level);
CREATE INDEX idx_logs_message_fts ON logs USING GIN(to_tsvector('english', message));
```

---

## 🌐 HTTP API

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/logs` | Query logs with filters |
| GET | `/logs?node=node-01` | Filter by node |
| GET | `/logs?level=ERROR` | Filter by log level |
| GET | `/logs?search=timeout` | Full-text search |
| GET | `/logs?from=<ts>&to=<ts>` | Time-range query |
| GET | `/health` | Server health status |

---

## ⚙️ Configuration

**Server (`server.json`)**
```json
{
  "port": 8080,
  "db_url": "postgresql://user:pass@localhost/lognexus",
  "ring_buffer_size": 65536,
  "batch_size": 500,
  "flush_interval_ms": 200
}
```

**Agent (`agent.json`)**
```json
{
  "server_url": "http://server:8080",
  "node_id": "node-01",
  "log_sources": ["/var/log/app.log", "/var/log/syslog"],
  "ship_interval_ms": 100
}
```

---

## 📄 License

MIT License — see [LICENSE](LICENSE) for details.

---

## 🤝 Contributing

Pull requests are welcome. For major changes, please open an issue first to discuss what you'd like to change.

---

**Status:** 🔶 In Progress
