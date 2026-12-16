<div align="center">

# Rajashri Patil

**Enterprise Java Full-Stack Developer & Multi-Tenant SaaS Architect · India**

Building concurrency-safe **Order-to-Cash**, **FinTech Reconciliation**, and **AI-Assisted Supply Chain** systems.

[![LinkedIn-Ready Flagship](https://img.shields.io/badge/Flagship%20Project-FlowOps%20360-4F46E5?style=for-the-badge)](https://github.com/rajashri-patil-01/flowops-360)
[![Java 21](https://img.shields.io/badge/Java-21-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)](https://github.com/rajashri-patil-01/flowops-360)
[![Spring Boot](https://img.shields.io/badge/Spring%20Boot-3.4-6DB33F?style=for-the-badge&logo=springboot&logoColor=white)](https://github.com/rajashri-patil-01/flowops-360)
[![React 18](https://img.shields.io/badge/React-18-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)](https://github.com/rajashri-patil-01/flowops-360)
[![MySQL 8](https://img.shields.io/badge/MySQL-8.0-4479A1?style=for-the-badge&logo=mysql&logoColor=white)](https://github.com/rajashri-patil-01/flowops-360)
[![FastAPI](https://img.shields.io/badge/FastAPI-Scikit--Learn-009688?style=for-the-badge&logo=fastapi&logoColor=white)](https://github.com/rajashri-patil-01/flowops-360)
[![AWS Cloud](https://img.shields.io/badge/AWS-ECS%20%7C%20RDS%20%7C%20S3-232F3E?style=for-the-badge&logo=amazonaws&logoColor=FF9900)](https://github.com/rajashri-patil-01/flowops-360)

</div>

---

### Flagship Architecture: [FlowOps 360](https://github.com/rajashri-patil-01/flowops-360)

> **Multi-Tenant Enterprise Order-to-Cash, Inventory Fulfillment & FinTech Platform**

| Engineering Pillar | Real Implementation |
| --- | --- |
| **Concurrency & Consistency** | `PESSIMISTIC_WRITE` (`FOR UPDATE`) stock reservations preventing concurrent overselling + scheduled TTL expiry release |
| **Event-Driven Reliability** | **Transactional Outbox** pattern with **RabbitMQ** retry & Dead Letter Queues (`DLQ`) + idempotent event consumers |
| **FinTech & Tax Billing** | Idempotent payments (`Idempotency-Key`), HMAC webhook verification, full/partial refunds, OpenPDF tax invoices, and CSV bank reconciliation |
| **Enterprise Security & SaaS** | Multi-tenant isolation, 7 RBAC roles, JWT access + rotating refresh token revocation, rate limiting, and audit trails |
| **AI Intelligence Sidecar** | **Python FastAPI + Scikit-learn** chronological Ridge demand forecasting, stock depletion alerts & modified Z-score payment anomaly detection |
| **Cloud & CI/CD** | **GitHub Actions** (`Maven` + `Vitest` + `Pytest` + `Trivy`), **Docker Compose**, **Nginx**, **Prometheus/Grafana**, and **AWS ECS Fargate** IaC |

---

### Technical Toolkit

- **Backend & Messaging:** `Java 21` · `Spring Boot 3.4` · `Spring Security` · `Hibernate / JPA` · `Flyway` · `RabbitMQ` · `OpenPDF`
- **Frontend & Design Systems:** `React 18` · `Tailwind CSS` · `React Router` · `Axios` · `Recharts` · `Vitest` · `React Testing Library`
- **Databases & Caching:** `MySQL 8.0` · `Redis 7.4` · `HikariCP`
- **Data Science & ML:** `Python 3.12` · `FastAPI` · `Pandas` · `NumPy` · `Scikit-learn` · `Pytest`
- **DevOps & Cloud:** `Docker` · `Nginx` · `GitHub Actions` · `AWS (ECS, RDS, ElastiCache, Amazon MQ, ECR, S3, CloudFront)`
