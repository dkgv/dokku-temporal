# dokku-temporal

A Dokku plugin for managing Temporal workflow platform services. Automatically handles database connectivity, schema setup, and provides both Temporal server and Web UI.

## Prerequisites

```bash
# Install database plugin (choose one)
dokku plugin:install https://github.com/dokku/dokku-postgres.git postgres
dokku plugin:install https://github.com/dokku/dokku-mysql.git mysql
```

## Installation

```bash
dokku plugin:install https://github.com/dkgv/dokku-temporal.git temporal
```

## Uninstallation

Before uninstalling the plugin, destroy all Temporal services:

```bash
# List all services
dokku temporal:list

# Destroy each service
dokku temporal:destroy <service> --force

# Then uninstall the plugin
dokku plugin:uninstall temporal
```

## Quick Start

```bash
# Create and start service
dokku temporal:create my-temporal
dokku temporal:start my-temporal

# Create namespaces (optional)
dokku temporal:namespace:create my-temporal production --retention=90d

# Link to app
dokku temporal:link my-temporal my-app --namespace=production

# Access
dokku temporal:info my-temporal              # prints the SSH tunnel command for the UI (localhost:8080)
dokku temporal:cli my-temporal workflow list  # Temporal CLI, no tunnel needed
```

## Commands

```
create <service> [db-type] [--db-service=existing_service]       Create Temporal service (postgres/mysql) or use existing database
start <service>                 Start service (server + Web UI)
stop <service>                  Stop service
restart <service>               Restart service
upgrade <service> [--version=<version>]                        Upgrade Temporal to latest or specific version
info <service>                  Show service information
config:get <service> <key>      Read a service setting
config:set <service> <log-max-size|log-max-file> <value>      Set Docker log rotation (default 50m x 3; applies on restart)
cli <service> [args...]         Run the Temporal CLI in the server container (also via ssh dokku@<host> temporal:cli ...)
list                            List all services
link <service> <app> [--namespace=<name>]                      Link service to app (sets TEMPORAL_ADDRESS, TEMPORAL_NAMESPACE)
unlink <service> <app>          Unlink service from app
namespace:create <service> <name> [--retention=60d]            Create namespace (default: 60d retention)
namespace:list <service>        List all namespaces
namespace:delete <service> <name> [--force]                    Delete namespace
logs <service> [--db]           Show logs (add --db for database logs)
destroy <service> [--force]     Destroy service
```

## Security

Temporal has no auth, so the server (7233) and Web UI (8080) bind to `127.0.0.1` only (`TEMPORAL_BIND_ADDRESS`). Linked apps connect over `temporal-network`, not host ports. Docker-published ports bypass ufw, so never bind `0.0.0.0`.

```bash
ssh -N -L 8080:localhost:8080 -L 7233:localhost:7233 root@<host>   # UI + gRPC via tunnel (printed by start/info)
ssh dokku@<host> temporal:cli <service> workflow list              # CLI without a tunnel
```

## Troubleshooting

**Service won't start:**
```bash
dokku postgres:info my-temporal  # Check database
dokku temporal:logs my-temporal  # Check Temporal logs
```

**UI shows "Internal Error":**
```bash
dokku temporal:info my-temporal     # check the printed tunnel is running
dokku temporal:restart my-temporal  # then restart if needed
```

**Enable debug output:**
```bash
# Get detailed debugging information for troubleshooting
DOKKU_TRACE=1 dokku temporal:start my-temporal
DOKKU_TRACE=1 dokku temporal:create my-temporal
```

**Database issues:** Plugin auto-handles connectivity, IP resolution, and container startup.

## Examples

```bash
# Using existing database
dokku postgres:create my-existing-db
dokku temporal:create my-temporal postgres --db-service=my-existing-db

# Upgrade to specific version
dokku temporal:upgrade prod-temporal --version=1.22.0
```

## Architecture

- **Database:** PostgreSQL/MySQL container (via Dokku plugins) - can use existing database services
- **Server:** Temporal server with auto-setup (`temporalio/auto-setup`)
- **UI:** Web interface (`temporalio/ui`)
- **Networking:** Apps reach the server by container name on `temporal-network`

Environment variables set on linked apps:
```
TEMPORAL_ADDRESS=temporal-server-<service>:7233
TEMPORAL_NAMESPACE=default  # or custom namespace via --namespace flag
```