# Quality Gate Design - Hệ Thống Micro Lending

## 1. Tổng Quan

Quality Gate Design định nghĩa các tiêu chí chất lượng, quy trình kiểm thử, và chuẩn mực thiết kế phần mềm cho hệ thống Micro Lending. Hệ thống cung cấp hai sản phẩm cho khách hàng cá nhân **đang đi làm hưởng lương** và **là khách hàng hiện hữu của ngân hàng**: **Tín chấp (Unsecured Loan)** và **Thấu chi (Overdraft)**. Mục tiêu đảm bảo mã nguồn, kiến trúc, và sản phẩm đạt tiêu chuẩn cao trước khi release.

---

## 2. Code Quality Gates

### 2.1 Tiêu Chí Chất Lượng Mã (Code Quality Metrics)

| Chỉ số | Target | Tool | Action |
|-------|--------|------|--------|
| **Code Coverage** | ≥ 80% | pytest/jest/coverage | ❌ Fail nếu < 80% |
| **Cyclomatic Complexity** | ≤ 10 | SonarQube/pylint | ❌ Fail nếu > 10 |
| **Duplication** | ≤ 5% | SonarQube | ⚠️ Warning nếu > 5% |
| **Code Smell** | 0 | SonarQube | ⚠️ Warning nếu > 0 |
| **Security Bugs** | 0 | SonarQube Security | ❌ Fail nếu > 0 |
| **Maintainability Index** | ≥ 70 | SonarQube | ❌ Fail nếu < 70 |

### 2.2 Coding Standards

**Backend (Python/Django):**
```
- PEP 8 compliance (Black formatter)
- Type hints bắt buộc (mypy validation)
- Docstring cho tất cả functions/classes
- No hardcoded credentials/secrets
- Max line length: 100 characters
```

**Backend (Node.js/Express):**
```
- ESLint + Prettier
- JSDoc comments bắt buộc
- No var, chỉ dùng const/let
- Async/await, không callback hell
- No console.log trong production code
```

**Frontend (React/React Native):**
```
- ESLint + Prettier
- PropTypes hoặc TypeScript required
- Functional components + hooks
- Component file size < 500 lines
- Extract reusable components
```

### 2.3 Naming Conventions

| Loại | Convention | Ví dụ | Tool |
|------|-----------|------|------|
| Files | snake_case | `credit_score_service.py`, `approval_handler.js` | SonarQube |
| Classes | PascalCase | `CreditScoreCalculator`, `ApprovalProcessor` | Linter |
| Functions | camelCase | `calculateCreditScore()`, `evaluateRules()` | Linter |
| Constants | UPPER_SNAKE_CASE | `MAX_LOAN_AMOUNT`, `MAX_TERM_YEARS` | Linter |
| Booleans | is/has prefix | `isBlacklisted`, `hasStablePayment` | Convention |

### 2.4 Code Review Requirements

**Mandatory Checks:**
- [ ] Tối thiểu 2 approved reviews (1 tech lead)
- [ ] All comments phải được resolve
- [ ] SonarQube quality gate pass
- [ ] Không có merge conflicts
- [ ] Commit message follow convention: `[TICKET-ID] Description`

**Review Criteria:**
1. ✅ Mã nguồn tuân thủ coding standards
2. ✅ Logic đúng, không có bug tiềm ẩn
3. ✅ Performance tốt, không có N+1 query
4. ✅ Bảo mật: Không có SQL injection, XSS, CSRF
5. ✅ Có test coverage
6. ✅ Documentation hoàn chỉnh

---

## 3. Testing Quality Gates

### 3.1 Test Coverage Requirements

| Module | Min Coverage | Acceptance |
|--------|------------|-----------|
| **Credit Scoring Integration** | 95% | ❌ Fail < 95% |
| **Loan Engine (Tín chấp + Thấu chi)** | 90% | ❌ Fail < 90% |
| **Approval System** | 95% | ❌ Fail < 95% |
| **White/Black List** | 90% | ❌ Fail < 90% |
| **Loan Management** | 90% | ❌ Fail < 90% |
| **Notifications** | 80% | ❌ Fail < 80% |
| **Utilities** | 70% | ⚠️ Warning < 70% |
| **Overall** | 80% | ❌ Fail < 80% |

### 3.2 Testing Strategy

**Unit Tests:**
```
- Framework: pytest (Python), jest (Node.js)
- Coverage tool: coverage.py, nyc
- Run: Tất cả PRs phải pass unit tests
- Requirement: ≥ 80% code coverage
- Speed: Tất cả tests < 5 phút
```

**Integration Tests:**
```
- Test API endpoints kết nối database
- Test third-party integrations (Credit Scoring, CIC, Core Banking)
- Mock external services
- Database: Use test database (SQLite/PostgreSQL test instance)
- Speed: < 15 phút
```

