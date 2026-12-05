# José Everson

**Cloud Infrastructure, SRE & DevOps** · Estudante de Engenharia de Software (UPE)

Projeto, automatizo e opero ambientes de infraestrutura em nuvem com foco em confiabilidade, observabilidade e engenharia de plataforma, unindo operação de sistemas Linux a uma base prática de desenvolvimento backend.

### Atuação Atual — Cluster Tiamat (UPE / UFPE / CNPq)
Pesquisa aplicada e TCC focados na construção e operação de uma nuvem privada hiperconvergente e observável:
- **Nuvem Privada & IaC:** implantação automatizada de OpenStack com Kolla-Ansible sobre Debian Linux e Podman, virtualização KVM e Octavia OVN.
- **Armazenamento & Redes:** operação de cluster Ceph (Erasure Coding e pools replicados em SSD/HDD) e redes definidas por software (OVN, VLANs, bonding e LACP 802.3ad).
- **Platform Engineering:** provisionamento de clusters Kubernetes via OpenStack Magnum com Cluster API (CAPI) e K3s.
- **Observabilidade & AIOps:** telemetria com OpenTelemetry, Prometheus e Grafana integrada a automação com LLM + RAG para diagnóstico de incidentes e redução de toil.

### Stack Técnica

| Área | Tecnologias |
| :--- | :--- |
| **Cloud & Infraestrutura** | OpenStack, Kolla-Ansible, Linux (Debian / Arch), KVM, Ceph, OVN, VLANs, LACP, Nginx |
| **Containers & Orquestração** | Kubernetes (Magnum / CAPI / K3s), Docker, Docker Compose, Podman |
| **Automação & Observabilidade** | Ansible, OpenTelemetry, Prometheus, Grafana, Bash, Git, GitHub |
| **Backend & Dados** | TypeScript, Node.js (Express / NestJS), Java, Python, PostgreSQL, Prisma, Redis, REST APIs |

### Projetos em Destaque

- **[Velo — Ecossistema de Microsserviços & API Gateway](https://github.com/Everson715/Velo-infra):** arquitetura distribuída containerizada com **Nginx API Gateway** (`X-Correlation-ID`, rate limiting e WebSocket), **isolamento de redes Docker** (`public-net`, `internal-net`, `db-net`), **Database-per-Service** (PostgreSQL + Redis), autenticação **JWT RS256/JWKS** com RBAC e testes E2E.
  - *Serviços:* [`identity-driver`](https://github.com/Everson715/Velo-identity-driver-service) (PHP/Laravel) · [`trip-matching`](https://github.com/Everson715/Velo-trip-matching-service) (NestJS/Prisma) · [`tracking-telemetry`](https://github.com/Everson715/Velo-tracking-telemetry-service) (Fastify/WebSocket/Redis) · [`payment-finance`](https://github.com/Everson715/Velo-payment-finance-service) (Java/Spring Boot) · [`review-rating`](https://github.com/Everson715/Velo-review-rating-service) (NestJS) · [`mobile-app`](https://github.com/Everson715/Velo-mobile-app) (React Native/Expo)
- **[Otto Stock Backend](https://github.com/Everson715/Otto-stock-backend) ([Otto Stock Frontend](https://github.com/Everson715/Otto-stock-frontend)):** sistema de gestão clínica e controle de estoque containerizado com Docker multi-stage, Docker Compose, Nginx reverse proxy, Node.js/TypeScript, PostgreSQL, RBAC/JWT e testes com Vitest/Supertest.
- **[SSRF](https://github.com/Everson715/SSRF):** estudo prático e demonstração de segurança de sistemas focada em Server-Side Request Forgery.

### Contato
- **LinkedIn:** [linkedin.com/in/jose-everson](https://www.linkedin.com/in/jose-everson/)
