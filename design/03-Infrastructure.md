# PHẦN C: INFRASTRUCTURE

## C.1 Kiến Trúc Hạ Tầng (Infrastructure Architecture)

### C.1.1 Sơ Đồ Hạ Tầng Tổng Quan

```
┌─────────────────────────────────────────────────────────────────────┐
│                         Production Environment                      │
│                                                                     │
│  ┌─────────────────────────────────────────────────────────────┐    │
│  │                    Load Balancer (Nginx/ALB)                │    │
│  │              (SSL Termination, Rate Limiting)               │    │
│  └──────────────────────────┬──────────────────────────────────┘    │
│                             │                                       │
│  ┌──────────────────────────▼──────────────────────────────────┐    │
│  │                    API Gateway (Kong)                       │    │
│  │              (Routing, Auth, Rate Limiting)                 │    │
│  └──────────────────────────┬──────────────────────────────────┘    │
│                             │                                       │
│  ┌──────────────┬───────────┼───────────┬──────────────┬─────────┐  │
│  │              │           │           │              │         │  │
│  ▼              ▼           ▼           ▼              ▼         ▼  │
│ ┌────────┐  ┌────────┐  ┌────────┐  ┌────────┐  ┌────────┐  ┌────────┐
│ │ App    │  │ Credit │  │Approval│  │White/  │  │ Loan   │  │Notif   │
│ │ Svc    │  │ Scoring│  │ Svc    │  │Black   │  │ Mgmt   │  │Svc     │
│ │(x3)    │  │ Svc(x2)│  │ Svc(x2)│  │List Svc│  │Svc(x3) │  │(x2)    │
│ └───┬────┘  └───┬────┘  └───┬────┘  └───┬────┘  └───┬────┘  └───┬────┘
│     │           │           │           │           │           │     │
│  ┌──▼───┐   ┌───▼───┐   ┌───▼───┐   ┌───▼───┐   ┌───▼───┐   ┌───▼───┐
│  │app_db│   │credit │   │approval│   │list_db│   │loan_db│   │notif  │
│  │(PG)  │   │_db(PG)│   │_db(PG)│   │(PG)   │   │(PG)   │   │_db(PG)│
│  │Master │   │Master │   │Master │   │Master │   │Master │   │Master │
│  │+Replica│  │+Replica│  │+Replica│  │+Replica│  │+Replica│  │+Replica│
│  └───────┘   └───────┘   └───────┘   └───────┘   └───────┘   └───────┘
│                                                                     │
│  ┌─────────────────────────────────────────────────────────────┐    │
│  │              Message Queue (Kafka Cluster)                  │    │
│  │              (3 brokers, replication factor 3)              │    │
│  └─────────────────────────────────────────────────────────────┘    │
│                                                                     │
│  ┌─────────────────────────────────────────────────────────────┐    │
│  │              Cache Layer (Redis Cluster)                    │    │
│  │              (3 nodes, master-slave)                        │    │
│  └─────────────────────────────────────────────────────────────┘    │
│                                                                     │
│  ┌─────────────────────────────────────────────────────────────┐    │
│  │              Monitoring Stack                               │    │
│  │  Prometheus → Grafana → Alertmanager → PagerDuty            │    │
│  │  ELK Stack (Elasticsearch, Logstash, Kibana)                │    │
│  │  Jaeger (Distributed Tracing)                               │    │
│  └─────────────────────────────────────────────────────────────┘    │
└─────────────────────────────────────────────────────────────────────┘

External:
  ┌────────────────┐  ┌──────────────┐  ┌─────────────────┐
  │ Core Banking   │  │ Credit       │  │ CIC             │
  │ (Ledger,       │  │ Scoring      │  │ (Credit Info    │
  │  Salary Data)  │  │ System       │  │  Center)        │
  └────────────────┘  └──────────────┘  └─────────────────┘
```

### C.1.2 Môi Trường (Environments)

| Môi trường | Mục đích | Cấu hình | Access |
|-----------|---------|---------|--------|
| **Development** | Phát triển hàng ngày | Docker Compose, local DB | Developers |
| **Staging** | Kiểm thử trước release | Gần giống production | QA, Dev |
| **Production** | Sản phẩm chính thức | HA, auto-scaling | Ops, Admin |

---

## C.2 Containerization & Orchestration

### C.2.1 Docker Configuration

```dockerfile
# Ví dụ: application-service
FROM python:3.11-slim
WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY . .
EXPOSE 8000
CMD ["uvicorn", "main:app", "--host", "0.0.0.0", "--port", "8000"]
```

