# ZArchive — Archive Station

ZArchive is a lightweight, self-hosted "Archive Station" designed to ingest, store, index, and serve digital artifacts and their metadata reliably and efficiently. It is intended for organizations or individuals who need a predictable archival workflow (long-term storage, deduplication, searchable metadata, and reproducible exports).

This README gives an overview, quick start instructions, configuration examples, operational guidance, and notes for contributors.

---

## Key concepts

- Archive Station: A host that accepts files and metadata, verifies integrity, stores objects in a durable store, indexes metadata for search, and exposes access APIs and a web UI.
- Ingest: Process of receiving artifacts + metadata, validating, and storing them with a generated identifier and checksums.
- Retention & Policies: Rules controlling when and how artifacts are retained, archived to deep storage, or deleted.
- Provenance: Tracking who/what/when for each ingestion action.
- Exports: Ability to produce packaged, verifiable exports of archived content.

---

## Features

- Deterministic object identifiers and content-addressed storage (optional).
- Automatic checksum (SHA256) verification on ingest.
- Metadata support (user-supplied + auto-extracted).
- Optional deduplication to avoid storing identical payloads.
- HTTP/REST API for ingestion, download, search, and export.
- Simple web UI for browsing and management.
- Configurable retention policies and scheduled exports.
- Supports local filesystem and object stores (S3-compatible) as backends.
- Basic authentication and role-based access (expandable).

---

## Quick start (Docker)

Recommended for evaluation and local deployment.

1. Clone the repository:
   git clone https://github.com/framelinks/ZArchive.git
   cd ZArchive

2. Copy example environment:
   cp .env.example .env
   Edit `.env` to configure storage and credentials.

3. Start with Docker Compose:
   docker compose up -d

4. Open the web UI:
   http://localhost:8080
   (Default credentials: check `.env` or docs — change immediately after first login.)

---

## Requirements

- Linux / macOS / Windows host (Linux recommended for production).
- Docker & Docker Compose (recommended) OR
- Go / Node / Python / other stacks depending on the implementation (see repository docs).
- Persistent storage (local mount or S3-compatible store).
- Minimum 2 CPU cores, 4 GB RAM for small deployments; scale as needed.

---

## Configuration

ZArchive is configured via environment variables and a YAML configuration file (config.yaml). Typical options:

- Storage backend:
  - filesystem: path to root archive directory
  - s3: endpoint, bucket, access_key, secret_key, region
- Database / Index:
  - sqlite (for single-node small installs)
  - postgres (recommended for production)
- Server:
  - HTTP_PORT (default 8080)
  - BASE_URL
- Security:
  - ADMIN_USER / ADMIN_PASSWORD (or use OAuth/LDAP)
- Retention:
  - retention.yaml — policy definitions for archival/expiration
- Backups:
  - backup path / schedule

Example snippet (config.yaml):
```yaml
storage:
  type: s3
  s3:
    endpoint: https://s3.example.com
    bucket: zarchive
    region: us-east-1
    access_key: AKIA...
    secret_key: ...
db:
  type: postgres
  host: db.local
  port: 5432
  database: zarchive
  user: zarchive
  password: secret
server:
  port: 8080
  base_url: https://archive.example.org
security:
  admin_user: admin
  admin_password: change_me
```

.env (example) keys:
- ZARCHIVE__STORAGE__TYPE=filesystem
- ZARCHIVE__STORAGE__FILESYSTEM__ROOT=/data/zarchive
- ZARCHIVE__DB__TYPE=sqlite
- ZARCHIVE__SERVER__PORT=8080

---

## Ingesting content

There are two main ingestion patterns:

1. Web UI — drag & drop files, add metadata fields, submit.
2. REST API — programmatic ingestion (suitable for automation).

Example REST ingest (multipart/form-data):
curl -X POST "http://localhost:8080/api/v1/objects" \
  -H "Authorization: Bearer <TOKEN>" \
  -F "file=@/path/to/file.pdf" \
  -F "metadata={\"title\":\"Annual Report 2024\",\"creator\":\"Jane Doe\"};type=application/json"

Response:
- 201 Created with JSON containing object id, checksums, size, and storage location.

---

## Search & retrieval

- Search endpoint: GET /api/v1/search?q=<query>
- Fetch object metadata: GET /api/v1/objects/{id}
- Download payload: GET /api/v1/objects/{id}/download
- Export object(s) (tar/zip + manifest): POST /api/v1/exports

Search supports basic filtering on fields (title, date, creator, tags) and date ranges.

---

## Backups and exports

- Schedule regular backups of the database and metadata index.
- Ensure object store snapshots or backups for deep storage.
- Export manifests include checksum and provenance for verifiability.
- Recommended: weekly full metadata export + daily incremental exports.

---

## Maintenance & monitoring

- Monitor disk/namespace usage, S3 bucket size, and DB growth.
- Set up alerts for failed ingests, failing checksum verifications, or storage errors.
- Rotate admin credentials and API tokens periodically.
- Use read-only snapshots for audit and forensic purposes.

Suggested metrics to collect:
- Ingest rate (objects/day)
- Storage used (bytes)
- Failed ingests
- Export success/failures

---

## Security

- Run behind HTTPS (TLS termination via proxy/load balancer).
- Use strong admin credentials and rotate keys.
- Limit API token scopes and lifetimes.
- Encrypt sensitive environment variables (or use vault solutions).
- Apply firewall rules to database and storage services.

---

## Scalability & deployment notes

- For larger installations, run with:
  - External relational DB (Postgres)
  - Dedicated search/index service (Elasticsearch / OpenSearch)
  - Object storage with lifecycle policies (S3)
  - Multiple API/UI instances behind a load balancer
- Use a queue (RabbitMQ / Redis Streams / SQS) for long-running export and ingest tasks.

---

## Troubleshooting

- If ingest fails with checksum mismatch:
  - Re-upload source, confirm network integrity.
  - Check server logs for the full error trace.
- If search returns incomplete results:
  - Ensure indexer service is running and that recent items have been indexed.
- If storage backend returning permission errors:
  - Verify credentials, bucket/ACL permissions, and endpoint configuration.

---

## Contributing

Contributions are welcome. Please follow these steps:

1. Fork the repository.
2. Create a feature branch: git checkout -b feat/your-feature
3. Make changes and add tests where applicable.
4. Run linters and tests locally.
5. Open a pull request with a clear description and test plan.

See CONTRIBUTING.md for more details (if present in repo).

---

## Roadmap & ideas

- Pluggable ingestion pipelines (virus scanning, OCR, metadata enrichment).
- Advanced retention rules (legal holds, embargoes).
- Pluggable authentication providers (SAML, OIDC).
- WORM (write-once-read-many) enforcement mode for compliance.

---

## License

Include project license details here (e.g., MIT, Apache 2.0). If unsure, add LICENSE file to the repository.

---

## Contact

Maintainer: framelinks
Repository: https://github.com/framelinks/ZArchive

For support, open an issue on the repository or contact the maintainer directly.
