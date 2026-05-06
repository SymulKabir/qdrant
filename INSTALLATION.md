#### Pull Qdrant image
```bash
docker pull qdrant/qdrant
```

#### Option 1: Docker Compose (better for projects)
Create `docker-compose.yml`:

```bash
services:
  qdrant:
    image: qdrant/qdrant:latest
    ports:
      - "6333:6333"
      - "6334:6334"
    volumes:
      - /var/lib/qdrant:/qdrant/storage
```

Run:

```bash
docker compose up -d
```

#### Verify it is working
Open Browser:
```
http://localhost:6333
```

Or check health:

```bash
curl http://localhost:6333/health
```