**E2E Tests:**
```
- Framework: Selenium/Cypress (Web), Appium (Mobile)
- Test critical user journeys:
  - Đăng ký tín chấp → Chấm điểm → Phê duyệt → Giải ngân → Trả nợ
  - Đăng ký thấu chi → Chấm điểm → Phê duyệt → Kích hoạt → Sử dụng → Trả nợ
  - Kiểm tra danh sách đen → Từ chối
  - Đề xuất nâng hạn mức → Chấp nhận
- Run: Nightly builds
- Environment: Staging
- Speed: < 30 phút
```

**Performance Tests:**
```
- Load test: 1000 concurrent users
- Response time: < 2 seconds
- Tool: JMeter, k6
- Run: Weekly, staging environment
```

**Security Tests:**
```
- SAST: SonarQube Security, Snyk
- Dependency scanning: npm audit, pip safety
- SQL injection test: SQLmap
- XSS test: Manual + automated
- OWASP Top 10 scan
```

### 3.3 Test Quality Criteria

| Tiêu chí | Yêu cầu | Action |
|---------|--------|--------|
| Test Pass Rate | 100% | ❌ Fail nếu < 100% |
| Test Flakiness | 0% (không có random fail) | ⚠️ Review nếu > 0 |
| Test Execution Time | < 10 phút | ⚠️ Review nếu > 10 phút |
| Test Maintainability | Mã test rõ ràng, DRY | Code review |

### 3.4 Automated Test Pipeline

```
Trigger: Git push → main branch

Stage 1: Lint & Format (2 min)
  ├─ Run: eslint, pylint, black
  ├─ Fail on: Any errors
  └─ Result: ❌ Pass/Fail

Stage 2: Unit Tests (5 min)
  ├─ Run: pytest, jest with coverage
  ├─ Fail on: Coverage < 80%, tests fail
  └─ Result: ❌ Pass/Fail + Coverage report

Stage 3: Security Scan (3 min)
  ├─ Run: SonarQube, dependency check
  ├─ Fail on: Critical/High vulnerabilities
  └─ Result: ❌ Pass/Fail

Stage 4: Integration Tests (10 min)
  ├─ Run: API tests with test DB
  ├─ Fail on: Test fails
  └─ Result: ❌ Pass/Fail

Stage 5: Build (3 min)
  ├─ Run: Docker build, artifact generation
  ├─ Fail on: Build error
  └─ Result: ❌ Pass/Fail

🚀 Quality Gate PASS → Merge allowed
❌ Quality Gate FAIL → Block merge, notify developer
```

---

## 4. Functional Quality Gates

### 4.1 Feature Acceptance Criteria

Mỗi feature phải thỏa mãn:

```gherkin
Scenario: Customer applies for an unsecured loan
  Given customer is an existing bank customer
  And customer is a salaried employee
  And customer is not in the blacklist
  When customer submits loan application
  Then system integrates credit score from Credit Scoring and CIC
  And system calculates limit (max 100M VND) and term (max 7 years)
  And system calculates personalized interest rate
  And system evaluates rules
  And system routes to authority approval
  And loan is disbursed after approval
```

```gherkin
Scenario: Customer in blacklist is rejected
  Given customer is in the blacklist
  When customer submits loan application
  Then system rejects the application
  And system does not proceed to credit scoring
```

### 4.2 Business Logic Validation

| Business Rule | Validation | Test Case |
|---------------|-----------|-----------|
| Max credit limit | Tín chấp & thấu chi ≤ 100M VND | ✅ Test |
| Max term | Tín chấp ≤ 7 năm | ✅ Test |
| Interest rate | Cá nhân hóa theo score (cao → thấp) | ✅ Test |
| DTI check | Vượt ngưỡng → từ chối hoặc hạ hạn mức | ✅ Test |
| Blacklist | Luôn từ chối, bất kể điểm tín dụng | ✅ Test |
| Whitelist | Ưu tiên xử lý, không bỏ qua chấm điểm | ✅ Test |
| Approval | Quy tắc thông qua → phê duyệt theo phân quyền | ✅ Test |
| Authority | Người phê duyệt thiếu phân quyền → không thể phê duyệt | ✅ Test |
| Dual control | Kiểm soát kép cho hạn mức cao | ✅ Test |
| Payment | Idempotency, chỉ xử lý một lần | ✅ Test |
| Early repayment | Không phạt | ✅ Test |
| Limit increase | Chỉ khi thanh toán đúng hạn ổn định | ✅ Test |

### 4.3 Data Validation

