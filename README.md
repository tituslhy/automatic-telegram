# Data Lakehouse 101: hands-on Iceberg lab

One notebook, two parts, built around the card `sales` table from our chat.

- **Part 1 (labs 0 to 8): laptop only.** Parquet and Apache Iceberg with PyIceberg, a SQLite catalog, a local folder as "S3", and SQL through DuckDB. No Docker needed.
- **Part 2 (labs 9 to 15): the real stack on Docker.** The same table moves to MinIO (S3), a Nessie catalog and a Trino SQL engine, so you can watch them work together.

Files: `iceberg_lab.ipynb` (saved with outputs, so you can read it on your phone first), `docker-compose.yml` (Part 2 only), `requirements.txt`, this README.

## What's inside

| Lab | Topic |
|---|---|
| 0 | Setup and fake card data (Singapore merchants) |
| 1 | Parquet vs CSV, reading the footer stats and encodings |
| 2 | Create the Iceberg table, open the catalog row, metadata.json, manifest list and manifests |
| 3 | Bad Monday load, time travel to Sunday (by id, tag, timestamp), rollback |
| 4 | File skipping with min/max stats, and the jumbled-dates counter-example |
| 5 | Partitioning by day, then switching to month |
| 6 | Schema changes: add and rename a column |
| 7 | Housekeeping: small files, compaction, expiring snapshots, orphan files |
| 8 | Bonus: change data capture from snapshots, feeding a mock RAG re-embedding job |
| 9 | Part 2: start the stack and check it's alive |
| 10 | Same table in S3 with a Nessie catalog: watch the pointer move and files land |
| 11 | Trino joins: a second engine reads and writes the same table |
| 12 | Nessie branches: Monday's load with write-audit-publish, two tables merged at once |
| 13 | The CFO, Nessie edition: time travel by commit and a catalog-wide tag |
| 14 | Compaction with Trino, and why file cleanup is different with Nessie |
| 15 | Cheat sheet (Spark/Trino SQL), and switching it all off |

## Setup on a Mac

### 1. Python (for both parts)

You need Python 3.12 or newer (`python3 --version`).

```bash
brew install uv                      # skip if you already have uv
cd ~/Downloads/iceberg-lab           # wherever you saved these files
uv venv --python 3.12
source .venv/bin/activate
uv pip install -r requirements.txt
```

No uv? `brew install python@3.12`, then `python3.12 -m venv .venv`, `source .venv/bin/activate`, `pip install -r requirements.txt`.

### 2. Docker (Part 2 only)

Install Docker Desktop and start it. In Settings > Resources, give it at least 6 GB of memory (Trino is hungry). Then, in this folder:

```bash
docker compose up -d       # first time downloads about 2 GB of images
docker compose ps          # minio, nessie and trino running; minio-setup exits after making the bucket
```

Give Trino about 30 seconds to start. Handy pages while you work:
- MinIO console: http://localhost:9001 (admin / password). Watch Parquet and metadata files appear.
- Trino web UI: http://localhost:8080 (any username). Every query shows up here.
- Trino SQL from a terminal: `docker exec -it trino trino --catalog iceberg --schema finance`

### 3. Run it

```bash
jupyter lab iceberg_lab.ipynb
```

Choose **Run > Run All Cells**. Part 1 takes about 30 seconds. If Docker isn't running, the notebook stops at Lab 9 with a clear message and everything above it still works. Re-running is always safe: Part 1 wipes `lab_data/` and Part 2 resets its tables and branches.

When you're done: `docker compose down -v` stops everything and wipes the stack.

## What I tested, and what I couldn't

**Tested:** the whole notebook, top to bottom, twice in a row (0 errors), from a clean install of the exact versions in `requirements.txt` (Linux, Python 3.13, Docker 29), using this `docker-compose.yml`:
- **Trino:** the exact `trinodb/trino:480` image from the compose file.
- **Nessie:** the official Nessie 0.110.1 server, with the same settings as the compose file. My test machine couldn't download images from GitHub's registry, so I ran Nessie's official release file (from Maven Central) in a Java container instead of the `ghcr.io/projectnessie/nessie:0.110.1` image. Same program, different packaging.
- **S3:** my test machine couldn't download the MinIO images either, so I used another S3-compatible server in MinIO's place, on the same port with the same bucket.

**Not tested:**
- The MinIO and `mc` images themselves, and the MinIO web console. The compose file pulls them from MinIO's own registry (quay.io). If those tags won't download, tell me and I'll swap them.
- Running on macOS. Trino, Nessie and MinIO all publish Apple Silicon images, so it should work.

## Honest notes from building it

- `pyiceberg-core` is needed for day/month partitioned writes (Lab 5), and `s3fs` for reading and writing through Nessie (Part 2). Both are in the requirements.
- PyIceberg 0.12 has no proper compaction. Part 1 rewrites the whole table instead; Part 2 shows the real thing with Trino's `optimize`.
- PyIceberg 0.12's snapshot expiry doesn't delete files, so Lab 7 cleans orphans itself. Lab 14 explains why you must **not** do that with Nessie: Nessie keeps only the current snapshot in Iceberg's metadata, and keeps history in its own commits.
- DuckDB has its own Iceberg extension, but I couldn't download it to test, so DuckDB always gets its data through PyIceberg here.
- Lab-only settings: fixed passwords, no TLS, and an in-memory Nessie that forgets everything when it stops. Never copy this setup to anything real.
