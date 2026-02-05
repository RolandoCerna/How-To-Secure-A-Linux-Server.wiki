# Architecture Diagram – POC

```mermaid
flowchart LR
  User[User] --> UI[Web UI]
  UI --> API[Backend API]
  API --> DB[(Database)]