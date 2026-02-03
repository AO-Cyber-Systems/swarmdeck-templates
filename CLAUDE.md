# SwarmDeck Template Authoring Guide

This file provides instructions for AI assistants (Claude, GPT, etc.) and human developers on creating SwarmDeck application templates.

## Template File Location

Templates must be placed in directories matching the pattern configured in SwarmDeck (default: `templates/*/template.yaml`):

```
templates/
├── my-app/
│   ├── template.yaml    # Required: Template definition
│   └── README.md        # Optional: Template documentation
├── another-app/
│   └── template.yaml
```

## Template Structure

Every template must have this structure:

```yaml
apiVersion: swarmdeck/v1
kind: AppTemplate
metadata:
  name: my-app              # Required: Unique identifier (lowercase, alphanumeric, hyphens)
  version: "1.0.0"          # Required: Semantic version
  description: Description  # Required: Brief description
  icon: https://...         # Optional: Icon URL
  tags: ["tag1", "tag2"]    # Optional: Categorization tags
spec:
  variables: []             # Optional: User-configurable variables
  services: []              # Required: At least one service
  configs: {}               # Optional: Docker configs
  volumes: {}               # Optional: Named volumes
  ingress: {}               # Optional: Traefik routing
  healthGates: []           # Optional: Deployment health checks
  rollback: {}              # Optional: Rollback behavior
```

## Variables

Variables allow users to customize deployments without editing the template.

### Variable Definition

```yaml
spec:
  variables:
    - name: database_password      # Required: Variable name (snake_case)
      type: secret                 # Required: string, number, boolean, secret
      required: true               # Optional: Default false
      description: PostgreSQL pwd  # Optional: Help text for users
      default: "default_value"     # Optional: Default value
      validation: "^[a-zA-Z0-9]+$" # Optional: Regex pattern
```

### Variable Types

| Type | Go Type | Usage |
|------|---------|-------|
| `string` | `string` | Text values |
| `number` | `int/float` | Numeric values |
| `boolean` | `bool` | Feature flags |
| `secret` | `string` | Sensitive data (encrypted in UI) |

### Variable References

Use variables in service definitions with `${variable_name}`:

```yaml
services:
  - name: app
    env:
      DB_PASSWORD: "${database_password}"
      REPLICAS: "${replica_count | 3}"    # With default
```

### Built-in Context Variables

These are automatically available:

```yaml
# Organization context
${organization.id}      # UUID
${organization.name}    # Display name
${organization.slug}    # URL-safe slug

# Project context
${project.id}
${project.name}
${project.slug}

# Environment context
${environment.id}
${environment.name}
${environment.type}      # dev, staging, prod
${environment.domain}    # e.g., example.com
${environment.subdomain} # e.g., api

# Secrets (loaded at deploy time)
${secrets.my_secret}
```

## Services

Services define Docker Swarm services to deploy.

### Service Definition

```yaml
spec:
  services:
    - name: api                    # Required: Service name
      image: myapp:latest          # Required: Docker image
      replicas: 3                  # Optional: Number of replicas (default: 1)
      ports:                       # Optional: Exposed ports
        - 8080
        - 9090
      env:                         # Optional: Environment variables
        NODE_ENV: production
        API_KEY: "${api_key}"
      envFrom:                     # Optional: Load from secrets/configs
        - secret: db-credentials
      volumes:                     # Optional: Volume mounts
        - name: data-volume
          target: /app/data
          type: volume
      healthCheck:                 # Recommended: Health check
        path: /health              # HTTP path
        interval: 10s
        timeout: 5s
        retries: 3
      resources:                   # Optional: Resource limits
        cpu: "500m"                # Millicores
        memory: "512Mi"            # Memory limit
      dependsOn:                   # Optional: Start order
        - database
      labels:                      # Optional: Docker labels
        app: myapp
```

### Health Check Types

```yaml
# HTTP health check
healthCheck:
  path: /health
  interval: 10s
  timeout: 5s
  retries: 3

# Command health check
healthCheck:
  command: ["pg_isready", "-U", "postgres"]
  interval: 5s
  timeout: 5s
  retries: 10
```

### Resource Specifications

```yaml
resources:
  cpu: "250m"      # 0.25 CPU cores
  memory: "256Mi"  # 256 MiB RAM

# Common patterns:
# Small service:  cpu: "100m",  memory: "128Mi"
# Medium service: cpu: "500m",  memory: "512Mi"
# Large service:  cpu: "1000m", memory: "1Gi"
# Database:       cpu: "1000m", memory: "2Gi"
```

## Volumes

Named volumes for persistent data:

