# Data Lakehouse 101 + Spark 101: hands-on labs

Two notebooks that share one Docker stack.

- `iceberg_lab.ipynb`: the Data Lakehouse 101 lab (Parquet and Iceberg, 16 labs in two parts, below).
- `spark_lab.ipynb`: the Spark 101 lab (3 short labs, see **Spark lab** further down).

## Iceberg lab

One notebook, two parts, built around the card `sales` table from our chat.

- **Part 1 (labs 0 to 8): laptop only.** Parquet and Apache Iceberg with PyIceberg, a SQLite catalog, a local folder as "S3", and SQL through DuckDB. No Docker needed.
- **Part 2 (labs 9 to 15): the real stack on Docker.** The same table moves to MinIO (S3), a Nessie catalog and a Trino SQL engine, so you can watch them work together.

Files: `iceberg_lab.ipynb` and `spark_lab.ipynb` (both saved with outputs, so you can read them on your phone first), `docker-compose.yml` (Iceberg Part 2 and the Spark lab), `requirements.txt`, this README.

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

Install Docker Desktop and start it. In Settings > Resources, give it at least 8 GB of memory (Trino and Spark are both hungry; 6 GB is enough if you skip the Spark lab). Then, in this folder:

```bash
docker compose up -d       # first time downloads about 3 GB of images
docker compose ps          # minio, nessie, trino, spark and spark-s3-relay running; minio-setup exits after making the bucket
```

Give Trino about 30 seconds to start. Handy pages while you work:
- Storage console: http://localhost:9001/rustfs/console/ (admin / password). Watch Parquet and metadata files appear.
- Trino web UI: http://localhost:8080 (any username). Every query shows up here.
- Trino SQL from a terminal: `docker exec -it trino trino --catalog iceberg --schema finance`
- Spark UI: http://localhost:4040 (jobs, stages, tasks; used in the Spark lab)

### 3. Run it

```bash
jupyter lab iceberg_lab.ipynb
```

Choose **Run > Run All Cells**. Part 1 takes about 30 seconds. If Docker isn't running, the notebook stops at Lab 9 with a clear message and everything above it still works. Re-running is always safe: Part 1 wipes `lab_data/` and Part 2 resets its tables and branches.

When you're done: `docker compose down -v` stops everything and wipes the stack.

## Spark lab

`spark_lab.ipynb`, three short labs on 20 million fake card transactions (made inside Spark, nothing to download):

| Lab | Topic | 101 stops |
|---|---|---|
| A | The counting centres: driver, executors and tasks, lazy evaluation, reading `explain()`, a tour of the Spark UI, what happens when a centre loses power | 2, 3 |
| B | Sums are easy, medians are not: partitions, shuffles, `percentile_approx` vs exact median, with the MB shuffled measured for each | 4 |
| C | Spark writes, Trino reads: Spark creates an Iceberg table through Nessie, `MERGE INTO` late corrections, compaction with `rewrite_data_files`, and why Nessie refuses `expire_snapshots` | 5, 6 |

It needs the Docker stack (step 2 above), and the same Python setup. If you already set up the venv for the Iceberg lab, just add the new package:

```bash
source .venv/bin/activate
uv pip install -r requirements.txt      # adds pyspark-client (no Java needed on your Mac)
docker compose up -d                     # starts the new spark services next to the old ones
jupyter lab spark_lab.ipynb
```

**Run > Run All Cells** takes about a minute once Spark is up. On Spark's very first start it downloads the Iceberg jars (about 100 MB) into a Docker volume, so give it a minute or two; the notebook waits for it. Re-running is safe: Lab C rebuilds its own table in a separate `spark_lab` namespace, so the Iceberg lab's `finance` tables are never touched.

