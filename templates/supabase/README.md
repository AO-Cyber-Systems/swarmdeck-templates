# Supabase Self-Hosted Template

Deploy a complete [Supabase](https://supabase.com) backend platform to Docker Swarm.

## Services Included

| Service | Description | Port |
|---------|-------------|------|
| db | PostgreSQL 15 with Supabase extensions | 5432 |
| kong | API Gateway for routing and authentication | 8000, 8443 |
| auth | GoTrue authentication service | 9999 |
| rest | PostgREST for instant REST API | 3000 |
| realtime | WebSocket subscriptions and Postgres changes | 4000 |
| storage | File storage with S3-compatible API | 5000 |
| imgproxy | Image transformation service | 5001 |
| meta | Database management API | 8080 |
| studio | Web-based admin dashboard | 3000 |

## Required Variables

| Variable | Type | Description |
|----------|------|-------------|
| `postgres_password` | secret | PostgreSQL superuser password |
| `jwt_secret` | secret | JWT signing secret (minimum 32 characters) |
| `anon_key` | secret | Anonymous role JWT token |
| `service_role_key` | secret | Service role JWT token |
| `dashboard_password` | secret | Studio dashboard password |

## Optional Variables

| Variable | Type | Default | Description |
|----------|------|---------|-------------|
| `dashboard_username` | string | `supabase` | Studio login username |
| `smtp_host` | string | - | SMTP server for auth emails |
| `smtp_port` | number | `587` | SMTP port |
| `smtp_user` | string | - | SMTP username |
| `smtp_password` | secret | - | SMTP password |
| `smtp_sender` | string | `noreply@example.com` | Email sender address |
| `site_url` | string | `http://localhost:3000` | Your app URL for auth redirects |
| `enable_signup` | boolean | `true` | Allow new user registration |
| `jwt_expiry` | number | `3600` | JWT token expiry in seconds |
| `file_size_limit` | string | `50MiB` | Max file upload size |

## Generating JWT Tokens

You need to generate the `anon_key` and `service_role_key` JWT tokens using your `jwt_secret`.

### Using the Supabase JWT Generator

Visit [supabase.com/docs/guides/self-hosting#api-keys](https://supabase.com/docs/guides/self-hosting#api-keys) for the online generator.

### Using Node.js

```javascript
const jwt = require('jsonwebtoken');

const JWT_SECRET = 'your-super-secret-jwt-token-with-at-least-32-characters';

// Anon key - for public access
const anonKey = jwt.sign(
  { role: 'anon', iss: 'supabase', iat: Math.floor(Date.now() / 1000), exp: Math.floor(Date.now() / 1000) + (10 * 365 * 24 * 60 * 60) },
  JWT_SECRET
);

// Service role key - for admin access
const serviceRoleKey = jwt.sign(
  { role: 'service_role', iss: 'supabase', iat: Math.floor(Date.now() / 1000), exp: Math.floor(Date.now() / 1000) + (10 * 365 * 24 * 60 * 60) },
  JWT_SECRET
);

console.log('Anon Key:', anonKey);
console.log('Service Role Key:', serviceRoleKey);
```

## Resource Requirements

Minimum recommended resources:

| Component | CPU | Memory |
|-----------|-----|--------|
| Database | 1 core | 2GB |
| Kong | 0.5 core | 512MB |
| Auth | 0.25 core | 256MB |
| REST | 0.25 core | 256MB |
| Realtime | 0.25 core | 512MB |
| Storage | 0.25 core | 256MB |
| Studio | 0.5 core | 512MB |
| **Total** | **~3 cores** | **~4.5GB** |

## Ingress Routes

After deployment with Traefik:

- **API Gateway**: `https://your-domain/` - All Supabase APIs
- **Studio Dashboard**: `https://your-domain/studio` - Admin interface

## Post-Deployment

1. Access Studio at your configured domain
2. Login with `dashboard_username` and `dashboard_password`
3. Configure your database schema
4. Set up Storage buckets
5. Configure Auth providers (OAuth, email, etc.)

## Notes

- The database volume (`db-data`) persists PostgreSQL data
- The storage volume (`storage-data`) persists uploaded files
- For production, configure SMTP for auth emails
- Disable signup (`enable_signup: false`) for private instances
