# db-shop

<!-- docs:deployment:194d9461 -->
## Deployment

A deployment should start from a tagged and tested revision.

- Back up persistent data before a schema change.
- Keep the previous artifact available for rollback.
- Roll out to one instance first and watch the error rate.
<!-- /docs:deployment:194d9461 -->

<!-- docs:configuration:9e02bb4b -->
## Configuration

Most settings for db-shop have sensible defaults, but deployments usually override a few of them.

- Use different configuration per environment.
- Log the effective configuration at startup without printing secrets.
<!-- /docs:configuration:9e02bb4b -->
