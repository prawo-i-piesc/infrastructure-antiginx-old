<div align="center">

# `Old Antiginx Infrastructure`

This repository contains the legacy infrastructure configuration for Antiginx. It is based on Docker Compose and is preserved here for archival and reference purposes.

![Docker Compose](https://img.shields.io/badge/Docker_Compose-2496ED?style=flat-square&logo=docker&logoColor=white)
[![License: MIT](https://img.shields.io/badge/License-MIT-A3BE8C?style=flat-square)](../LICENSE)

</div>

<br>

### 🌍 Old Infra 🌍

Below is the directory structure of the legacy Antiginx infrastructure. The environment is composed of modular, decoupled services, including the core application stack (Frontend, Backend, and Engine), essential data services (PostgreSQL and RabbitMQ), and a test target application (OWASP Juice Shop). Each component is managed by its own `docker-compose.yml` file and communicates over a shared Docker network.

<br>

```text
.
├── .env.example
├── .gitignore
├── LICENSE
├── antiginx/
│   ├── backend/
│   │   └── docker-compose.yml
│   ├── engine/
│   │   └── docker-compose.yml
│   └── frontend/
│       └── docker-compose.yml
├── data/
│   ├── postgres/
│   │   └── docker-compose.yml
│   └── rabbitmq/
│       └── docker-compose.yml
└── test-app/
    └── juice-shop/
        └── docker-compose.yml
```

<br>

---

<div align="center">

### 📜 Licence 📜

The project is available under license [MIT](../LICENSE).

Copyright © 2026 [Prawo i Pięść](https://github.com/prawo-i-piesc)

</div>
