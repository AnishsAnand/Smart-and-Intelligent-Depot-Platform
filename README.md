# 🏗️ IntelliDepo — Enterprise Container Depot & Computer Vision AI Platform

[![Next.js](https://img.shields.io/badge/Frontend-Next.js%2014-black?logo=next.js)](https://nextjs.org/)
[![FastAPI](https://img.shields.io/badge/Backend-FastAPI-009688?logo=fastapi)](https://fastapi.tiangolo.com/)
[![Python](https://img.shields.io/badge/Python-3.10+-3776AB?logo=python)](https://www.python.org/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.0-3178C6?logo=typescript)](https://www.typescriptlang.org/)
[![YOLOv8](https://img.shields.io/badge/AI_Vision-YOLOv8-FF6F00?logo=ultralytics)](https://ultralytics.com/)
[![Docker](https://img.shields.io/badge/Container-Docker%20Compose-2496ED?logo=docker)](https://www.docker.com/)
[![License](https://img.shields.io/badge/License-Proprietary-red)](#-license)

**IntelliDepo** (part of the **Intelli Platform** by **Fidelis Digital**) is an end-to-end, enterprise-grade **Smart Container Depot Management & Real-Time Computer Vision AI Platform**. It combines automated gate control, License Plate Recognition (ANPR / LPR), container code OCR, multi-camera CCTV video analytics (YOLOv8 object detection & safety compliance), yard inventory visualization, and AI/LLM decision automation into a unified glassmorphic WebGL interface.

---

## 📑 Table of Contents

- [✨ Key Capabilities](#-key-capabilities)
- [📐 Architecture Overview](#-architecture-overview)
- [🛠️ Tech Stack](#️-tech-stack)
- [📁 Repository Structure](#-repository-structure)
- [🚀 Quick Start Guide](#-quick-start-guide)
  - [Prerequisites](#prerequisites)
  - [Option 1: Docker Compose (Recommended)](#option-1-docker-compose-recommended)
  - [Option 2: Local Development (Hybrid)](#option-2-local-development-hybrid)
- [⚙️ Environment Configuration](#️-environment-configuration)
- [🔌 API Endpoints & Port Matrix](#-api-endpoints--port-matrix)
- [🧪 Testing & Quality Assurance](#-testing--quality-assurance)
- [📜 License](#-license)

---

## ✨ Key Capabilities

### 🚛 1. Automated Gate & LPR / ANPR System
- **Real-Time License Plate Recognition**: Ultra-low-latency automatic detection of vehicle registration numbers using YOLOv8 + OCR models.
- **Container Code Identification**: High-accuracy ISO 6346 container number OCR extraction at gate check-in/check-out.
- **Automated Gate Barriers**: Automated barrier open/close triggers synchronized with verified truck appointments and driver authentication.
- **Truck Turnaround Time (TAT) Tracking**: Real-time logging of gate entry, yard dwell time, and gate exit metrics.

### 📹 2. Multi-Camera CCTV & Computer Vision AI
- **Live RTSP / HLS / WebRTC Streaming**: Multi-grid camera feed monitoring with auto-reconnect and PTZ control integration.
- **PPE & Safety Compliance**: Automated computer vision alerts for hardhat, safety vest, and restricted zone violations.
- **Perimeter Security**: Intrusion detection and fence perimeter violation monitoring using dynamic vision zones.
- **Bag / Cargo Counting & Heatmaps**: Automated real-time item counting pipeline and spatial movement density heatmaps.

### 🏗️ 3. Yard & Inventory Management (IntelliOps)
- **Live Yard Map & Stack Tracking**: Interactive 2D/3D container yard layout displaying stack heights, bay/row/tier allocations, and TEU utilization.
- **Equipment & Dispatching**: Real-time assignment and status tracking for reach stackers, gantry cranes, and yard terminal tractors.
- **Container Lifecycle Tracking**: Full history tracking for dry cargo, reefers, ISO tanks, and hazardous material containers.

### 🤖 4. AI Orchestration & LLM RAG Engine
- **LangChain & LangGraph Agents**: Intelligent autonomous workflows for operational anomaly detection, dispatch optimization, and document understanding.
- **Vector Search (Pinecone)**: Semantic document retrieval and knowledge base Q&A for depot standard operating procedures (SOPs).
- **Explainable AI (XAI) & Audit Trails**: Transparent inference logs, sentiment analysis, and complete RBAC activity monitoring.

### 🌐 5. Modern Glassmorphic UI & 3D Solar Platform
- **Cinematic 3D Universe**: WebGL / Three.js interactive solar system visualizer representing Fidelis platform domains.
- **Responsive Dark Mode UI**: Built with Next.js 14 App Router, Tailwind CSS, and Framer Motion micro-interactions.

---

## 📐 Architecture Overview

```mermaid
flowchart TB
    subgraph Client ["Frontend Client (Next.js 14 + WebGL)"]
        UI["Glassmorphic UI / Dashboard"]
        ThreeJS["Three.js 3D Solar & Yard Canvas"]
        HLS["HLS / WebRTC Video Stream Player"]
    end

    subgraph Gateway ["API Gateway & Core (FastAPI)"]
        API["FastAPI Async REST & WebSocket Server"]
        Auth["OAuth2 / JWT / RBAC / MFA"]
    end

    subgraph VisionEngine ["Vision & AI Pipeline"]
        YOLO["YOLOv8 Object & LPR Detector"]
        OCR["Container OCR Engine"]
        Counter["Real-Time Counting Pipeline"]
        LLM["LangChain / LangGraph AI Agents"]
    end

    subgraph EventData ["Data & Infrastructure Layer"]
        Postgres[(PostgreSQL 15)]
        Redis[(Redis 7 Cache / PubSub)]
        Kafka[[Apache Kafka Event Bus]]
        MinIO[(MinIO S3 Snapshot Storage)]
        VectorDB[(Pinecone / Memory Vector DB)]
    end

    Client <-->|HTTP / WS| API
    API --> VisionEngine
    VisionEngine --> EventData
    API --> EventData
```

---

## 🛠️ Tech Stack

| Layer | Technologies |
| :--- | :--- |
| **Frontend** | [Next.js 14](https://nextjs.org/) (App Router), React 18, TypeScript, Tailwind CSS, Framer Motion, Three.js (WebGL), Recharts, Lucide React Icons |
| **Backend API** | [FastAPI](https://fastapi.tiangolo.com/), Uvicorn, Python 3.10+, SQLAlchemy (Asyncio), Alembic Migrations |
| **AI / Vision** | [YOLOv8 (Ultralytics)](https://ultralytics.com/), OpenCV, PyTorch, EasyOCR / Tesseract, Spacy, LangChain, LangGraph |
| **Data & Storage** | PostgreSQL 15, Redis 7, MinIO (S3 Object Storage), Pinecone Vector Database, ElasticSearch |
| **Event Bus & Messaging** | Apache Kafka, Zookeeper, Kafka UI, RabbitMQ (aio-pika), Celery Task Queue |
| **DevOps & Monitoring** | Docker & Docker Compose, Makefile, Prometheus, Grafana, Supervisord |

---

## 📁 Repository Structure

```
IntelliDepo/
├── backend/                        # FastAPI Python Backend App
│   ├── alembic/                    # Database migration scripts
│   ├── app/
│   │   ├── core/                   # Auth, RBAC, Encryption, Data Infra, AI Orchestration
│   │   ├── depot/                  # Container Depot operations (Gate, Inventory, Vision, Ops)
│   │   │   ├── gate/               # LPR / ANPR gate check-in & OCR
│   │   │   ├── inventory/          # Stack allocation, TEU tracking, container lifecycle
│   │   │   ├── ops/                # Fleet management, scorecards, incidents, operations
│   │   │   └── vision/             # Camera RTSP feeds, YOLOv8 detection, perimeter, heatmaps
│   │   ├── shared/                 # Middleware, base schemas, notifications
│   │   ├── stream/                 # MacroPulse & streaming market intelligence
│   │   ├── config.py               # Application environment settings
│   │   └── main.py                 # FastAPI application entry point & router setup
│   ├── seed_intelliops.py          # IntelliOps database seeder
│   ├── requirements.txt            # Python dependencies
│   └── yolov8n.pt                  # Pre-trained vision weights
│
├── frontend/                       # Next.js Web Client Application
│   ├── src/
│   │   ├── app/                    # Next.js App Router pages
│   │   │   ├── depot/              # Smart Depot dashboard routes (Gate, Vision, Cameras, Yard)
│   │   │   ├── platform/           # Fidelis Platform 3D Solar visualizer
│   │   │   ├── dashboard/          # Enterprise overview
│   │   │   └── globals.css         # Design system, glassmorphism, animations
│   │   └── components/             # Reusable UI components, video players, 3D canvases
│   ├── public/                     # Static media & models
│   └── package.json                # Node dependencies & npm scripts
│
├── docs/                           # Technical documentation & API references
├── docker-compose.yml              # Multi-container service orchestration
├── Makefile                        # Development automation commands
├── .env.example                    # Environment configuration template
└── README.md                       # Repository master documentation
```

---

## 🚀 Quick Start Guide

### Prerequisites
- [Docker Desktop](https://www.docker.com/products/docker-desktop/) (v24+) & Docker Compose
- [Node.js](https://nodejs.org/) (v18.x or v20.x) & `npm`
- [Python](https://www.python.org/) 3.10+ (for local CLI / non-Docker development)

---

### Option 1: Docker Compose (Recommended)

Spin up the entire platform stack (Postgres, Redis, MinIO, Kafka, Zookeeper, Kafka UI, Grafana) with a single command:

1. **Clone the repository:**
   ```bash
   git clone https://github.com/Anish-S-Anand/IntelliDepo.git
   cd IntelliDepo
   ```

2. **Configure Environment Variables:**
   ```bash
   cp .env.example .env
   ```

3. **Launch Services:**
   ```bash
   docker compose up -d --build
   ```

4. **Verify Container Health:**
   ```bash
   docker compose ps
   ```

---

### Option 2: Local Development (Hybrid)

If running the services directly on your host machine using the provided `Makefile`:

#### 1. Backend Setup
```bash
# Navigate to backend directory
cd backend

# Create and activate virtual environment
python -m venv .venv
# On Windows PowerShell:
.venv\Scripts\Activate.ps1
# On Linux/macOS:
source .venv/bin/activate

# Install dependencies
pip install -r requirements.txt

# Run database migrations & seed initial depot data
alembic upgrade head
python seed_intelliops.py

# Start FastAPI development server
uvicorn app.main:app --reload --host 0.0.0.0 --port 8000
```

#### 2. Frontend Setup
```bash
# Navigate to frontend directory
cd frontend

# Install Node dependencies
npm install --legacy-peer-deps

# Start Next.js development server
npm run dev
```

---

## ⚙️ Environment Configuration

Key settings defined in `.env` (derived from [.env.example](file:///.env.example)):

| Variable | Default Value | Description |
| :--- | :--- | :--- |
| `PROJECT_NAME` | `Intelli Platform` | Application title |
| `DATABASE_URL` | `postgresql+asyncpg://intelli:intelli@localhost:5432/intelli` | Async PostgreSQL connection string |
| `REDIS_URL` | `redis://localhost:6379/0` | Redis caching & broker URL |
| `ENABLE_DEPOT_MODULES` | `true` | Enables Smart Container Depot API routes & Vision features |
| `S3_ENDPOINT` | `http://localhost:9000` | MinIO / S3 object storage endpoint |
| `OPENAI_API_KEY` | `sk-...` | OpenAI API key for LLM agents |
| `PINECONE_API_KEY` | `...` | Pinecone key for Vector RAG search |

---

## 🔌 API Endpoints & Port Matrix

### Core Application Services

| Service | Port | Access URL | Description |
| :--- | :--- | :--- | :--- |
| **Frontend Web App** | `3000` | [http://localhost:3000](http://localhost:3000) | Next.js Glassmorphic Web UI |
| **FastAPI Backend** | `8000` | [http://localhost:8000](http://localhost:8000) | Async REST & WebSocket API |
| **Swagger Docs** | `8000` | [http://localhost:8000/docs](http://localhost:8000/docs) | Interactive OpenAPI Documentation |
| **PostgreSQL DB** | `5432` | `localhost:5432` | Relational Database |
| **MinIO Console** | `9001` | [http://localhost:9001](http://localhost:9001) | S3 Storage Web Dashboard |
| **Kafka UI** | `8080` | [http://localhost:8080](http://localhost:8080) | Kafka Topic & Consumer UI |
| **Grafana** | `3001` | [http://localhost:3001](http://localhost:3001) | System Metrics & Observability |

### Key API Route Prefixes

- `GET /health` — Application health check
- `POST /auth/login` — Authentication & JWT tokens
- `GET /depot/gate/lpr/live` — Live LPR truck gate detection feed
- `GET /depot/vision/cameras` — CCTV camera inventory & stream statuses
- `GET /depot/inventory/containers` — Yard container stack & TEU status
- `POST /api/agents/chat` — Autonomous AI agent processing

---

## 🧪 Testing & Quality Assurance

Commands can be run easily via `make`:

```bash
# Run all backend and frontend unit tests
make test

# Run code linter and static type checks
make lint

# Run backend pytest explicitly
cd backend && pytest -v --cov=app

# Run frontend Vitest explicitly
cd frontend && npm test
```

---

## 📜 License

**Proprietary and Confidential.**  
Copyright © 2026 **Fidelis Digital**. All rights reserved.  
Unauthorized copying, distribution, or modification of this repository is strictly prohibited.
