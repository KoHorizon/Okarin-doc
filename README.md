# 🧠 Okarin

**Plateforme d'apprentissage intelligente avec correction par IA**

Okarin transforme l'apprentissage en remplaçant les QCM traditionnels par des réponses libres corrigées par intelligence artificielle. Fini le hasard — place à la vraie compréhension.

[![Go Version](https://img.shields.io/badge/Go-1.22+-00ADD8?style=flat&logo=go)](https://golang.org)
[![Architecture](https://img.shields.io/badge/Architecture-Hexagonal-blueviolet)](https://alistair.cockburn.us/hexagonal-architecture/)
[![License](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

---

## 📋 Table des matières

- [Philosophie du projet](#-philosophie-du-projet)
- [Architecture](#-architecture)
- [Structure du projet](#-structure-du-projet)
- [Domain-Driven Design](#-domain-driven-design)
- [Stack technique](#-stack-technique)
- [Getting Started](#-getting-started)
- [Tests](#-tests)
- [Observabilité](#-observabilité)
- [CI/CD](#-cicd)
- [Roadmap](#-roadmap)

---

## 💡 Philosophie du projet

### Le problème

Les méthodes d'apprentissage classiques (QCM, flashcards à choix) permettent de deviner les réponses. Elles testent la reconnaissance, pas la maîtrise réelle.

### La solution

Okarin impose des **réponses libres** corrigées par IA, simulant un professeur qui évalue chaque copie. Combiné à un système de **répétition espacée**, il ancre les connaissances durablement.

### Fonctionnalités clés

- **Question Banks personnalisées** — Créez vos propres banques de questions sur n'importe quel sujet
- **Correction intelligente par IA** — Évaluation sémantique des réponses, pas de matching exact
- **Sessions d'entraînement flexibles** — Lancez une session à tout moment
- **Répétition espacée** — Algorithme SM-2 adapté pour optimiser la rétention
- **Analytics d'apprentissage** — Suivez votre progression et identifiez vos lacunes

---

## 🏗 Architecture

Okarin implémente une **Architecture Hexagonale** (Ports & Adapters) couplée aux principes du **Domain-Driven Design**.

### Pourquoi ce choix ?

| Principe | Bénéfice |
|----------|----------|
| **Isolation du domaine** | La logique métier est protégée des détails d'infrastructure |
| **Testabilité** | Le cœur applicatif est testable sans dépendances externes |
| **Flexibilité** | Changer de base de données ou de provider LLM sans toucher au domaine |
| **Évolutivité** | Ajout de nouvelles fonctionnalités sans régression |

### Vue d'ensemble

```mermaid
graph TB
    subgraph Infrastructure_Driving["INFRASTRUCTURE (Driving Adapters)"]
        HTTP["HTTP API<br/>(Fiber)"]
        CLI["CLI"]
        GRPC["gRPC<br/>(future)"]
    end

    subgraph Primary_Ports["PRIMARY PORTS"]
        PP["Interfaces définies par le domaine<br/>• BankService<br/>• SessionService<br/>• EvaluationService"]
    end

    subgraph Application["APPLICATION LAYER"]
        UC["Use Cases<br/>• CreateQuestionBank<br/>• StartTrainingSession<br/>• SubmitAnswer<br/>• EvaluateAnswer<br/>• GetLearningStats"]
    end

    subgraph Domain["DOMAIN LAYER"]
        Entities["Entities<br/>• Question<br/>• Bank<br/>• Session<br/>• User"]
        VO["Value Objects<br/>• Answer<br/>• Score<br/>• Feedback<br/>• Interval"]
        DS["Domain Services<br/>• Scorer<br/>• Scheduler"]
    end

    subgraph Secondary_Ports["SECONDARY PORTS"]
        SP["Interfaces (Driven)<br/>• QuestionRepository<br/>• SessionRepository<br/>• LLMEvaluator<br/>• EventPublisher"]
    end

    subgraph Infrastructure_Driven["INFRASTRUCTURE (Driven Adapters)"]
        PG["PostgreSQL<br/>Adapter"]
        RD["Redis<br/>Cache"]
        RMQ["RabbitMQ<br/>Adapter"]
        LLM["LLM Adapter<br/>(OpenAI/Claude)"]
        S3["S3<br/>Storage"]
        SMTP["SMTP<br/>Adapter"]
    end

    HTTP --> PP
    CLI --> PP
    GRPC --> PP
    PP --> UC
    UC --> Domain
    Domain --> SP
    SP --> PG
    SP --> RD
    SP --> RMQ
    SP --> LLM
    SP --> S3
    SP --> SMTP

    style Domain fill:#e8f5e9,stroke:#2e7d32,stroke-width:3px
    style Application fill:#e3f2fd,stroke:#1565c0,stroke-width:2px
    style Infrastructure_Driving fill:#fff3e0,stroke:#ef6c00,stroke-width:2px
    style Infrastructure_Driven fill:#fff3e0,stroke:#ef6c00,stroke-width:2px
```

### Flux de données

```mermaid
sequenceDiagram
    participant U as User
    participant H as HTTP Handler
    participant UC as Use Case
    participant D as Domain
    participant R as Repository
    participant LLM as LLM Provider
    participant MQ as RabbitMQ

    U->>H: POST /sessions/{id}/answers
    H->>H: Validate & Parse DTO
    H->>UC: SubmitAnswer(cmd)
    UC->>R: FindSession(id)
    R-->>UC: Session
    UC->>D: session.SubmitAnswer(answer)
    D-->>UC: Updated Session
    UC->>R: Save(session)
    UC->>MQ: Publish(AnswerSubmittedEvent)
    UC-->>H: Result
    H-->>U: 200 OK

    Note over MQ,LLM: Async Processing
    MQ->>UC: Consume(AnswerSubmittedEvent)
    UC->>LLM: Evaluate(answer)
    LLM-->>UC: Score + Feedback
    UC->>R: UpdateEvaluation()
```

---

## 📁 Structure du projet

```
okarin/
├── cmd/
│   ├── api/                    # Point d'entrée HTTP API
│   ├── worker/                 # Worker async (évaluation IA)
│   └── cli/                    # Interface CLI
│
├── internal/
│   ├── domain/                 # CŒUR MÉTIER (aucune dépendance externe)
│   │   ├── question/           # Entité, Repository interface, Errors
│   │   ├── bank/               # Entité, Repository, Domain Service
│   │   ├── session/            # Aggregate Root, Scheduler (répétition espacée)
│   │   ├── evaluation/         # Value Objects (Score, Feedback), LLM Port
│   │   └── user/               # Entité, Repository
│   │
│   ├── application/            # USE CASES
│   │   ├── command/            # Write operations (CQRS)
│   │   ├── query/              # Read operations (CQRS)
│   │   └── ports/              # Primary ports interfaces
│   │
│   ├── infrastructure/         # ADAPTERS
│   │   ├── persistence/        # PostgreSQL, Redis implementations
│   │   ├── llm/                # OpenAI, Claude adapters + Factory
│   │   ├── messaging/          # RabbitMQ publisher/consumer
│   │   └── http/               # Fiber server, handlers, middleware
│   │
│   └── config/                 # Configuration management
│
├── pkg/                        # Packages réutilisables
│   ├── logger/                 # Structured logging (slog)
│   ├── errors/                 # Standardized error handling
│   └── testutil/               # Testcontainers helpers
│
├── deployments/                # Infrastructure
│   ├── docker/                 # Dockerfiles, docker-compose
│   ├── k8s/                    # Kubernetes manifests
│   └── terraform/              # IaC modules
│
└── docs/                       # Documentation & ADRs
```

---

## 🎯 Domain-Driven Design

### Bounded Contexts

```mermaid
graph TB
    subgraph Okarin_System["🧠 OKARIN SYSTEM"]
        subgraph Learning["📚 LEARNING CONTEXT"]
            L1["Question"]
            L2["Bank"]
            L3["Session"]
            L4["Schedule"]
        end

        subgraph Evaluation["🎯 EVALUATION CONTEXT"]
            E1["Answer"]
            E2["Score"]
            E3["Feedback"]
            E4["LLM Gateway"]
        end

        subgraph Identity["👤 IDENTITY CONTEXT"]
            I1["User"]
            I2["Auth"]
            I3["Profile"]
        end

        subgraph Analytics["📊 ANALYTICS CONTEXT"]
            A1["Progress Tracking"]
            A2["Learning Curves"]
            A3["Recommendations"]
        end
    end

    Learning <-->|"Events"| Evaluation
    Learning -->|"User Data"| Identity
    Evaluation -->|"User Data"| Identity
    Learning -->|"Metrics"| Analytics
    Evaluation -->|"Scores"| Analytics

    style Learning fill:#e3f2fd,stroke:#1565c0,stroke-width:2px
    style Evaluation fill:#fff3e0,stroke:#ef6c00,stroke-width:2px
    style Identity fill:#f3e5f5,stroke:#7b1fa2,stroke-width:2px
    style Analytics fill:#e8f5e9,stroke:#2e7d32,stroke-width:2px
```

### Aggregate Structure

```mermaid
classDiagram
    class Session {
        <<Aggregate Root>>
        -SessionID id
        -UserID userID
        -BankID bankID
        -Status status
        -[]SessionQuestion questions
        +Start() error
        +SubmitAnswer() error
        +Complete() error
    }

    class SessionQuestion {
        <<Entity>>
        -QuestionID id
        -string content
        -Answer userAnswer
        -Evaluation evaluation
    }

    class Answer {
        <<Value Object>>
        -string content
        -time submittedAt
    }

    class Score {
        <<Value Object>>
        -int value
        +IsPassing() bool
        +Grade() string
    }

    class Feedback {
        <<Value Object>>
        -string summary
        -[]Correction corrections
    }

    class Evaluation {
        <<Value Object>>
        -Score score
        -Feedback feedback
    }

    Session "1" *-- "many" SessionQuestion : contains
    SessionQuestion "1" o-- "0..1" Answer : has
    SessionQuestion "1" o-- "0..1" Evaluation : has
    Evaluation "1" *-- "1" Score : contains
    Evaluation "1" *-- "1" Feedback : contains
```

### Principes appliqués

| Concept | Implémentation |
|---------|---------------|
| **Aggregate Root** | `Session` contrôle l'accès aux `SessionQuestion` et garantit les invariants |
| **Value Objects** | `Score`, `Feedback`, `Answer` — immutables, égalité par valeur |
| **Repository Pattern** | Interfaces définies dans le domaine, implémentations dans l'infrastructure |
| **Domain Events** | `AnswerSubmittedEvent`, `SessionCompletedEvent` pour le découplage |
| **Factory Pattern** | `LLMEvaluatorFactory` pour l'instanciation du bon provider |

---

## 🛠 Stack technique

| Catégorie | Technologies |
|-----------|-------------|
| **Langage** | Go 1.22+ |
| **API** | Fiber v2, OpenAPI 3.0 |
| **Base de données** | PostgreSQL 16, Redis 7 |
| **Message Broker** | RabbitMQ |
| **LLM** | OpenAI GPT-4, Anthropic Claude (multi-provider) |
| **Observabilité** | OpenTelemetry, Prometheus, Grafana, Jaeger |
| **CI/CD** | GitHub Actions |
| **Infrastructure** | Docker, Kubernetes, Terraform |
| **Cloud** | AWS (ECS, RDS, ElastiCache, SQS fallback) |

---

## 🚀 Getting Started

### Prérequis

- Go 1.22+
- Docker & Docker Compose
- Make

### Installation rapide

```bash
git clone https://github.com/rinoshan/okarin.git
cd okarin
cp .env.example .env
make docker-up      # Lance PostgreSQL, Redis, RabbitMQ
make migrate-up     # Applique les migrations
make run-api        # Lance l'API
make run-worker     # Lance le worker (autre terminal)
```

### Configuration

Le fichier `config.yaml` permet de configurer : server (port, timeouts), database (connection pool), redis, rabbitmq, llm provider (openai/claude), et telemetry (OTLP endpoint).

---

## 🧪 Tests

### Stratégie de tests

```mermaid
graph TB
    subgraph Pyramid["🔺 PYRAMIDE DE TESTS"]
        E2E["🌐 E2E Tests<br/>Cypress<br/>~5% - Critical paths"]
        INT["🔗 Integration Tests<br/>Testcontainers<br/>~20% - Adapters"]
        UNIT["⚡ Unit Tests<br/>Domain & Use Cases<br/>~75% - Fast feedback"]
    end

    E2E --- INT
    INT --- UNIT

    style E2E fill:#ffcdd2,stroke:#c62828,stroke-width:2px
    style INT fill:#fff9c4,stroke:#f9a825,stroke-width:2px
    style UNIT fill:#c8e6c9,stroke:#2e7d32,stroke-width:2px
```

### Approche par couche

| Couche | Type de test | Outils |
|--------|-------------|--------|
| **Domain** | Tests unitaires purs, sans mock externe | `testing`, `testify` |
| **Application** | Tests unitaires avec mocks des ports | `testing`, `mockery` |
| **Infrastructure** | Tests d'intégration avec vraies dépendances | `testcontainers-go` |
| **API** | Tests E2E sur les parcours critiques | `Cypress` |

### Commandes

```bash
make test              # Tous les tests
make test-unit         # Unitaires uniquement
make test-integration  # Intégration (Docker requis)
make test-coverage     # Avec rapport de couverture
make benchmark         # Tests de performance
```

---

## 📊 Observabilité

### Architecture

```mermaid
graph LR
    subgraph Application["🚀 APPLICATION"]
        API["API Server"]
        Worker["Worker"]
    end

    subgraph Telemetry["📡 TELEMETRY"]
        OTEL["OpenTelemetry<br/>Collector"]
    end

    subgraph Storage["💾 STORAGE"]
        PROM["Prometheus"]
        JAEGER["Jaeger"]
        LOKI["Loki"]
    end

    subgraph Visualization["📊 VISUALIZATION"]
        GRAFANA["Grafana"]
    end

    API -->|"Metrics"| OTEL
    API -->|"Traces"| OTEL
    API -->|"Logs"| OTEL
    Worker -->|"Metrics"| OTEL
    Worker -->|"Traces"| OTEL
    Worker -->|"Logs"| OTEL

    OTEL -->|"Metrics"| PROM
    OTEL -->|"Traces"| JAEGER
    OTEL -->|"Logs"| LOKI

    PROM --> GRAFANA
    JAEGER --> GRAFANA
    LOKI --> GRAFANA

    style Application fill:#e3f2fd,stroke:#1565c0,stroke-width:2px
    style Telemetry fill:#fff3e0,stroke:#ef6c00,stroke-width:2px
    style Storage fill:#f3e5f5,stroke:#7b1fa2,stroke-width:2px
    style Visualization fill:#e8f5e9,stroke:#2e7d32,stroke-width:2px
```

### Métriques clés

| Métrique | Type | Description |
|----------|------|-------------|
| `okarin_http_requests_total` | Counter | Nombre total de requêtes HTTP par endpoint/status |
| `okarin_http_request_duration_seconds` | Histogram | Latence des requêtes HTTP |
| `okarin_evaluation_duration_seconds` | Histogram | Temps d'évaluation LLM |
| `okarin_sessions_active` | Gauge | Sessions en cours |
| `okarin_evaluations_queue_depth` | Gauge | Taille de la queue RabbitMQ |

### Instrumentation

- **Tracing** : Spans OpenTelemetry sur chaque use case et appel LLM
- **Logging** : Structured logging avec `slog` (JSON en prod, text en dev)
- **Alerting** : Rules Prometheus pour latence P99, error rate, queue depth

---

## 🔄 CI/CD

### Pipeline

```mermaid
graph LR
    subgraph Trigger["🎯 TRIGGER"]
        PR["Pull Request"]
        Push["Push to main"]
    end

    subgraph CI["✅ CI PIPELINE"]
        Lint["🔍 Lint<br/>golangci-lint"]
        Test["🧪 Test<br/>Unit + Integration"]
        Security["🔒 Security<br/>Gosec + Trivy"]
        Build["🏗️ Build<br/>Docker Image"]
    end

    subgraph CD["🚀 CD PIPELINE"]
        Push_ECR["📦 Push to ECR"]
        Deploy_Staging["🎭 Deploy Staging"]
        E2E["🌐 E2E Tests"]
        Deploy_Prod["🚀 Deploy Prod"]
    end

    PR --> Lint
    Push --> Lint
    Lint --> Test
    Test --> Security
    Security --> Build
    Build --> Push_ECR
    Push_ECR --> Deploy_Staging
    Deploy_Staging --> E2E
    E2E --> Deploy_Prod

    style CI fill:#e3f2fd,stroke:#1565c0,stroke-width:2px
    style CD fill:#e8f5e9,stroke:#2e7d32,stroke-width:2px
```

### Étapes clés

| Étape | Outil | Description |
|-------|-------|-------------|
| **Lint** | golangci-lint | Analyse statique, formatting, complexity |
| **Test** | go test + testcontainers | Unit + integration avec services réels |
| **Security** | Gosec + Trivy | SAST + scan vulnérabilités Docker |
| **Build** | Docker BuildKit | Multi-stage build optimisé |
| **Deploy** | Terraform + kubectl | Infrastructure as Code, rolling updates |

---

## 🗺 Roadmap

```mermaid
gantt
    title Okarin Roadmap
    dateFormat  YYYY-MM
    section v1.0 MVP
    Core Domain           :done, 2024-01, 2024-03
    LLM Evaluation        :done, 2024-02, 2024-04
    REST API              :done, 2024-03, 2024-05
    JWT Auth              :done, 2024-04, 2024-05
    section v1.1
    Multi-provider LLM    :active, 2024-06, 2024-07
    Spaced Repetition     :active, 2024-06, 2024-08
    Analytics Dashboard   :2024-07, 2024-09
    Import/Export         :2024-08, 2024-09
    section v2.0
    Collaborative Mode    :2024-10, 2024-12
    Mobile App            :2025-01, 2025-04
    Gamification          :2025-02, 2025-05
    Public API            :2025-03, 2025-06
```

### v1.0 - MVP 
- [x] Core domain (Questions, Banks, Sessions)
- [x] Évaluation LLM (OpenAI)
- [x] API REST
- [x] Authentification JWT

### v1.1 - En cours 
- [ ] Multi-provider LLM (Claude)
- [ ] Algorithme de répétition espacée (SM-2)
- [ ] Dashboard analytics
- [ ] Import/Export de banks

### v2.0 - Futur 
- [ ] Mode collaboratif (partage de banks)
- [ ] Mobile app (React Native)
- [ ] Gamification
- [ ] API publique pour intégrations
