# AOSentry Template

Deploy [AOSentry](https://aocyber.com/products/aosentry) - a security monitoring and threat detection platform for cloud infrastructure.

## Services Included

| Service | Description | Port |
|---------|-------------|------|
| dashboard | SvelteKit security dashboard | 3000 |
| api | REST API for security data | 8080 |
| collector | Event ingestion service | 8081, 514 (syslog) |
| analyzer | Threat detection and ML analysis | 8082 |
| valkey | Caching and session storage | 6379 |
| nats | Event streaming and messaging | 4222, 8222 |

## Features

- Real-time security event monitoring
- Machine learning threat detection
- Syslog ingestion (RFC 5424)
- Webhook integrations (Slack, email)
- Configurable retention policies
- Role-based access control via Supabase

## Required Variables

| Variable | Type | Description |
|----------|------|-------------|
| `supabase_url` | string | Supabase API URL |
| `supabase_service_key` | secret | Supabase service role key |
| `encryption_key` | secret | AES-256 key for data encryption (64 hex chars) |
| `webhook_secret` | secret | Secret for webhook validation |

## Optional Variables

| Variable | Type | Default | Description |
|----------|------|---------|-------------|
| `alert_email` | string | - | Email for critical alerts |
| `slack_webhook_url` | string | - | Slack webhook for notifications |
| `retention_days` | number | `90` | Event retention period |
| `collector_replicas` | number | `2` | Collector service replicas |
| `analyzer_replicas` | number | `2` | Analyzer service replicas |
| `enable_ml_detection` | boolean | `true` | Enable ML threat detection |

## Generating Encryption Key

```bash
# Generate a 32-byte (256-bit) key as hex
openssl rand -hex 32
```

## Resource Requirements

| Component | CPU | Memory |
|-----------|-----|--------|
| Dashboard (x2) | 0.5 core | 512MB |
| API (x2) | 1 core | 1GB |
| Collector (x2) | 0.5 core | 512MB |
| Analyzer (x2) | 1 core | 2GB |
| Valkey | 0.1 core | 256MB |
| NATS | 0.1 core | 128MB |
| **Total** | **~3.2 cores** | **~4.4GB** |

## Ingress Routes

- `/` - Security dashboard
- `/api/*` - REST API endpoints
- `/collect/*` - Event collection webhooks

## Event Sources

AOSentry can collect security events from:

### Syslog (Port 514)
Configure your devices to send syslog to the collector service:
```
*.* @your-aosentry-domain:514
```

### HTTP Webhooks
POST events to `/collect/webhook`:
```bash
curl -X POST https://your-domain/collect/webhook \
  -H "Content-Type: application/json" \
  -H "X-Webhook-Secret: your-secret" \
  -d '{"event_type": "security_alert", "data": {...}}'
```

### Supported Integrations
- AWS CloudTrail
- Azure Activity Logs
- GitHub Security Advisories
- Docker Swarm Events
- Custom applications

## Alert Channels

### Email Alerts
Set `alert_email` to receive critical security alerts via email.

### Slack Integration
Set `slack_webhook_url` to receive alerts in a Slack channel:
1. Create a Slack app with incoming webhooks
2. Copy the webhook URL
3. Configure in the template

## Machine Learning Detection

When `enable_ml_detection` is enabled, the analyzer service uses:

- Anomaly detection for unusual access patterns
- Behavioral analysis for user activity
- Known attack signature matching
- Network traffic analysis

ML models are updated automatically from the AOSentry model registry.

## Data Retention

Events are retained based on `retention_days`. After expiration:

- Raw events are deleted
- Aggregated metrics are preserved
- Alert history remains for audit compliance

## Security Considerations

- All sensitive data is encrypted at rest using `encryption_key`
- Inter-service communication uses internal Docker networks
- API authentication via Supabase JWT tokens
- Webhook validation prevents spoofed events