**Input Validation (Server-side):**
```
- Customer ID: Tồn tại trong ngân hàng lõi
- Salary: Positive number
- Amount: Positive, ≤ credit limit (100M VND)
- Term: ≤ 7 năm (tín chấp)
- Credit score: Valid range
```

**Output Validation:**
```
- Response structure: Match API spec
- JSON schema validation
- Timestamp format: ISO 8601
- Currency precision: 2 decimal places
```

---

## 5. Performance Quality Gates

### 5.1 API Performance Benchmarks

| Endpoint | Response Time | Throughput |
|----------|--------------|-----------|
| `POST /applications/apply` | < 2000ms | 50 req/s |
| `POST /credit-score/calculate` | < 1000ms | 100 req/s |
| `POST /approvals/evaluate` | < 500ms | 100 req/s |
| `POST /payments/process` | < 1000ms | 100 req/s |
| `GET /schedules/:loan_id` | < 100ms | 1000 req/s |

**Acceptance:** ❌ Fail nếu vượt 20% threshold

### 5.2 Database Performance

| Operation | Max Time | Acceptance |
|----------|----------|-----------|
| Get customer by ID | < 10ms | Index trên ID |
| List applications with filter | < 200ms | Index trên customer_id, status |
| Calculate credit score | < 500ms | Cached |
| Submit loan application | < 1000ms | Async processing |

### 5.3 Frontend Performance

| Metric | Target | Tool |
|--------|--------|------|
| Largest Contentful Paint (LCP) | < 2.5s | Lighthouse |
| First Input Delay (FID) | < 100ms | Lighthouse |
| Cumulative Layout Shift (CLS) | < 0.1 | Lighthouse |
| Page Load Time | < 3s | WebPageTest |
| Bundle Size | < 500KB (gzip) | webpack-bundle-analyzer |

**Lighthouse Score:** ≥ 80 (Performance + Accessibility + Best Practices + SEO)

---

## 6. Security Quality Gates

### 6.1 Security Testing Checklist

- [ ] No hardcoded secrets/API keys
- [ ] No SQL injection vulnerability
- [ ] No XSS vulnerability
- [ ] No CSRF protection
- [ ] No authentication bypass
- [ ] No authorization bypass
- [ ] Secure password hashing (bcrypt, argon2)
- [ ] HTTPS enforced
- [ ] CORS configured properly
- [ ] Rate limiting implemented
- [ ] Input sanitization
- [ ] Output encoding
- [ ] RBAC enforcement cho người phê duyệt
- [ ] Audit log tất cả hành động phê duyệt

### 6.2 Dependency Vulnerability Scan

```bash
# Python
pip install safety
safety check --json

# Node.js
npm audit

# Docker images
trivy image <image>

Action: ❌ Fail nếu Critical/High vulnerabilities
```

### 6.3 Static Analysis Security Testing (SAST)

**Tools:**
- SonarQube Security
- Snyk
- OWASP Dependency-Check

**Fail Criteria:**
- Critical issues: ≥ 1 → ❌ Block merge
- High issues: ≥ 5 → ❌ Block merge
- Medium issues: ≥ 10 → ⚠️ Warning

### 6.4 Secrets Management

| Loại Secret | Lưu Trữ | Access |
|-----------|--------|--------|
| Database passwords | AWS Secrets Manager / HashiCorp Vault | IAM roles |
| API keys | Environment variables (CI/CD secrets) | Encrypted |
| Credit Scoring/CIC credentials | Vault | Restricted access |
| Tokens | In-memory (không log) | Secure |

**Validation:**
```bash
# Scan for secrets in code
git-secrets --scan
truffleHog scan

Result: ❌ Fail nếu tìm thấy secrets
```

---

## 7. Documentation Quality Gates

### 7.1 Documentation Requirements

| Loại Doc | Requirement | Acceptance |
|---------|------------|-----------|
| **API Documentation** | OpenAPI/Swagger spec | Bắt buộc |
| **Code Comments** | Docstring cho functions/classes | ≥ 80% |
| **README** | Setup, running, deployment instructions | Bắt buộc |
| **Architecture Decisions** | ADR (Architecture Decision Records) | Per major feature |
| **Runbook** | Incident response procedures | Bắt buộc |
| **Deployment Guide** | Step-by-step deployment | Bắt buộc |

### 7.2 API Documentation Standard

```yaml
# OpenAPI 3.0 spec required
openapi: 3.0.0
paths:
  /applications/apply:
    post:
      summary: "Submit loan application"
      tags:
        - "Applications"
      parameters:
        - name: "amount"
          in: "query"
          required: true
          schema:
            type: "integer"
      responses:
        '200':
          description: "Loan application submitted"
          content:
            application/json:
              schema:
                type: "object"
                properties:
                  application_id:
                    type: "string"
                  status:
                    type: "string"
```

