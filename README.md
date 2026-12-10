# BlogReact – Three-Tier Application on Amazon EKS

A DevOps project demonstrating CI/CD, containerization, security scanning, Kubernetes deployment, and monitoring.

## Application Components

| Component | Technology |
|---|---|
| Frontend | React + Nginx |
| Backend | Node.js + Express |
| Database | MySQL 8.0 |
| Containerization | Docker |
| Orchestration | Amazon EKS + Kubernetes |
| CI/CD | Jenkins |
| Code Quality | SonarQube |
| Artifact Repository | Nexus Repository |
| Security Scanning | Trivy |
| Container Registry | Amazon ECR |
| Monitoring | Prometheus + Grafana |
| Alerting | Alertmanager |

## Architecture

```mermaid
flowchart TD
    U[User / Browser] --> LB[AWS LoadBalancer]
    LB --> FE[Frontend - React + Nginx]
    FE -->|API requests| BE[Backend - Node.js / Express]
    BE --> DB[MySQL 8.0]
    DB --> PVC[Persistent Volume Claim]
```

## CI Pipeline

```mermaid
flowchart TD
    A[GitHub] --> B[Jenkins]
    B --> C[Backend Install, Test, Lint]
    C --> D[Frontend Install, Lint, Build]
    D --> E[SonarQube Analysis]
    E --> F[Docker Image Build]
    F --> G[Trivy Image Scan]
    G --> H[Nexus Repository Push]
    H --> I[AWS Authentication Test]
```

## Kubernetes Deployment

```mermaid
flowchart TD
    A[Amazon EKS Cluster] --> B[Frontend Deployment]
    A --> C[Backend Deployment]
    A --> D[MySQL Deployment]
    B --> E[LoadBalancer Service]
    C --> F[ClusterIP Service]
    D --> G[MySQL Service]
    D --> H[Persistent Volume Claim]
```


## 4. EKS Environment

| Setting | Value |
|---|---|
| AWS Region | ap-south-1 (Mumbai) |
| EKS Cluster | blogreact-eks-cluster |
| Namespace | default |
| Frontend Service | LoadBalancer |
| Backend Service | ClusterIP |
| Database Service | ClusterIP |
| Database | MySQL 8.0 |
| Persistent Storage | PVC with gp2 StorageClass |

### Kubernetes Resources

- `k8s/frontend.yaml` – Frontend Deployment and LoadBalancer Service.
- `k8s/backend.yaml` – Backend Deployment and ClusterIP Service.
- `k8s/mysql.yaml` – MySQL Deployment and Service.
- `k8s/mysql-pvc.yaml` – Persistent Volume Claim.

### Useful Kubernetes Commands

```bash
kubectl get nodes
kubectl get pods -A
kubectl get deployments
kubectl get services
kubectl get pvc
kubectl get pods -n monitoring
```

## 5. Monitoring and Alerting

The project uses kube-prometheus-stack to monitor the Kubernetes cluster.

Monitoring components:

- Prometheus – Metrics collection and querying.
- Grafana – Dashboards and visualization.
- Alertmanager – Alert management.
- Node Exporter – Host-level metrics.
- kube-state-metrics – Kubernetes object metrics.

### Custom Prometheus Alert Rules

The project includes the following custom alerts in `monitoring/blogreact-alerts.yaml`:

| Alert | Condition | Severity |
|---|---|---|
| BlogReactBackendDown | Backend unavailable for 2 minutes | Critical |
| BlogReactFrontendDown | Frontend unavailable for 2 minutes | Critical |
| KubernetesNodeHighCPU | CPU usage above 85% for 5 minutes | Warning |
| KubernetesNodeHighMemory | Memory usage above 90% for 5 minutes | Warning |

### Monitoring Access

Use Kubernetes port-forwarding to access the monitoring interfaces locally:

```bash
kubectl port-forward -n monitoring svc/prometheus-grafana 3001:80
kubectl port-forward -n monitoring svc/prometheus-kube-prometheus-prometheus 9091:9090
kubectl port-forward -n monitoring svc/prometheus-kube-prometheus-alertmanager 9093:9093
```

- Grafana: http://localhost:3001
- Prometheus: http://localhost:9091
- Alertmanager: http://localhost:9093

## 6. Local Development with Docker Compose

The project includes `compose.yaml` for local development.

| Component | Local Port |
|---|---|
| Frontend | 8080 |
| Backend API | 5002 |
| MySQL | 3306 |

Start the application:

```bash
docker compose up -d --build
```

Check running containers:

```bash
docker compose ps
```

Stop the application:

```bash
docker compose down
```

**Security note:** Local Compose credentials are for development only. Replace hardcoded credentials and secrets before sharing or using this configuration in production.

## 7. Application Validation

The application was validated using browser and API requests.

Examples of expected API responses during testing:

| Operation | HTTP Status |
|---|---|
| Homepage and frontend assets | 200 |
| Posts API | 200 |
| User registration | 201 |
| Valid login | 200 |
| Duplicate registration | 409 |
| Invalid request payload | 400 |
| Invalid credentials | 401 |

## 8. Security Practices

- Docker images are scanned with Trivy.
- Source code is analyzed with SonarQube.
- Kubernetes Secrets are used for application credentials.
- MySQL is exposed internally using a ClusterIP Service.
- Backup archives and local backup files are excluded through `.gitignore`.

## 9. Screenshots

Add project screenshots inside the `screenshots/` directory:

- Jenkins pipeline successful execution.
- SonarQube analysis results.
- Nexus Repository image artifacts.
- Trivy image scan results.
- EKS nodes and application deployments.
- BlogReact application homepage.
- Grafana monitoring dashboard.
- Prometheus custom alert rules.

The following screenshots demonstrate the application, CI pipeline, security scanning, EKS deployment, and monitoring implementation.

### Application

![Three-tier application](screenshots/01-three-tier-application.png)

![BlogReact application homepage](screenshots/09-application-homepage.png)

### Jenkins CI/CD Pipeline

![Jenkins Build 22](screenshots/02-jenkins-build-22.png)

![Jenkins pipeline success](screenshots/03-jenkins-pipeline-success.png)

### Code Quality – SonarQube

![SonarQube Quality Gate](screenshots/04-sonarqube-quality-gate.png)

### Container Security – Trivy

![Trivy backend scan](screenshots/05-trivy-backend-scan.png)

![Trivy frontend scan](screenshots/06-trivy-frontend-scan.png)

### Nexus Repository

![Nexus Docker images](screenshots/07-nexus-docker-images.png)

### Amazon EKS Deployment

![EKS worker nodes ready](screenshots/08-eks-nodes-ready.png)

### Monitoring – Prometheus and Grafana

![Grafana dashboard](screenshots/10-grafana-dashboard.png)

![Prometheus alert rules](screenshots/11-prometheus-alert-rules.png)

![Alertmanager](screenshots/12-alertmanager.png)

Do not include passwords, access tokens, AWS credentials, or private configuration values in screenshots.

## 10. Future Improvements

- Automate EKS deployment directly from Jenkins.
- Add deployment rollout validation and rollback.
- Configure Alertmanager email or Slack notifications.
- Improve monitoring coverage across all worker nodes.
- Add HTTPS and ingress-based routing.
- Integrate automated vulnerability reporting.
