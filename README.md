<!-- BANNER TOPO -->
<div align="center">
  <img src="[https://capsule-render.vercel.app/api?type=waving&color=0:0D1117,50:1D4ED8,100:7C3AED&height=200&section=header&text=Backend%20%26%20AI%20Engineering&fontSize=42&fontColor=ffffff&animation=fadeIn&fontAlignY=38&desc=Scalable%20Systems%20%E2%80%A2%20Distributed%20Architecture%20%E2%80%A2%20Intelligent%20Pipelines&descSize=16&descAlignY=60](https://capsule-render.vercel.app/api?type=waving&color=0:0D1117,50:1D4ED8,100:7C3AED&height=200&section=header&text=Backend%20%26%20AI%20Engineering&fontSize=42&fontColor=ffffff&animation=fadeIn&fontAlignY=38&desc=Scalable%20Systems%20%E2%80%A2%20Distributed%20Architecture%20%E2%80%A2%20Intelligent%20Pipelines&descSize=16&descAlignY=60)" width="100%" />
</div>

<!-- BADGES PRINCIPAIS -->
<div align="center">
  <img src="[https://img.shields.io/badge/Java-1D4ED8?style=for-the-badge&logo=openjdk&logoColor=white](https://img.shields.io/badge/Java-1D4ED8?style=for-the-badge&logo=openjdk&logoColor=white)" />
  <img src="[https://img.shields.io/badge/Python-1D4ED8?style=for-the-badge&logo=python&logoColor=white](https://img.shields.io/badge/Python-1D4ED8?style=for-the-badge&logo=python&logoColor=white)" />
  <img src="[https://img.shields.io/badge/Artificial_Intelligence-7C3AED?style=for-the-badge&logo=openai&logoColor=white](https://img.shields.io/badge/Artificial_Intelligence-7C3AED?style=for-the-badge&logo=openai&logoColor=white)" />
  <img src="[https://img.shields.io/badge/Distributed_Systems-0E7490?style=for-the-badge&logo=apachekafka&logoColor=white](https://img.shields.io/badge/Distributed_Systems-0E7490?style=for-the-badge&logo=apachekafka&logoColor=white)" />
</div>

<br/>

### ⚡ Core Architecture & Systems

| 🟢 Java & Spring Ecosystem | 🟣 Python & AI Engineering |
| :--- | :--- |
| • **Spring Boot** & Microservices Architecture | • **FastAPI** & High-Performance Async APIs |
| • **Multi-threading**, Concurrency & JVM Tuning | • **LLM Integration**, RAG & Intelligent Agents |
| • Event-Driven Systems & REST/gRPC APIs | • **Machine Learning** & Data Pipelines |

<br/>

### 🔄 Backend + AI System Pipeline

```mermaid
flowchart LR
    Client([Client / App]) --> Gateway[API Gateway<br/>Java / Spring]
    Gateway --> Broker[(Message Queue<br/>Kafka / RabbitMQ)]
    Broker --> AI[AI Inference Engine<br/>Python / PyTorch / LLM]
    AI --> DB[(Databases & Vector Stores<br/>PostgreSQL • Redis • Vector DB)]

    style Gateway fill:#0D1117,stroke:#06B6D4,stroke-width:2px,color:#fff
    style Broker fill:#0D1117,stroke:#1D4ED8,stroke-width:2px,color:#fff
    style AI fill:#0D1117,stroke:#7C3AED,stroke-width:2px,color:#fff
    style DB fill:#0D1117,stroke:#3B82F6,stroke-width:2px,color:#fff