---

## 8. Compliance Quality Gates

### 8.1 Regulatory Compliance Checks

| Requirement | Validation | Frequency |
|------------|-----------|-----------|
| **Data Protection** | Encryption at rest & in transit | Per release |
| **Audit Logging** | All transactions logged with user/time | Per release |
| **Liquidity** | Financial calculation accuracy | Weekly |
| **Luật ngân hàng Việt Nam** | Tuân thủ pháp lý | Per release |

### 8.2 Audit Trail Requirements

Tất cả các action quan trọng phải log:
```sql
INSERT INTO audit_logs (
  customer_id, 
  action, 
  resource, 
  timestamp, 
  ip_address, 
  user_agent, 
  result
) VALUES (...)
```

**Actions cần log:**
- Loan application/approval/rejection
- Loan disbursement
- Overdraft activation
- Payment processing
- White/Black list management
- Limit increase proposal
- Admin actions
- Data access (sensitive data)

---

## 9. Release Quality Gates

### 9.1 Pre-Release Checklist

- [ ] All automated tests pass (100% pass rate)
- [ ] Code review approved by 2 reviewers
- [ ] No P0/P1 bugs open
- [ ] No security vulnerabilities
- [ ] Performance tests pass
- [ ] Regression tests pass
- [ ] Staging environment tested
- [ ] Documentation updated
- [ ] Changelog updated
- [ ] Release notes prepared
- [ ] Rollback plan prepared
- [ ] Monitoring/alerting ready

### 9.2 Release Approval Workflow

```
Developer → Code Review → QA Testing → Staging → 
Release Manager Approval → Production Deployment
```

**SLA:**
- Code review: < 24 hours
- QA testing: < 48 hours
- Release approval: < 4 hours

### 9.3 Post-Release Monitoring

| Metric | Threshold | Action |
|--------|-----------|--------|
| Error rate | > 1% | 🔴 Rollback |
| Response time | > 2x baseline | 🟡 Alert |
| Failed transactions | > 10/hour | 🔴 Rollback |
| Uptime | < 99.5% | 🔴 Rollback |
| Credit Scoring failure | > 5% | 🟡 Alert |

---

## 10. Quality Gate Dashboard

**Metrics to Track:**
```
- Build pass rate
- Test coverage trend
- Code review turnaround time
- Bug escape rate
- Performance degradation
- Security incidents
- Deployment frequency
- Mean time to recovery (MTTR)
- Credit scoring success rate
- Approval rate
```

**Review Cadence:**
- Daily: SonarQube, test results
- Weekly: Code review metrics, performance
- Monthly: Quality trends, bug analysis

---

## 11. Continuous Improvement

### 11.1 Quality Gate Review

| Frequency | Owner | Activities |
|-----------|-------|-----------|
| **Monthly** | Tech Lead | Review metrics, adjust thresholds |
| **Quarterly** | Architect | Review standards, add new gates |
| **Annually** | Engineering Manager | Benchmark vs industry |

### 11.2 Feedback Loop

```
Issues Found → Root Cause Analysis → Process Improvement → 
Update Quality Gates → Preventive Measures
```

---

## 12. Tools & Integration

### 12.1 Recommended Tools Stack

```
Code Quality:    SonarQube
Linting:         ESLint, pylint, Black
Testing:         pytest, jest, Cypress
Security:        Snyk, OWASP Dependency-Check
Performance:     JMeter, Lighthouse
CI/CD:           Jenkins, GitLab CI, GitHub Actions
Monitoring:      Prometheus, Grafana, DataDog
```

### 12.2 CI/CD Pipeline Integration

```yaml
# .github/workflows/quality-gate.yml
name: Quality Gate
on: [pull_request]

jobs:
  quality:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v2
      - name: Run Quality Gates
        run: |
          npm run lint
          npm run test:coverage
          npm run security:scan
          npm run build
```

---

## 13. Phụ lục: Quality Gate Checklist

### Before Commit:
- [ ] Code formatted with Black/Prettier
- [ ] Tests pass locally
- [ ] No console.log/print statements
- [ ] No hardcoded values

### Before Push:
- [ ] All unit tests pass
- [ ] Coverage ≥ 80%
- [ ] SonarQube quality gate pass
- [ ] No new security issues

### Before PR Review:
- [ ] Commit messages follow convention
- [ ] Tests added for new features
- [ ] Documentation updated
- [ ] No merge conflicts

### Before Merge:
- [ ] 2 approvals received
- [ ] All CI checks pass
- [ ] All comments resolved
- [ ] Staging deployment successful

### Before Production:
- [ ] Release notes prepared
- [ ] Rollback plan tested
- [ ] Monitoring/alerting ready
- [ ] On-call engineer briefed