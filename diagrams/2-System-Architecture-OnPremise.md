# System Architecture Diagram - On-Premise Deployment

## Design Philosophy

Adopts **open-source technology stack** to achieve functionality equivalent to cloud solutions, reducing operational complexity through **container orchestration** and **infrastructure as code**, ensuring data sovereignty and cost predictability.

## Core Architecture Design

```mermaid
graph TB
    subgraph "Access Layer"
        U[User] --> LB[Load Balancer<br/>HAProxy]
    end
    
    subgraph "Application Layer - Kubernetes"
        S[Search Service]
        A[AI Service] 
        R[Recommendation Service]
    end
    
    subgraph "Data Processing Layer"
        K[Kafka<br/>Event Stream] --> SP[Spark<br/>Batch Processing]
    end
    
    subgraph "AI Computing Layer"
        T[Triton<br/>Model Service]
        G[GPU Cluster<br/>Dedicated AI Resources]
    end
    
    subgraph "Storage Layer"
        PG[(PostgreSQL<br/>Transactional Data)]
        ES[(Elasticsearch<br/>Search Engine)]
        M[(Milvus<br/>Vector Data)]
        D[(Druid<br/>Analytics Data)]
    end

    %% Main Data Flow
    LB -->|HTTP Requests| S
    LB -->|API Calls| A  
    S <-->|Query/Index| ES
    S <-->|Vector Search| M
    A -->|Model Inference| T
    A -->|Events| K
    K -->|Stream Processing| SP
    SP -->|Index Updates| ES
    SP -->|Vector Updates| M
    PG -->|CDC Events| K
```

## Cloud vs On-Premise Architecture Comparison

### Complexity Trade-off Analysis

| Dimension | GCP (Cloud) | On-Premise | Design Considerations |
|-----------|-------------|------------|----------------------|
| **Operational Complexity** | Low (Managed Services) | High (Self-operated) | Cloud abstracts infrastructure |
| **Technology Choices** | Few (Unified Platform) | Many (Open Source Integration) | On-premise requires component integration |
| **Scaling Flexibility** | Auto Unlimited | Manual Limited | Cloud elasticity vs fixed on-premise resources |
| **Data Sovereignty** | Restricted | Full Control | Core on-premise advantage |
| **Total Cost** | Variable Cost | Fixed Investment | Different cost models |

### Technology Stack Equivalent Mapping

```mermaid
graph LR
    subgraph "Cloud Services"
        GCP1[Cloud Load Balancer]
        GCP2[Vertex AI] 
        GCP3[Pub/Sub]
        GCP4[Cloud SQL]
    end
    
    subgraph "On-Premise Equivalent"
        OP1[HAProxy + Kubernetes]
        OP2[Triton + GPU Cluster]
        OP3[Kafka Cluster]
        OP4[PostgreSQL HA]
    end
    
    GCP1 -.->|Equivalent| OP1
    GCP2 -.->|Equivalent| OP2
    GCP3 -.->|Equivalent| OP3
    GCP4 -.->|Equivalent| OP4
```

**Core Insight**: On-premise architecture complexity stems from the need to **rebuild abstraction layers provided by cloud services**

## On-Premise Deployment Advantages

### Strategic Value Proposition

```mermaid
graph TB
    A[Data Sovereignty] --> B[Compliance Control]
    A --> C[Security Control]
    
    D[Cost Predictability] --> E[Fixed Investment]
    D --> F[No Traffic Fees]
    
    G[Performance Control] --> H[Dedicated Resources]
    G --> I[Optimization Tuning]
    
    style A fill:#e8f5e8
    style D fill:#fff3cd
    style G fill:#e1f5fe
```

### Key Design Decisions

| Decision Point | Choice | Rationale |
|----------------|--------|-----------|
| **Container Orchestration** | Kubernetes | Cloud consistency, skill portability |
| **Storage Strategy** | Distributed Storage | Avoid single point of failure, support scaling |
| **AI Computing** | Dedicated GPU Nodes | Performance isolation, resource dedication |
| **Monitoring Strategy** | Open Source Stack | Avoid vendor lock-in, customizable |

## Implementation Considerations

### Operational Complexity Management
- **Infrastructure as Code**: Terraform + Ansible automation
- **Containerized Deployment**: Docker + Kubernetes unified management
- **Monitoring Automation**: Prometheus + Grafana observability
- **Backup Automation**: Automated backup and disaster recovery