### C.2.2 Kubernetes Deployment

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: application-service
  namespace: micro-lending
spec:
  replicas: 3
  selector:
    matchLabels:
      app: application-service
  template:
    metadata:
      labels:
        app: application-service
    spec:
      containers:
      - name: application-service
        image: registry.example.com/application-service:v1.0.0
        ports:
        - containerPort: 8000
        resources:
          requests:
            memory: "256Mi"
            cpu: "250m"
          limits:
            memory: "512Mi"
            cpu: "500m"
        livenessProbe:
          httpGet:
            path: /health
            port: 8000
          initialDelaySeconds: 30
          periodSeconds: 10
        readinessProbe:
          httpGet:
            path: /ready
            port: 8000
          initialDelaySeconds: 5
          periodSeconds: 5
        env:
        - name: DATABASE_URL
          valueFrom:
            secretKeyRef:
              name: app-db-secret
              key: url
        - name: REDIS_URL
          valueFrom:
            secretKeyRef:
              name: redis-secret
              key: url
---
apiVersion: v1
kind: Service
metadata:
  name: application-service
  namespace: micro-lending
spec:
  selector:
    app: application-service
  ports:
  - port: 80
    targetPort: 8000
---
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: application-service-hpa
  namespace: micro-lending
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: application-service
  minReplicas: 2
  maxReplicas: 10
  metrics:
  - type: Resource
    resource:
      name: cpu
      target:
        type: Utilization
        averageUtilization: 70
  - type: Resource
    resource:
      name: memory
      target:
        type: Utilization
        averageUtilization: 80
```

### C.2.3 Auto-scaling Criteria

| Metric | Threshold | Action |
|--------|-----------|--------|
| CPU | > 70% | Thêm instance |
| Memory | > 80% | Thêm instance |
| Response time | > 2s | Scale up |
| Min instances | 2 | Không giảm dưới |
| Max instances | 10 | Không tăng trên |

---

## C.3 CI/CD Pipeline

### C.3.1 Pipeline Stages

```
Git Push (main branch)
  ↓
Stage 1: Lint & Format (2 min)
  ├─ Run: eslint, pylint, black
  └─ Fail on: Any errors
  ↓
Stage 2: Unit Tests (5 min)
  ├─ Run: pytest, jest with coverage
  ├─ Fail on: Coverage < 80%, tests fail
  └─ Output: Coverage report
  ↓
Stage 3: Security Scan (3 min)
  ├─ Run: SonarQube, Snyk, dependency check
  ├─ Fail on: Critical/High vulnerabilities
  └─ Output: Security report
  ↓
Stage 4: Integration Tests (10 min)
  ├─ Run: API tests with test DB
  └─ Fail on: Test fails
  ↓
Stage 5: Build Docker Image (3 min)
  ├─ Run: docker build
  ├─ Fail on: Build error
  └─ Output: Image tag
  ↓
Stage 6: Push to Registry (2 min)
  ├─ Run: docker push
  └─ Output: Image in registry
  ↓
Stage 7: Deploy to Dev (5 min)
  ├─ Run: kubectl apply
  └─ Verify: Smoke tests
  ↓
Stage 8: Deploy to Staging (5 min)
  ├─ Run: kubectl apply
  └─ Verify: E2E tests + Performance tests
  ↓
Stage 9: Manual Approval
  ├─ Release Manager approval
  └─ Gate: All checks pass
  ↓
Stage 10: Deploy to Production (10 min)
  ├─ Run: kubectl apply (rolling update)
  └─ Verify: Smoke tests + Monitoring
```

### C.3.2 CI/CD Tools

```
CI/CD:        GitLab CI / GitHub Actions / Jenkins
Container:    Docker
Registry:     Harbor / ECR / GCR
Orchestration: Kubernetes (EKS/GKE/AKS)
IaC:          Terraform / CloudFormation
Secrets:      HashiCorp Vault / AWS Secrets Manager
```

---

## C.4 Monitoring & Observability

### C.4.1 Monitoring Stack

```
Application Metrics
  ↓
Prometheus (Metrics collection)
  ↓
Grafana (Visualization & Dashboards)
  ↓
Alertmanager → PagerDuty (Alerting)

Logs
  ↓
Filebeat → Logstash → Elasticsearch → Kibana (ELK Stack)

Tracing
  ↓
