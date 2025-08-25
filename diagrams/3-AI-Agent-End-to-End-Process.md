# AI Agent End-to-End Flow Diagram

## Design Philosophy

The AI Agent system adopts a **layered processing architecture** to balance processing complexity and response time, using **asynchronous queues** to decouple user requests from compute resources, enabling scalable intelligent report generation.

## Core Process Design

```mermaid
sequenceDiagram
    participant User as User
    participant API as API Layer
    participant Queue as Task Queue
    participant Agent as AI Agent
    participant Data as Data Layer

    Note over User,Data: Async Processing + Layered Architecture

    %% Request Response Separation
    User->>API: Request Report (type, doc_id)
    API->>API: Auth + Cache Check
    
    alt Cache Hit
        API-->>User: Immediate Return (~200ms)
    else Generation Needed
        API->>Queue: Create Task
        API-->>User: Task ID (Async)
        
        %% Async Processing
        Queue->>Agent: Assign to Worker
        Agent->>Data: Fetch Data
        Data-->>Agent: Structured Data
        
        Agent->>Agent: AI Processing (30s-3min)
        Agent->>API: Callback + Cache
        API->>User: WebSocket Completion
    end
```

## Three-Tier Processing Architecture

The system adopts **layered complexity design** to balance processing capability and resource consumption:

```mermaid
graph TB
    subgraph "Processing Tiers"
        A[Fast Tier<br/>30-60s] --> B[Deep Tier<br/>1-2min] 
        B --> C[Research Tier<br/>2-3min]
    end
    
    subgraph "Design Trade-offs"
        D[Low Latency<br/>High Concurrency] --> E[Balanced Processing<br/>Moderate Concurrency]
        E --> F[Deep Analysis<br/>Dedicated Resources]
    end
    
    A -.-> D
    B -.-> E  
    C -.-> F
```

### Key Design Decisions

| Tier | Processing Strategy | Resource Allocation | Concurrency Pattern |
|------|-------------------|-------------------|---------------------|
| **Fast Tier** | Keyword Extraction + Template Generation | Lightweight Model + Shared GPU | High Concurrency (10+) |
| **Deep Tier** | Multi-doc Analysis + Trend Identification | Medium Model + Dedicated GPU | Medium Concurrency (5-8) |
| **Research Tier** | Reasoning Chain + Knowledge Integration | Large Model + Cluster Resources | Low Concurrency (2-3) |

## Reliability Design

```mermaid
graph LR
    A[Fault Tolerance] --> B[Retry Logic<br/>3 attempts + Exponential Backoff]
    A --> C[Graceful Degradation<br/>Simplified Reports]  
    A --> D[Circuit Breaker<br/>Prevent Cascade Failures]
```

**Core Trade-off**: Finding balance between system availability and processing quality

- **Fail Fast**: Avoid long user wait times
- **Graceful Degradation**: Provide basic version instead of complete failure  
- **Auto Recovery**: Automatically reprocess after system issues are resolved

## Performance Targets & Monitoring

| Metric Category | Key Indicator | Target Value | Design Significance |
|----------------|---------------|--------------|---------------------|
| **User Experience** | Initial Response Time | < 500ms | Immediate feedback, avoid wait perception |
| **Processing Efficiency** | Cache Hit Rate | > 30% | Reduce redundant computation, improve resource efficiency |
| **System Stability** | Success Rate | > 95% | Ensure business continuity |
| **Resource Utilization** | GPU Utilization | 70-85% | Balance cost and performance |

## Scaling Architecture

**Horizontal Scaling Strategy**: Auto-adjust Worker count based on queue depth
- **Trigger Condition**: Queue depth > 50 tasks
- **Scaling Mode**: Independent scaling by Agent type
- **Scale-down Strategy**: Gradual resource release after load reduction