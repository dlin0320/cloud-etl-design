# System Architecture Diagram - GCP Deployment

## Design Philosophy

Adopts **cloud-native microservices architecture** that reduces operational complexity through **managed services**, leveraging **event-driven** and **hybrid database** strategies to achieve high-performance ETL systems.

## Core Architecture Design

```mermaid
graph TB
    subgraph "User Access Layer"
        U[User] --> G[Global LB + CDN]
    end
    
    subgraph "Service Layer - GKE"
        S[Search Service] 
        A[AI Service]
        R[Recommendation Service]
    end
    
    subgraph "Data Processing Layer"
        P[Pub/Sub<br/>Event Stream] --> D[Dataflow<br/>Real-time Processing]
    end
    
    subgraph "AI Computing Layer"  
        V[Vertex AI<br/>Model Service]
        VS[Vector Search<br/>Semantic Search]
    end
    
    subgraph "Storage Layer"
        PG[(PostgreSQL<br/>Transactional Data)]
        ES[(Elasticsearch<br/>Full-text Search)] 
        BQ[(BigQuery<br/>Analytics Data)]
        CS[Cloud Storage<br/>File Storage]
    end

    %% Main Data Flow
    G -->|HTTP Requests| S
    G -->|API Calls| A
    S <-->|Query/Index| ES
    S <-->|Vector Search| VS
    A -->|Model Inference| V
    A -->|Events| P
    P -->|Stream Processing| D
    D -->|Index Updates| ES
    D -->|Vector Updates| VS
    PG -->|CDC Events| P
```

## Key Technology Choices

### Database Strategy: Hybrid Architecture Trade-offs

| Use Case | Technology Choice | Design Rationale |
|----------|------------------|------------------|
| **Transactional Data** | PostgreSQL | ACID guarantees, relational integrity |
| **Full-text Search** | Elasticsearch | Rich query syntax, high-performance inverted index |
| **Semantic Search** | Vector Search | Optimized for vector retrieval |
| **Analytics Data** | BigQuery | Columnar storage, PB-scale scalability |

### Processing Pattern: Event-Driven Architecture

```mermaid
graph LR
    A[Data Changes] --> B[Pub/Sub Events]
    B --> C[Real-time Processing]
    C --> D[Multi-target Sync]
    
    style B fill:#e1f5fe
    style C fill:#f3e5f5
```

**Core Advantages**:
- **Decoupling**: Services evolve independently
- **Reliability**: Message persistence and retry mechanisms
- **Scalability**: Horizontal scaling of processing capacity

## Performance & Cost Balance

### Auto-scaling Strategy
- **Trigger Conditions**: CPU > 70% or Queue depth > 100
- **Scaling Speed**: New instances ready within 30 seconds
- **Cost Control**: Auto scale-down to minimum config during off-peak hours

### Cache Design
```mermaid
graph TB
    A[Search Request] --> B{Redis Cache}
    B -->|Hit| C[Immediate Return ~10ms]
    B -->|Miss| D[Database Query ~100ms]
    D --> E[Update Cache]
```

**Cache Hit Rate Target**: > 60% (reduce database pressure)