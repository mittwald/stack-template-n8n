# stack-template-n8n

A mittwald [stack template](https://developer.mittwald.de/docs/v2/platform/workloads/containers/) for deploying [n8n](https://n8n.io/) with a PostgreSQL backend.

## Usage

Deploy this template to a mittwald stack using the [mittwald CLI](https://github.com/mittwald/cli):

```shell
mw stack deploy --from-template=mittwald/n8n --stack-id=<STACK_ID>
```

During deployment, you will be prompted for the `N8N_HOST` variable. The `POSTGRES_PASSWORD` and `N8N_ENCRYPTION_KEY` values are generated automatically.

## What's included

- **n8n** workflow automation platform (`docker.n8n.io/n8nio/n8n`)
- **PostgreSQL 18** as the database backend
- Persistent volumes for both n8n data and the database
- HTTPS and production-mode configuration out of the box
