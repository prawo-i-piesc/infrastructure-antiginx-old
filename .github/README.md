<div align="center">

# `Old Antiginx Infrastructure`

This repository contains the legacy infrastructure configuration for Antiginx. It is based on Docker Compose and is preserved here for archival and reference purposes.

[![License](https://img.shields.io/github/license/Kogut01/dotfiles?style=flat-square&color=A3BE8C)](../LICENSE)
[![Docker Compose](https://img.shields.io/badge/Docker_Compose-313638?style=flat-square&logo=docker&logoColor=white)](docker-compose.yml)

</div>

<br>

<div align="center">

### 🌍 Old Infra 🌍

Below is the directory structure of the legacy Antiginx infrastructure. The environment is composed of modular, decoupled services, including the core application stack (Frontend, Backend, and Engine), essential data services (PostgreSQL and RabbitMQ), and a test target application (OWASP Juice Shop). Each component is managed by its own `docker-compose.yml` file and communicates over a shared Docker network.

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

</div>

---

<div align="center">

### 📜 Licence 📜

The project is available under license [MIT](../LICENSE).

Copyright © 2026 [Prawo i Pięść](https://github.com/prawo-i-piesc)

</div>