How it's wired:
- **Spark 4.1.4** runs as a *Spark Connect* server in the `spark` container (`local[4]`: one process playing driver and executor, 4 task slots, 3 GB). The notebook is a thin Python client on port 15002, so there's no Java on your Mac.
- Spark's catalog is called **`nessie`** (Nessie's REST catalog, `main` branch); Trino calls the same thing **`iceberg`**. Same tables, two names.
- **`spark-s3-relay`** is a one-line helper. Nessie tells every client "your files are at `http://localhost:9000`", which is right for your Mac but wrong inside the Spark container. The relay shares Spark's network and forwards `localhost:9000` to the storage container. Without it, Spark can create tables but every write fails with "Connect to http://localhost:9000 failed".
- If you restart only Spark (`docker compose restart spark`), the relay loses its link. Run `docker compose up -d` again to fix it.

## What I tested, and what I couldn't (Iceberg lab)

**Tested:** the whole notebook, top to bottom, twice in a row (0 errors), from a clean install of the exact versions in `requirements.txt` (Linux, Python 3.13, Docker 29), using this `docker-compose.yml`:
- **Trino:** the exact `trinodb/trino:480` image from the compose file.
- **Nessie:** the official Nessie 0.110.1 server, with the same settings as the compose file. My test machine couldn't download images from GitHub's registry, so I ran Nessie's official release file (from Maven Central) in a Java container instead of the `ghcr.io/projectnessie/nessie:0.110.1` image. Same program, different packaging.
- **S3:** my test machine couldn't download the MinIO images either, so I used another S3-compatible server in MinIO's place, on the same port with the same bucket.

**Not tested:**
- Dec 14 update: MinIO stopped publishing free Docker images, so the S3 server is now RustFS 1.0.7 (S3-compatible, same port, same bucket, same login), and the bucket is made with the AWS CLI image. Tested: RustFS starts healthy, makes the bucket and works with PyIceberg. Not tested together with Nessie and Trino.
- Running on macOS. Trino, Nessie and MinIO all publish Apple Silicon images, so it should work.

## Spark lab: what I tested, and what I couldn't

**Tested (Dec 17):** the whole Spark lab, top to bottom, twice in a row, plus once on a freshly wiped stack (0 errors), from the pinned `requirements.txt` (Linux, Python 3.13), with this `docker-compose.yml`: the exact `apache/spark:4.1.4-java21-python3`, `alpine/socat:1.8.0.3`, `rustfs/rustfs:1.0.7` and `trinodb/trino:480` images. Nessie was again the official 0.110.1 release run in a Java container (my test machine can't download from GitHub's registry). I also re-ran the **whole Iceberg lab** on the new stack: 0 errors, so adding Spark broke nothing, and RustFS + Nessie + Trino now have a full run together.

**Not tested:**
- Spark downloading the Iceberg jars itself. My test machine's containers can't reach Maven Central directly, so I gave Spark the same two jars from a local folder. Your Mac can reach it, so the normal download should just work.
- Running on macOS. Every image above publishes an Apple Silicon (arm64) build, so it should work.

## Honest notes from building it

- `pyiceberg-core` is needed for day/month partitioned writes (Lab 5), and `s3fs` for reading and writing through Nessie (Part 2). Both are in the requirements.
- PyIceberg 0.12 has no proper compaction. Part 1 rewrites the whole table instead; Part 2 shows the real thing with Trino's `optimize`.
- PyIceberg 0.12's snapshot expiry doesn't delete files, so Lab 7 cleans orphans itself. Lab 14 explains why you must **not** do that with Nessie: Nessie keeps only the current snapshot in Iceberg's metadata, and keeps history in its own commits.
- DuckDB has its own Iceberg extension, but I couldn't download it to test, so DuckDB always gets its data through PyIceberg here.
- Iceberg's newest Spark build is for Spark 4.1 (Iceberg 1.12.0), so the lab uses Spark 4.1.4 even though Spark 4.3 exists.
- Nessie sets `gc.enabled=false` on its tables, so Spark's `expire_snapshots` is refused. That's deliberate (history lives in Nessie's commits; use Nessie's GC tool). Lab C shows the refusal.
- Lab-only settings: fixed passwords, no TLS, and an in-memory Nessie that forgets everything when it stops. Never copy this setup to anything real.
