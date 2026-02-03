# AOCodex Template

Deploy [AOCodex](https://aocyber.com/products/aocodex) - an AI-powered code analysis, documentation, and knowledge management platform.

## Services Included

| Service | Description | Port |
|---------|-------------|------|
| web | SvelteKit web interface | 3000 |
| api | REST API and webhook handler | 8080 |
| worker | Background analysis workers | - |
| vector-db | PostgreSQL with pgvector for embeddings | 5432 |
| valkey | Caching and job queues | 6379 |
| nats | Event streaming | 4222, 8222 |

## Features

- AI-powered code analysis using Claude
- Automatic documentation generation
- Semantic code search with embeddings
- GitHub integration for repository sync
- Knowledge base management
- Team collaboration features

## Required Variables

| Variable | Type | Description |
|----------|------|-------------|
| `supabase_url` | string | Supabase API URL |
| `supabase_anon_key` | secret | Supabase anonymous key |
| `supabase_service_key` | secret | Supabase service role key |
| `anthropic_api_key` | secret | Anthropic API key for Claude |

## Optional Variables

| Variable | Type | Default | Description |
|----------|------|---------|-------------|
| `openai_api_key` | secret | - | OpenAI API key for embeddings |
| `github_app_id` | string | - | GitHub App ID for repo integration |
| `github_app_private_key` | secret | - | GitHub App private key (PEM) |
| `github_webhook_secret` | secret | - | GitHub webhook secret |
| `max_file_size_mb` | number | `10` | Max file size to analyze |
| `analysis_timeout_seconds` | number | `300` | Analysis job timeout |
| `enable_auto_docs` | boolean | `true` | Auto-generate documentation |
| `web_replicas` | number | `2` | Web frontend replicas |
| `worker_replicas` | number | `2` | Analysis worker replicas |

## Resource Requirements

| Component | CPU | Memory |
|-----------|-----|--------|
| Web (x2) | 0.5 core | 512MB |
| API (x2) | 1 core | 1GB |
| Worker (x2) | 2 cores | 4GB |
| Vector DB | 0.5 core | 1GB |
| Valkey | 0.1 core | 256MB |
| NATS | 0.1 core | 128MB |
| **Total** | **~4.2 cores** | **~6.9GB** |

## Ingress Routes

- `/` - Web interface
- `/api/*` - REST API endpoints

## GitHub Integration

To enable GitHub repository syncing:

### 1. Create a GitHub App

1. Go to GitHub Settings > Developer settings > GitHub Apps
2. Create a new app with these permissions:
   - Repository contents: Read
   - Metadata: Read
   - Webhooks: Read & Write
3. Generate a private key and download it
4. Note the App ID

### 2. Configure Variables

```yaml
github_app_id: "123456"
github_app_private_key: |
  -----BEGIN RSA PRIVATE KEY-----
  ...
  -----END RSA PRIVATE KEY-----
github_webhook_secret: "your-webhook-secret"
```

### 3. Install the App

Install your GitHub App on repositories you want to analyze.

## Embeddings Configuration

AOCodex uses vector embeddings for semantic code search.

### OpenAI Embeddings (Recommended)
Set `openai_api_key` for high-quality embeddings using `text-embedding-3-small`.

### Fallback
Without OpenAI, embeddings are generated using a local model with reduced accuracy.

## Analysis Workers

Workers perform CPU-intensive code analysis:

- Parse source files
- Generate embeddings
- Call Claude for documentation
- Index code for search

Scale `worker_replicas` based on analysis volume.

## Data Storage

### Vector Database
PostgreSQL with pgvector stores:
- Code embeddings for semantic search
- Document chunks for RAG
- Analysis results and metadata

### Redis
Caches:
- API responses
- Session data
- Job queues for workers

## API Integration

### Analyze Code
```bash
curl -X POST https://your-domain/api/analyze \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "repository": "org/repo",
    "path": "src/",
    "options": {"generate_docs": true}
  }'
```

### Search Code
```bash
curl "https://your-domain/api/search?q=authentication+flow" \
  -H "Authorization: Bearer $TOKEN"
```

### Generate Documentation
```bash
curl -X POST https://your-domain/api/docs/generate \
  -H "Authorization: Bearer $TOKEN" \
  -d '{"file_path": "src/auth/login.ts"}'
```

## Supported Languages

AOCodex analyzes:
- TypeScript/JavaScript
- Python
- Go
- Rust
- Java
- C/C++
- Ruby
- PHP
- And more...

## Security

- All API keys stored encrypted
- Vector embeddings don't contain raw code
- GitHub App uses minimal permissions
- Role-based access via Supabase
