# AOCyberWeb Template

Deploy the [AO Cyber Systems](https://aocyber.com) Web Hub - the central portal for AO Cyber products and services.

## Services Included

| Service | Description | Port |
|---------|-------------|------|
| web | SvelteKit frontend application | 3000 |
| api | Go backend API service | 8080 |
| valkey | Session and caching layer | 6379 |

## Required Variables

| Variable | Type | Description |
|----------|------|-------------|
| `supabase_url` | string | Supabase API URL (e.g., `https://your-project.supabase.co`) |
| `supabase_anon_key` | secret | Supabase anonymous API key |
| `supabase_service_key` | secret | Supabase service role key |

## Optional Variables

| Variable | Type | Default | Description |
|----------|------|---------|-------------|
| `site_url` | string | `https://aocyber.com` | Public URL of the hub |
| `enable_analytics` | boolean | `true` | Enable usage analytics |
| `contact_email` | string | `contact@aocyber.com` | Contact email |
| `web_replicas` | number | `2` | Frontend replicas |
| `api_replicas` | number | `2` | Backend API replicas |

## Prerequisites

- Supabase instance (can use the Supabase template in this repo)
- DNS configured for your domain
- TLS certificates (managed by Traefik)

## Resource Requirements

| Component | CPU | Memory |
|-----------|-----|--------|
| Web (x2) | 0.5 core | 512MB |
| API (x2) | 0.5 core | 512MB |
| Valkey | 0.1 core | 128MB |
| **Total** | **~1.1 cores** | **~1.2GB** |

## Ingress Routes

- `/` - Web frontend
- `/api/*` - Backend API

## Integration with Other Products

AOCyberWeb serves as the central hub connecting:

- **AOSentry** - Security monitoring dashboard
- **AOCodex** - Code analysis platform
- **User management** via Supabase Auth
- **Product licensing** and subscriptions

## Environment-Specific Configuration

The template uses SwarmDeck context variables:

- `${environment.type}` - Automatically sets `dev`, `staging`, or `production`
- `${organization.name}` - Your organization name
- `${project.name}` - Project identifier
