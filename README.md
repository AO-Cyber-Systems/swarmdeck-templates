# SwarmDeck Templates

Official application templates for [SwarmDeck](https://github.com/ao-cyber-systems/swarmdeck) - Deploy containerized applications to Docker Swarm with ease.

## Overview

This repository contains curated application templates that can be automatically synced to your SwarmDeck instance. Each template defines a complete multi-service application stack ready for Docker Swarm deployment.

## Available Templates

| Template | Description | Services |
|----------|-------------|----------|
| [Supabase](templates/supabase/) | Self-hosted Firebase alternative with PostgreSQL, Auth, REST API, Realtime, and Storage | 9 services |
| [Valkey](templates/valkey/) | High-performance key-value store (Redis-compatible fork) | 1 service |
| [AOCyberWeb](templates/aocyberweb/) | AO Cyber Systems web hub application | 3 services |
| [AOSentry](templates/aosentry/) | Security monitoring and threat detection platform | 6 services |
| [AOCodex](templates/aocodex/) | AI-powered code analysis and documentation platform | 6 services |

## Using Templates with SwarmDeck

### Adding This Repository as a Template Source

1. Navigate to **Settings > Template Sources** in SwarmDeck
2. Click **Add Source**
3. Enter the repository details:
   - **Name**: `AO Cyber Systems Official Templates`
   - **GitHub URL**: `https://github.com/ao-cyber-systems/swarmdeck-templates`
   - **Branch**: `main`
   - **Path Pattern**: `templates/*/template.yaml`
4. Click **Create** and then **Sync Now**

### Deploying a Template

1. Go to **Templates** in SwarmDeck
2. Select a synced template
3. Click **Deploy to Environment**
4. Configure variables and secrets
5. Start the deployment

## Template Format

Templates use the SwarmDeck YAML format with the following structure:

```yaml
apiVersion: swarmdeck/v1
kind: AppTemplate
metadata:
  name: my-app
  version: "1.0.0"
  description: My application description
  icon: https://example.com/icon.png  # Optional
  tags: ["web", "api"]                 # Optional
spec:
  variables: []    # User-configurable variables
  services: []     # Docker services to deploy
  configs: {}      # Docker configs (optional)
  volumes: {}      # Named volumes (optional)
  ingress: {}      # Traefik routing rules (optional)
  healthGates: []  # Deployment health checks (optional)
  rollback: {}     # Rollback configuration (optional)
```

See [CLAUDE.md](CLAUDE.md) for detailed template authoring instructions.

## Template Variables

Variables allow users to customize deployments. Types supported:

| Type | Description | Example |
|------|-------------|---------|
| `string` | Text value | Domain name, username |
| `number` | Numeric value | Port, replica count |
| `boolean` | True/false | Enable feature flags |
| `secret` | Sensitive value | Passwords, API keys |

Variable reference syntax in templates:
- `${variable_name}` - Simple reference
- `${variable_name | default}` - With default value

## Built-in Context Variables

Templates have access to SwarmDeck context:

| Variable | Description |
|----------|-------------|
| `${organization.id}` | Organization UUID |
| `${organization.name}` | Organization name |
| `${organization.slug}` | Organization slug |
| `${project.id}` | Project UUID |
| `${project.name}` | Project name |
| `${project.slug}` | Project slug |
| `${environment.id}` | Environment UUID |
| `${environment.name}` | Environment name |
| `${environment.type}` | `dev`, `staging`, or `prod` |
| `${environment.domain}` | Environment domain |
| `${environment.subdomain}` | Environment subdomain |

## Contributing

We welcome contributions! To add a new template:

1. Fork this repository
2. Create a new directory under `templates/`
3. Add a `template.yaml` following our format
4. Include a `README.md` describing the template
5. Submit a pull request

### Template Guidelines

- Use semantic versioning for template versions
- Include health checks for all services
- Document all required variables
- Provide sensible defaults where possible
- Test templates on Docker Swarm before submitting

## License

MIT License - See [LICENSE](LICENSE) for details.

## Support

- [SwarmDeck Documentation](https://github.com/ao-cyber-systems/swarmdeck)
- [Issue Tracker](https://github.com/ao-cyber-systems/swarmdeck-templates/issues)
- [AO Cyber Systems](https://aocyber.com)
