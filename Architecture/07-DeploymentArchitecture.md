# Kiến Trúc Triển Khai (Deployment Architecture)

## 1. Tổng Quan

Tài liệu này mô tả kiến trúc triển khai của hệ thống Micro Lending, bao gồm hạ tầng, containerization, orchestration, CI/CD pipeline, và disaster recovery.

## 2. Kiến Trúc Hạ Tầng (Infrastructure Architecture)

### 2.1 Sơ Đồ Hạ Tầng Tổng Quan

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

### 2.2 Môi Trường (Environments)

| Môi trường | Mục đích | Cấu hình | Access |
|-----------|---------|---------|--------|
| **Development** | Phát triển hàng ngày | Docker Compose, local DB | Developers |
| **Staging** | Kiểm thử trước release | Gần giống production | QA, Dev |
| **Production** | Sản phẩm chính thức | HA, auto-scaling | Ops, Admin |

## 3. Containerization & Orchestration

### 3.1 Docker Configuration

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

**Quality Gates:**
- Image size < 500MB
- No secrets in image
- Latest base image
- CVE scanning passed

### 3.2 Kubernetes Deployment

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

### 3.3 Auto-scaling Criteria

| Metric | Threshold | Action |
|--------|-----------|--------|
| CPU | > 70% | Thêm instance |
| Memory | > 80% | Thêm instance |
| Response time | > 2s | Scale up |
| Min instances | 2 | Không giảm dưới |
| Max instances | 10 | Không tăng trên |

## 4. CI/CD Pipeline

### 4.1 Pipeline Stages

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

### 4.2 CI/CD Tools

```
CI/CD:        GitLab CI / GitHub Actions / Jenkins
Container:    Docker
Registry:     Harbor / ECR / GCR
Orchestration: Kubernetes (EKS/GKE/AKS)
IaC:          Terraform / CloudFormation
Secrets:      HashiCorp Vault / AWS Secrets Manager
```

## 5. Bảo Mật Hạ Tầng

### 5.1 Network Security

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

### 5.2 Secrets Management

| Loại Secret | Lưu Trữ | Access |
|-----------|--------|--------|
| Database passwords | Vault / Secrets Manager | IAM roles |
| API keys | Environment variables (CI/CD secrets) | Encrypted |
| Credit Scoring/CIC credentials | Vault | Restricted access |
| JWT signing keys | Vault | Restricted access |
| Encryption keys | KMS | IAM roles |

### 5.3 Security Scanning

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

## 6. Disaster Recovery

### 6.1 RTO/RPO Targets

| Scenario | RTO | RPO |
|----------|-----|-----|
| **Server failure** | 5 min | 0 (replicas) |
| **Database failure** | 15 min | 1 min |
| **Regional outage** | 1 hour | 15 min |
| **Complete failure** | 4 hours | 1 hour |

### 6.2 Backup Strategy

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

### 6.3 Failover Procedure

```
1. Detect failure (health check fails)
2. Alert operations team
3. Promote read replica to master
4. Update DNS/connection strings
5. Verify data consistency
6. Monitor metrics
7. Post-incident review
```

## 7. Deployment Strategy

### 7.1 Rolling Update

```
Old Version: [Pod 1] [Pod 2] [Pod 3]
New Version: [Pod 1] [Pod 2] [Pod 3]

Step 1: Deploy new pod → [Pod 1'] [Pod 2] [Pod 3]
Step 2: Remove old pod → [Pod 1'] [Pod 2'] [Pod 3]
Step 3: Deploy new pod → [Pod 1'] [Pod 2'] [Pod 3']
Step 4: Remove old pod → [Pod 1'] [Pod 2'] [Pod 3']

Zero downtime deployment
```

### 7.2 Blue-Green Deployment

```
Blue (Current): [Pod 1] [Pod 2] [Pod 3]
Green (New):    [Pod 1'] [Pod 2'] [Pod 3']

1. Deploy Green environment
2. Run smoke tests on Green
3. Switch traffic to Green
4. Keep Blue for rollback
5. Remove Blue after verification
```

### 7.3 Canary Deployment

```
1. Deploy 5% traffic to new version
2. Monitor metrics (2 weeks)
3. Increase to 25% → 50% → 75%
4. Full deployment at 100%
5. Rollback if issues detected
```

## 8. Environment Configuration

### 8.1 Environment Matrix

| Cấu hình | Development | Staging | Production |
|----------|------------|---------|------------|
| **Log level** | DEBUG | INFO | WARN |
| **Debug mode** | true | false | false |
| **Database** | Local PostgreSQL | RDS PostgreSQL | RDS PostgreSQL HA |
| **Redis** | Local | ElastiCache | ElastiCache Cluster |
| **Kafka** | Local | MSK | MSK Cluster |
| **API Gateway** | Local Kong | Kong | Kong HA |
| **Rate limiting** | Thấp | Trung bình | Cao |
| **Encryption** | Disabled | Enabled | Enabled |
| **Monitoring** | Basic | Full | Full + Alerting |

### 8.2 Deployment Checklist

- [ ] Docker image built & scanned
- [ ] Kubernetes manifests validated
- [ ] Secrets configured in Vault
- [ ] Database migrations run
- [ ] Health checks passed
- [ ] Monitoring configured
- [ ] Backup verified
- [ ] Rollback plan ready