Jaeger / Zipkin (Distributed tracing)
```

### C.4.2 Metrics Cần Theo Dõi

| Loại | Metrics | Threshold |
|------|---------|-----------|
| **Performance** | Response time (p50, p95, p99) | p99 < 2s |
| **Performance** | Request rate | - |
| **Performance** | Error rate | < 1% |
| **Resource** | CPU usage | < 70% |
| **Resource** | Memory usage | < 80% |
| **Resource** | Disk space | > 10% free |
| **Database** | Connection pool | < 90% |
| **Database** | Query latency | < 100ms |
| **Cache** | Hit rate | > 80% |
| **Business** | Credit scoring success rate | > 95% |
| **Business** | Approval rate | - |
| **Business** | Payment success rate | > 99% |

### C.4.3 Alert Thresholds

| Alert | Threshold | Action |
|-------|-----------|--------|
| High Error Rate | > 1% | 🔴 Page on-call |
| High Response Time | p99 > 3s | 🟡 Investigate |
| DB Connection Pool | > 90% | 🟡 Scale DB |
| Disk Space | < 10% | 🟡 Alert ops |
| Credit Scoring Failure | > 5% | 🟡 Review config |
| Approval Failure | > 5% | 🟡 Review config |
| Payment Failure | > 1% | 🔴 Page on-call |
| Uptime | < 99.5% | 🔴 Page on-call |

### C.4.4 Logging Format

```json
{
  "timestamp": "2024-08-13T10:30:00Z",
  "level": "INFO",
  "service": "approval-service",
  "message": "Application approved",
  "customer_id": "cust_123",
  "application_id": "app_456",
  "approver": "user_789",
  "request_id": "req_xyz",
  "duration_ms": 150
}
```

---

## C.5 Bảo Mật Hạ Tầng

### C.5.1 Network Security

```
┌─────────────────────────────────────────────┐
│              Internet                       │
└──────────────────┬──────────────────────────┘
                   │
┌──────────────────▼──────────────────────────┐
│         WAF (Web Application Firewall)      │
│         (DDoS protection, OWASP rules)      │
└──────────────────┬──────────────────────────┘
                   │
┌──────────────────▼──────────────────────────┐
│         Load Balancer (HTTPS/TLS 1.2+)      │
└──────────────────┬──────────────────────────┘
                   │
┌──────────────────▼──────────────────────────┐
│         Private VPC / Subnet                │
│         (Services, DB, Cache, MQ)           │
│         - Security Groups                   │
│         - Network ACLs                      │
│         - No public access to DB            │
└─────────────────────────────────────────────┘
```

### C.5.2 Secrets Management

| Loại Secret | Lưu Trữ | Access |
|-----------|--------|--------|
| Database passwords | Vault / Secrets Manager | IAM roles |
| API keys | Environment variables (CI/CD secrets) | Encrypted |
| Credit Scoring/CIC credentials | Vault | Restricted access |
| JWT signing keys | Vault | Restricted access |
| Encryption keys | KMS | IAM roles |

### C.5.3 Security Scanning

```
CI/CD Pipeline:
  ├─ SAST: SonarQube, Snyk
  ├─ Dependency scanning: npm audit, pip safety
  ├─ Container scanning: Trivy, Clair
  ├─ Secrets scanning: git-secrets, truffleHog
  └─ OWASP Top 10 scan

Production:
  ├─ WAF rules
  ├─ Penetration testing (quarterly)
  ├─ Vulnerability scanning (weekly)
  └─ Security audit (annual)
```

---

## C.6 Disaster Recovery

### C.6.1 RTO/RPO Targets

| Scenario | RTO | RPO |
|----------|-----|-----|
| **Server failure** | 5 min | 0 (replicas) |
| **Database failure** | 15 min | 1 min |
| **Regional outage** | 1 hour | 15 min |
| **Complete failure** | 4 hours | 1 hour |

### C.6.2 Backup Strategy

```
Production Database
  ↓
Daily full backup (1 AM UTC)
  ├─ Store in S3 (regional)
  ├─ Encrypt with KMS
  └─ Test restore weekly

Continuous replication
  ├─ Standby database (different region)
  ├─ Real-time sync
  └─ RPO: 0 (almost no data loss)

Point-in-time recovery
  ├─ Transaction logs (7 days)
  ├─ Restore to any point in time
  └─ Testing: Monthly DR drill
```

### C.6.3 Failover Procedure

```
1. Detect failure (health check fails)
2. Alert operations team
3. Promote read replica to master
4. Update DNS/connection strings
5. Verify data consistency
6. Monitor metrics
7. Post-incident review
```

---
