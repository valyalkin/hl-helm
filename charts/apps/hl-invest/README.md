# hl-invest

![Version: 0.5.15](https://img.shields.io/badge/Version-0.5.15-informational?style=flat-square) ![Type: application](https://img.shields.io/badge/Type-application-informational?style=flat-square) ![AppVersion: 2-05c4332](https://img.shields.io/badge/AppVersion-2--05c4332-informational?style=flat-square)

HL Invest, decision support for long-term investing — Next.js web app at /, Kotlin/Spring API at /api on invest.valyalkin.com (private), and a daily worker CronJob.

## Requirements

| Repository | Name | Version |
|------------|------|---------|
| file://../../library/hl-common | hl-common | ~0.1.0 |

## Values

| Key | Type | Default | Description |
|-----|------|---------|-------------|
| backend.dependencies | object | `{"postgres":{"credentials":{"keys":{"password":"SPRING_DATASOURCE_PASSWORD","username":"SPRING_DATASOURCE_USERNAME"},"vaultPath":"apps/hl-invest/postgres"},"host":"postgres-rw.postgres.svc.cluster.local","port":5432}}` | OPTIONAL: Postgres, by address; credentials generated into Vault by bootstrap/install.sh |
| backend.ingress.enabled | bool | `true` | OPTIONAL: expose over HTTPS through Traefik |
| backend.ingress.host | string | `"invest.valyalkin.com"` | REQUIRED when enabled: hostname, shared with `frontend`. Served with Traefik's default certificate (the shared *.valyalkin.com wildcard from infrastructure/ingress-tls) |
| backend.ingress.path | string | `"/api"` | OPTIONAL: path prefix, not stripped; the backend serves under /api |
| backend.service | object | `{"ports":[{"name":"http","port":80,"targetPort":8080}]}` | REQUIRED: port 80 in the cluster, the container's port as targetPort |
| backend.workload.env | list | `[{"name":"SPRING_DATASOURCE_URL","value":"jdbc:postgresql://postgres-rw.postgres.svc.cluster.local:5432/hl_invest"},{"name":"INVEST_AUTH_ISSUER","value":"https://hl-invest.ca.auth0.com/"},{"name":"INVEST_AUTH_AUDIENCE","value":"https://hl-invest-api"},{"name":"INVEST_AUTH_JWKSETURI","value":"https://hl-invest.ca.auth0.com/.well-known/jwks.json"},{"name":"INVEST_AUTH_CLAIMSNAMESPACE","value":"https://hl-invest/"},{"name":"LOGGING_LEVEL_ROOT","value":"INFO"},{"name":"SPRINGDOC_API_DOCS_ENABLED","value":"false"},{"name":"SPRINGDOC_SWAGGER_UI_ENABLED","value":"false"}]` | OPTIONAL: plain environment variables (never secrets) |
| backend.workload.image.digest | string | `"sha256:68a6e446b47822bc06b83b1973406afd99fd7d498ff975caeb16e87367e48592"` | REQUIRED: digest of that tag; updated by scripts/bump-image.py on every release |
| backend.workload.image.name | string | `"hl-invest-backend"` | REQUIRED: image name in ghcr.io/valyalkin. Set by the release workflow from homelab.yaml |
| backend.workload.image.tag | string | `"14-aff8f00"` | REQUIRED: version tag; updated by scripts/bump-image.py on every release |
| backend.workload.probes | object | `{"liveness":{"httpGet":{"path":"/healthz","port":"http"},"periodSeconds":10},"readiness":{"httpGet":{"path":"/readyz","port":"http"},"periodSeconds":5},"startup":{"failureThreshold":60,"httpGet":{"path":"/healthz","port":"http"},"periodSeconds":2}}` | OPTIONAL: HTTP probes. Startup allows 2 minutes for the JVM and Flyway |
| backend.workload.resources | object | `{"limits":{"memory":"512Mi"}}` | REQUIRED: memory limit. The JVM uses up to 75% of it (-XX:MaxRAMPercentage=75) |
| backend.workload.tmpDirs | list | `["/tmp"]` | OPTIONAL: writable directories (the root filesystem is read-only) |
| frontend.ingress.enabled | bool | `true` | OPTIONAL: expose over HTTPS through Traefik |
| frontend.ingress.host | string | `"invest.valyalkin.com"` | REQUIRED when enabled: hostname, shared with `backend`. Served with Traefik's default certificate (the shared *.valyalkin.com wildcard) |
| frontend.ingress.path | string | `"/"` | OPTIONAL: path prefix; everything not under /api |
| frontend.secrets | object | `{"auth0":{"keys":{"auth0_client_secret":"AUTH0_CLIENT_SECRET","auth0_secret":"AUTH0_SECRET"},"vaultPath":"apps/hl-invest/frontend"}}` | OPTIONAL: Vault secrets. The user writes the values; the chart only names the paths |
| frontend.service | object | `{"ports":[{"name":"http","port":80,"targetPort":8080}]}` | REQUIRED: port 80 in the cluster, the container's port as targetPort |
| frontend.workload.env | list | `[{"name":"APP_BASE_URL","value":"https://invest.valyalkin.com"},{"name":"API_BASE_URL","value":"http://hl-invest-backend"},{"name":"API_TIMEOUT_MS","value":"5000"},{"name":"AUTH0_DOMAIN","value":"hl-invest.ca.auth0.com"},{"name":"AUTH0_CLIENT_ID","value":"cmrlA0mUV59CFloCP4v0sZjF5InhJEY8"},{"name":"AUTH0_AUDIENCE","value":"https://hl-invest-api"}]` | OPTIONAL: plain environment variables (never secrets) |
| frontend.workload.image.digest | string | `"sha256:285405e8b1e3ccd4ed87b8048a1beb78c0ed2197daba258119e02bccb9a82cc2"` | REQUIRED: digest of that tag; updated by scripts/bump-image.py on every release |
| frontend.workload.image.name | string | `"hl-invest-frontend"` | REQUIRED: image name in ghcr.io/valyalkin. Set by the release workflow from homelab.yaml |
| frontend.workload.image.tag | string | `"11-fcb7c17"` | REQUIRED: version tag; updated by scripts/bump-image.py on every release |
| frontend.workload.probes | object | `{"liveness":{"httpGet":{"path":"/healthz","port":"http"},"periodSeconds":10},"readiness":{"httpGet":{"path":"/readyz","port":"http"},"periodSeconds":5},"startup":{"failureThreshold":30,"httpGet":{"path":"/healthz","port":"http"},"periodSeconds":2}}` | OPTIONAL: HTTP probes |
| frontend.workload.resources | object | `{"limits":{"memory":"256Mi"}}` | REQUIRED: memory limit for the Next.js standalone server |
| frontend.workload.tmpDirs | list | `["/tmp","/app/.next/cache"]` | OPTIONAL: writable directories (the root filesystem is read-only) |
| worker.dependencies | object | `{"postgres":{"credentials":{"keys":{"password":"DATABASE_PASSWORD","username":"DATABASE_USERNAME"},"rolloutRestart":false,"vaultPath":"apps/hl-invest/postgres"},"host":"postgres-rw.postgres.svc.cluster.local","port":5432}}` | OPTIONAL: Postgres, by address; credentials generated into Vault by bootstrap/install.sh |
| worker.jobs | list | `[{"activeDeadlineSeconds":3600,"name":"heartbeat","resources":{"limits":{"memory":"256Mi"}},"schedule":"0 6 * * *"},{"activeDeadlineSeconds":3600,"name":"universe-refresh","resources":{"limits":{"memory":"512Mi"}},"schedule":"0 2 * * 0"},{"activeDeadlineSeconds":7200,"name":"fundamentals-refresh","resources":{"limits":{"memory":"768Mi"}},"schedule":"0 4 * * 0"},{"activeDeadlineSeconds":7200,"name":"prices-daily","resources":{"limits":{"memory":"768Mi"}},"schedule":"30 1 * * 2-6"},{"activeDeadlineSeconds":900,"name":"fx-daily","resources":{"limits":{"memory":"256Mi"}},"schedule":"0 17 * * 1-5"}]` | REQUIRED: one CronJob `hl-invest-worker-<name>` per entry, running `run <name>`. Each name must be a row in the `jobs` table; activeDeadlineSeconds equals that job's max_duration (1 h). Changing a schedule's interval also needs a backend migration of `jobs.stale_after` (2 x interval) |
| worker.secrets | object | `{"sec":{"keys":{"eodhd_api_token":"EODHD_API_TOKEN","sec_user_agent":"SEC_USER_AGENT"},"rolloutRestart":false,"vaultPath":"apps/hl-invest/worker"}}` | OPTIONAL: Vault secrets. The operator writes the value once at kv/apps/hl-invest/worker; never committed |
| worker.service | object | `{"ports":[{"name":"unused","port":8080}]}` | REQUIRED by hl-common.podSpec: a declared port. Nothing listens on it, and no Service is created |
| worker.timeZone | string | `"Etc/UTC"` | OPTIONAL: zone the schedules are read in |
| worker.workload.env | list | `[{"name":"DATABASE_HOST","value":"postgres-rw.postgres.svc.cluster.local"},{"name":"DATABASE_PORT","value":"5432"},{"name":"DATABASE_NAME","value":"hl_invest"},{"name":"LOG_LEVEL","value":"INFO"},{"name":"EDGAR_MODE","value":"live"},{"name":"EODHD_MODE","value":"live"},{"name":"FX_MODE","value":"live"},{"name":"EODHD_DAILY_CALL_BUDGET","value":"9000"}]` | OPTIONAL: plain environment variables (never secrets). WORKER_VERSION is added by the template |
| worker.workload.image.digest | string | `"sha256:1e8ce378d70154d9dcc39ae04030dd34c2130941d0c0061a6a4b687b95926340"` | REQUIRED: digest of that tag; updated by scripts/bump-image.py on every release |
| worker.workload.image.name | string | `"hl-invest-worker"` | REQUIRED: image name in ghcr.io/valyalkin. Set by the release workflow from homelab.yaml |
| worker.workload.image.tag | string | `"38-790fef0"` | REQUIRED: version tag; updated by scripts/bump-image.py on every release. Also WORKER_VERSION |
| worker.workload.probes | object | `{"liveness":{"exec":{"command":["true"]}},"readiness":{"exec":{"command":["true"]}}}` | OPTIONAL: probes. The worker serves no HTTP, so they only report that the process exists |
| worker.workload.tmpDirs | list | `["/tmp"]` | OPTIONAL: writable directories (the root filesystem is read-only). Memory is set per job |

----------------------------------------------
Autogenerated from chart metadata using [helm-docs v1.14.2](https://github.com/norwoodj/helm-docs/releases/v1.14.2)
