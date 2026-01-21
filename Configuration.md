# Configuration

## Environment Variables

| Variable | Description | Default |
|----------|-------------|---------|
| `PORT` | Server port | `8080` |
| `DATA_DIR` | SQLite database directory | `./data` |
| `STALE_ENCRYPTION_KEY` | Key for encrypting API tokens | Built-in default |

### Security Note

API tokens are encrypted using AES-256-GCM before storing in the database. For production deployments, always set a strong `STALE_ENCRYPTION_KEY`.

## Adding Sources

Sources are connections to your GitHub or GitLab organizations.

### Via UI

1. Navigate to **Sources** page
2. Click **Add Source**
3. Fill in the form:
   - **Name**: Display name for the source
   - **Type**: GitHub or GitLab
   - **Token**: Personal access token with repo read permissions
   - **Organization**: Organization/group name to scan
   - **URL** (GitLab only): Self-hosted GitLab URL
   - **Repositories** (optional): Comma-separated list to scan specific repos

### Via API

```bash
curl -X POST http://localhost:8080/api/v1/sources \
  -H "Content-Type: application/json" \
  -d '{
    "name": "My GitHub Org",
    "type": "github",
    "token": "ghp_xxxxxxxxxxxx",
    "organization": "my-org"
  }'
```

## Token Permissions

### GitHub

Create a Personal Access Token with these scopes:
- `repo` (for private repositories)
- `public_repo` (for public repositories only)

### GitLab

Create a Personal Access Token with these scopes:
- `read_api`
- `read_repository`

## Scheduled Scans

Configure automatic scanning in the **Settings** page.

### Preset Schedules

| Option | Cron Expression | Description |
|--------|-----------------|-------------|
| Daily at 9 AM | `0 9 * * *` | Every day at 9:00 AM |
| Every 6 hours | `0 */6 * * *` | At minute 0 every 6 hours |
| Weekly on Monday | `0 9 * * 1` | Every Monday at 9:00 AM |
| Custom | User-defined | Any valid cron expression |

### Cron Expression Format

```
┌───────────── minute (0 - 59)
│ ┌───────────── hour (0 - 23)
│ │ ┌───────────── day of month (1 - 31)
│ │ │ ┌───────────── month (1 - 12)
│ │ │ │ ┌───────────── day of week (0 - 6) (Sunday = 0)
│ │ │ │ │
* * * * *
```

## Ignore List

You can exclude specific packages from tracking:

1. Go to **Dashboard** or **Dependencies** page
2. Find the dependency you want to ignore
3. Click the **Ignore** button
4. The package will be hidden from all views

To restore ignored packages:
1. Go to **Dashboard**
2. Use the status filter to show "Ignored"
3. Click **Restore** on packages you want to track again