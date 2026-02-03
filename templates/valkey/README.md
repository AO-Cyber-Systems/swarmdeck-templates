# Valkey Template

Deploy [Valkey](https://valkey.io) - a high-performance, open-source key-value store. Valkey is a community-driven fork of Redis, fully compatible with Redis clients and protocols.

## Why Valkey?

Valkey was created by the Linux Foundation after Redis changed to a non-open-source license. It maintains full compatibility with Redis while being truly open source (BSD-3-Clause license).

## Services Included

| Service | Description | Port |
|---------|-------------|------|
| valkey | Valkey server | 6379, 16379 (cluster) |

## Features

- Full Redis protocol compatibility
- In-memory data storage with persistence
- Pub/sub messaging
- Lua scripting
- Transactions
- Cluster mode support
- Replication

## Optional Variables

| Variable | Type | Default | Description |
|----------|------|---------|-------------|
| `valkey_password` | secret | - | Authentication password (optional) |
| `maxmemory` | string | `256mb` | Memory limit |
| `maxmemory_policy` | string | `allkeys-lru` | Eviction policy |
| `appendonly` | boolean | `true` | Enable AOF persistence |
| `save_seconds` | number | `60` | RDB snapshot interval |
| `save_changes` | number | `1000` | Changes before snapshot |
| `replicas` | number | `1` | Number of replicas |
| `enable_cluster` | boolean | `false` | Enable cluster mode |

## Eviction Policies

| Policy | Description |
|--------|-------------|
| `noeviction` | Return error when memory limit reached |
| `allkeys-lru` | Evict least recently used keys (recommended) |
| `allkeys-lfu` | Evict least frequently used keys |
| `volatile-lru` | Evict LRU keys with TTL set |
| `volatile-lfu` | Evict LFU keys with TTL set |
| `allkeys-random` | Evict random keys |
| `volatile-random` | Evict random keys with TTL |
| `volatile-ttl` | Evict keys with shortest TTL |

## Resource Requirements

| Configuration | CPU | Memory |
|---------------|-----|--------|
| Minimal | 0.1 core | 128MB |
| Standard | 0.25 core | 512MB |
| Production | 0.5+ core | 1GB+ |

Memory should be at least 2x your `maxmemory` setting to allow for overhead.

## Persistence Options

### Append-Only File (AOF)
- Logs every write operation
- Slower but more durable
- Set `appendonly: true`

### RDB Snapshots
- Point-in-time snapshots
- Faster but potential data loss
- Configured via `save_seconds` and `save_changes`

### Recommended: Both
Use both AOF and RDB for best durability. AOF for crash recovery, RDB for backups.

## Connecting from Applications

### Connection URL
```
valkey://valkey:6379
# With password:
valkey://:password@valkey:6379
```

### Environment Variable Pattern
```yaml
env:
  VALKEY_URL: valkey://valkey:6379
  # Or for Redis-compatible libraries:
  REDIS_URL: redis://valkey:6379
```

### Client Libraries

Valkey is wire-compatible with Redis. Use any Redis client:

**Node.js:**
```javascript
import { createClient } from 'redis';
const client = createClient({ url: 'redis://valkey:6379' });
```

**Python:**
```python
import redis
r = redis.Redis(host='valkey', port=6379)
```

**Go:**
```go
import "github.com/redis/go-redis/v9"
rdb := redis.NewClient(&redis.Options{Addr: "valkey:6379"})
```

## Cluster Mode

For high availability, enable cluster mode with 3+ replicas:

```yaml
replicas: 3
enable_cluster: true
```

Cluster mode requires:
- Minimum 3 nodes
- Port 16379 for cluster bus
- Cluster-aware client configuration

## Use Cases

- **Session storage** - Fast user session management
- **Caching** - Application cache layer
- **Rate limiting** - API request throttling
- **Job queues** - Background task processing (with libraries like BullMQ)
- **Real-time leaderboards** - Sorted sets for rankings
- **Pub/Sub** - Real-time messaging between services

## Security

For production deployments:

1. **Set a password**: Configure `valkey_password`
2. **Network isolation**: Run on internal Docker networks only
3. **No public exposure**: Don't expose port 6379 to the internet
4. **TLS**: Consider TLS for sensitive data (requires custom config)

## Monitoring

Valkey exposes metrics via the `INFO` command:

```bash
valkey-cli INFO
```

Key metrics to monitor:
- `used_memory` / `maxmemory`
- `connected_clients`
- `keyspace_hits` / `keyspace_misses`
- `expired_keys` / `evicted_keys`