```yaml
spec:
  volumes:
    db-data:
      driver: local
      labels:
        app: myapp
        component: database

    uploads:
      driver: local
      driver_opts:
        type: nfs
        o: addr=10.0.0.1,rw
        device: ":/exports/uploads"
```

Reference in services:

```yaml
services:
  - name: database
    volumes:
      - name: db-data
        target: /var/lib/postgresql/data
        type: volume
```

## Configs

Docker configs for non-sensitive configuration files:

```yaml
spec:
  configs:
    nginx-config:
      content: |
        server {
          listen 80;
          location / {
            proxy_pass http://app:3000;
          }
        }

    app-settings:
      file: configs/settings.json  # Relative to template directory
```

Reference in services:

```yaml
services:
  - name: nginx
    configs:
      - name: nginx-config
        target: /etc/nginx/conf.d/default.conf
```

## Ingress (Traefik)

Define routing rules for Traefik reverse proxy:

```yaml
spec:
  ingress:
    api:
      path: /api
      service: api
      port: 8080
      description: API endpoints

    web:
      path: /
      service: frontend
      port: 3000
      stripPrefix: false
      description: Web interface
```

## Health Gates

Health gates ensure services are healthy before deployment completes:

```yaml
spec:
  healthGates:
    - name: database-ready
      service: database
      condition: healthy
      timeout: 120s

    - name: api-ready
      service: api
      condition: healthy
      timeout: 60s
```

## Rollback Configuration

Configure automatic rollback on deployment failure:

```yaml
spec:
  rollback:
    trigger: health_gate_failed  # When to rollback
    strategy: instant            # instant or gradual
    preserveLogs: true           # Keep logs for debugging
```

## Complete Example

```yaml
apiVersion: swarmdeck/v1
kind: AppTemplate
metadata:
  name: web-api
  version: "1.0.0"
  description: Web API with PostgreSQL database
  tags: ["api", "database", "web"]
spec:
  variables:
    - name: postgres_password
      type: secret
      required: true
      description: PostgreSQL password
    - name: api_replicas
      type: number
      default: 2
      description: Number of API replicas
    - name: enable_metrics
      type: boolean
      default: true
      description: Enable Prometheus metrics

  services:
    - name: database
      image: postgres:15-alpine
      replicas: 1
      ports: [5432]
      env:
        POSTGRES_PASSWORD: "${postgres_password}"
        POSTGRES_DB: app
      volumes:
        - name: db-data
          target: /var/lib/postgresql/data
          type: volume
      healthCheck:
        command: ["pg_isready", "-U", "postgres"]
        interval: 5s
        timeout: 5s
        retries: 10
      resources:
        cpu: "500m"
        memory: "1Gi"

    - name: api
      image: myorg/api:latest
      replicas: "${api_replicas | 2}"
      ports: [8080]
      env:
        DATABASE_URL: "postgres://postgres:${postgres_password}@database:5432/app"
        ENABLE_METRICS: "${enable_metrics | true}"
      healthCheck:
        path: /health
        interval: 10s
        timeout: 5s
        retries: 3
      dependsOn: [database]
      resources:
        cpu: "250m"
        memory: "512Mi"

  volumes:
    db-data:
      driver: local
      labels:
        app: web-api
        component: database

  ingress:
    api:
      path: /
      service: api
      port: 8080
      description: API Gateway

  healthGates:
    - name: database-ready
      service: database
      condition: healthy
      timeout: 120s
    - name: api-ready
      service: api
      condition: healthy
      timeout: 60s

  rollback:
    trigger: health_gate_failed
    strategy: instant
    preserveLogs: true
```

## Best Practices

### 1. Always Include Health Checks
Every service should have a health check for proper orchestration.

### 2. Use Appropriate Resource Limits
Prevent runaway containers from consuming all resources.

### 3. Document Variables
Always include descriptions for variables to help users.

### 4. Set Sensible Defaults
Provide defaults where reasonable to simplify deployment.

### 5. Use Secrets for Sensitive Data
Never hardcode passwords or API keys.

### 6. Define Dependencies
Use `dependsOn` to ensure proper service startup order.

### 7. Version Templates
Use semantic versioning and update version on changes.

### 8. Test on Docker Swarm
Always test templates on actual Docker Swarm before publishing.

## Validation Checklist

Before submitting a template:

- [ ] `apiVersion: swarmdeck/v1` is set
- [ ] `kind: AppTemplate` is set
- [ ] `metadata.name` is unique and lowercase
- [ ] `metadata.version` follows semver
- [ ] At least one service is defined
- [ ] All services have names and images
- [ ] All services have health checks
- [ ] Required variables are marked `required: true`
- [ ] Sensitive data uses `type: secret`
- [ ] Dependencies are correctly specified
- [ ] Template deploys successfully to Docker Swarm
