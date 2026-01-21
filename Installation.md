# Installation

## Docker (Recommended)

The easiest way to run stale is with Docker:

```bash
docker run -d \
  -p 8080:8080 \
  -v stale-data:/data \
  jiin724/stale:latest
```

Open http://localhost:8080 to access the dashboard.

### With Custom Encryption Key

For production deployments, set a custom encryption key for API token storage:

```bash
docker run -d \
  -p 8080:8080 \
  -v stale-data:/data \
  -e STALE_ENCRYPTION_KEY="your-secure-random-key-here" \
  jiin724/stale:latest
```

### Docker Compose

```yaml
version: '3.8'
services:
  stale:
    image: jiin724/stale:latest
    ports:
      - "8080:8080"
    volumes:
      - stale-data:/data
    environment:
      - STALE_ENCRYPTION_KEY=your-secure-random-key-here
    restart: unless-stopped

volumes:
  stale-data:
```

## Building from Source

### Prerequisites

- Go 1.21+
- Node.js 18+
- pnpm

### Build Steps

```bash
# Clone the repository
git clone https://github.com/jiin/stale.git
cd stale

# Build backend
go build -o stale ./cmd/server

# Build frontend
cd ui
pnpm install
pnpm build
cd ..

# Run
./stale
```

The server will start on port 8080 by default.

## Building Docker Image

```bash
# Build image
docker build --no-cache -t stale:latest .

# Run locally built image
docker run -d -p 8080:8080 -v stale-data:/data stale:latest
```