# automatic-telegram

Hands-on labs for learning the modern data lakehouse: Parquet, Apache Iceberg, a Nessie catalog, Trino and Apache Spark, all running on your laptop.

Every lab uses fake Singapore card transactions, so there's nothing to download and nothing sensitive in the repo.

## What's here

| Folder | Lab | What you learn |
|---|---|---|
| [`iceberg/`](iceberg/) | Data Lakehouse 101 | Parquet internals, Iceberg tables (snapshots, time travel, partitioning, schema changes, compaction), then the same table on S3 + Nessie + Trino |
| [`spark/`](spark/) | Spark 101 | Driver and executors, lazy evaluation, `explain()`, shuffles and skew, and Spark writing Iceberg tables that Trino reads |

Each folder has its own README with the lab-by-lab details. Do the Iceberg lab first; the Spark lab builds on it.

## One stack, one venv

Both labs share the same Docker stack and the same Python environment, so those live here at the root:

```
automatic-telegram/
├── docker-compose.yml     # MinIO (S3), Nessie, Trino, Spark
├── requirements.txt       # everything both notebooks need
├── iceberg/
└── spark/
```

| Service | What it plays | Where to look |
|---|---|---|
| MinIO / RustFS | S3 storage | http://localhost:9001 (admin / password) |
| Nessie | Iceberg catalog, with git-style branches | http://localhost:19120 |
| Trino | Fast SQL reader | http://localhost:8080 |
| Spark | Heavy-duty writer, via Spark Connect | http://localhost:4040 (Spark UI) |

## Quick start (macOS)

You need Python 3.12+, [uv](https://docs.astral.sh/uv/) and Docker Desktop with at least 8 GB of memory (Settings > Resources).

```bash
# 1. Python
uv venv --python 3.12
source .venv/bin/activate
uv pip install -r requirements.txt

# 2. The stack (first run downloads about 3 GB of images)
docker compose up -d
docker compose ps

# 3. A lab
jupyter lab iceberg/iceberg_lab.ipynb
jupyter lab spark/spark_lab.ipynb
```

Part 1 of the Iceberg lab runs without Docker. Everything else needs the stack up.

When you're done:

```bash
docker compose down -v     # stops everything and wipes the stack
```

## Lab-only setup

Fixed passwords, no TLS and an in-memory Nessie that forgets everything when it stops. It's built for learning, so don't copy it anywhere real.
