# MVP Architecture

## Overview
Simplified architecture focusing on core requirements with minimal complexity. This MVP serves as the foundation that can evolve into the full architecture.

## Technology Stack

### Core Components
```
Frontend:       React SPA
Backend:        Node.js API (Monolithic initially)
Database:       PostgreSQL (primary data)
Search:         Elasticsearch (full-text search)
Cache:          Redis
Queue:          Redis + Bull
AI:             OpenAI/Claude API
Monitoring:     Cloud Monitoring/CloudWatch
```

## Simplified Architecture

```
        [CDN/Load Balancer]
                |
        [Node.js API Server]
        /       |       \
PostgreSQL   Redis   Elasticsearch
                |
        [Background Workers]
                |
        [External AI API]
```

## Key Simplifications

### 1. Database Strategy
- **PostgreSQL only** for primary data (documents, organizations, users)
- **Elasticsearch** for search (synchronized via background jobs)
- **No vector database initially** (add when semantic search proven necessary)

### 2. Microservices → Monolith First
- Single Node.js application handling all business logic
- Clear module boundaries for future extraction
- Shared database, avoiding distributed transactions

### 3. AI Processing
- External AI APIs (OpenAI/Claude) instead of self-hosted models
- Simple prompt engineering instead of fine-tuning
- Basic caching of AI responses

### 4. Search Implementation
- Elasticsearch for full-text search only
- PostgreSQL relationships for filtering
- Simple BM25 scoring (no hybrid ranking initially)

### 5. Monitoring
- Application logs to centralized logging
- Basic metrics (response time, error rate)
- Simple alerting rules

## Data Flow

### Document Ingestion
```
Daily Cron → Crawler → PostgreSQL → Background Job → Elasticsearch
```

### Search Request
```
User → API → Elasticsearch Query → PostgreSQL Join → Response
```

### AI Report Generation
```
User Request → Queue → Worker → AI API → Cache → Response
```

## Infrastructure

### GCP Deployment
```yaml
Components:
  - Cloud Run: API servers (auto-scaling)
  - Cloud SQL: PostgreSQL (high availability)
  - Memorystore: Redis cache
  - Elasticsearch Service: Managed search
  - Cloud Scheduler: Cron jobs
```

### On-Premise Deployment
```yaml
Components:
  - Docker Compose: All services
  - PostgreSQL: Single instance with backup
  - Elasticsearch: Single node
  - Redis: Single instance
  - Nginx: Load balancer
```

## Scaling Path

### Phase 1: MVP (0-6 months)
- 100K documents
- 100 concurrent users
- Single region deployment

### Phase 2: Growth (6-12 months)
- 1M documents
- 1000 concurrent users
- Add read replicas
- Implement caching layers

### Phase 3: Scale (12+ months)
- 10M documents
- Extract microservices
- Add vector search
- Multi-region deployment

## MVP Success Criteria

| Metric | Target |
|--------|--------|
| Search Latency | < 500ms |
| AI Report Generation | < 2 min |
| System Availability | 99.5% |
| Daily Active Users | 100+ |
| Document Processing | 10K/day |

## Risk Mitigation

| Risk | Mitigation |
|------|------------|
| AI API Rate Limits | Multiple API keys, queue throttling |
| Search Performance | Elasticsearch tuning, result pagination |
| Database Growth | Partitioning strategy, archival process |
| Cost Overrun | Usage monitoring, spending alerts |

## Migration to Full Architecture

### Extractable Modules
1. Search Service → Microservice
2. AI Agent Service → Dedicated workers
3. User Service → Authentication microservice
4. Recommendation Engine → ML pipeline

### Data Migration
1. Add CDC for real-time sync
2. Introduce message queue (Kafka/Pub/Sub)
3. Implement event sourcing patterns
4. Add vector database for semantic search

### Infrastructure Evolution
1. Kubernetes deployment
2. Service mesh (Istio)
3. Advanced monitoring (APM)
4. Multi-region deployment