# Microservices Architecture with Azure Kubernetes Service

## Overview
A cloud-native microservices architecture built on Azure Kubernetes Service (AKS) with comprehensive observability, security, and DevOps integration.

## Architecture Components

### Container Orchestration
- **Azure Kubernetes Service (AKS)**
  - Multiple node pools (system and user)
  - Cluster autoscaler
  - Azure AD integration
  - Network policies with Calico

### Container Registry
- **Azure Container Registry (Premium)**
  - Geo-replication
  - Content trust
  - Vulnerability scanning
  - Helm chart repository

### Service Mesh
- **Istio Service Mesh**
  - Traffic management
  - Security policies
  - Observability
  - Circuit breaker patterns

### API Management
- **Azure API Management**
  - API gateway
  - Rate limiting
  - Authentication/authorization
  - Developer portal

### Networking
- **Azure Virtual Network**
  - CNI networking
  - Network security groups
  - Private endpoints
  - Application Gateway ingress

### Security
- **Azure Key Vault**
  - Secrets management
  - Certificate management
  - CSI driver integration

- **Azure Active Directory**
  - Workload identity
  - Pod managed identity
  - RBAC integration

### Data Layer
- **Azure Cosmos DB**
  - Multi-region replication
  - Consistent prefix consistency
  - Automatic indexing
  - Change feed integration

- **Azure Event Hubs**
  - Event streaming
  - Kafka ecosystem integration
  - Auto-inflate
  - Capture to Data Lake

### Monitoring and Observability
- **Azure Monitor**
  - Container insights
  - Log aggregation
  - Custom metrics
  - Workbooks

- **Prometheus & Grafana**
  - Custom metrics collection
  - Service-level dashboards
  - Alerting rules

## Architecture Diagram
```mermaid
graph TB
    Users[Users/Clients] --> AGW[Application Gateway]
    AGW --> AKS[Azure Kubernetes Service]
    
    subgraph "AKS Cluster"
        subgraph "Ingress"
            Istio[Istio Gateway]
        end
        
        subgraph "Microservices"
            UserSvc[User Service]
            OrderSvc[Order Service]
            PaymentSvc[Payment Service]
            NotifSvc[Notification Service]
        end
        
        subgraph "Infrastructure"
            ServiceMesh[Istio Service Mesh]
            Monitoring[Prometheus/Grafana]
        end
    end
    
    AKS --> ACR[Azure Container Registry]
    AKS --> KeyVault[Azure Key Vault]
    AKS --> CosmosDB[Azure Cosmos DB]
    AKS --> EventHub[Azure Event Hubs]
    AKS --> Monitor[Azure Monitor]
    
    subgraph "External Services"
        APIM[API Management]
        Redis[Azure Cache for Redis]
        Storage[Azure Blob Storage]
    end
    
    AKS --> APIM
    AKS --> Redis
    AKS --> Storage
```

## Service Architecture

### Microservices Design
```yaml
Services:
  - User Service:
      Port: 8080
      Database: Cosmos DB (Users container)
      Dependencies: []
      
  - Order Service:
      Port: 8081
      Database: Cosmos DB (Orders container)
      Dependencies: [User Service, Payment Service]
      
  - Payment Service:
      Port: 8082
      Database: Cosmos DB (Payments container)
      Dependencies: [External Payment Gateway]
      
  - Notification Service:
      Port: 8083
      Database: Event Hubs
      Dependencies: [User Service, Email Service]
```

### Container Configuration
```dockerfile
# Example Dockerfile for microservice
FROM mcr.microsoft.com/dotnet/aspnet:8.0 AS base
WORKDIR /app
EXPOSE 8080

FROM mcr.microsoft.com/dotnet/sdk:8.0 AS build
WORKDIR /src
COPY ["UserService.csproj", "."]
RUN dotnet restore "./UserService.csproj"
COPY . .
WORKDIR "/src/."
RUN dotnet build "UserService.csproj" -c Release -o /app/build

FROM build AS publish
RUN dotnet publish "UserService.csproj" -c Release -o /app/publish

FROM base AS final
WORKDIR /app
COPY --from=publish /app/publish .
ENTRYPOINT ["dotnet", "UserService.dll"]
```

## Kubernetes Configuration

### Namespace Strategy
```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: microservices-prod
  labels:
    istio-injection: enabled
---
apiVersion: v1
kind: Namespace
metadata:
  name: microservices-staging
  labels:
    istio-injection: enabled
---
apiVersion: v1
kind: Namespace
metadata:
  name: istio-system
```

### Deployment Configuration
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: user-service
  namespace: microservices-prod
spec:
  replicas: 3
  selector:
    matchLabels:
      app: user-service
  template:
    metadata:
      labels:
        app: user-service
        version: v1
    spec:
      serviceAccountName: user-service-sa
      containers:
      - name: user-service
        image: myregistry.azurecr.io/user-service:latest
        ports:
        - containerPort: 8080
        env:
        - name: COSMOS_DB_ENDPOINT
          valueFrom:
            secretKeyRef:
              name: cosmos-secret
              key: endpoint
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
            port: 8080
          initialDelaySeconds: 30
          periodSeconds: 10
        readinessProbe:
          httpGet:
            path: /ready
            port: 8080
          initialDelaySeconds: 5
          periodSeconds: 5
```

### Service Configuration
```yaml
apiVersion: v1
kind: Service
metadata:
  name: user-service
  namespace: microservices-prod
  labels:
    app: user-service
spec:
  ports:
  - port: 8080
    name: http
  selector:
    app: user-service
```

## Istio Service Mesh Configuration

### Gateway Configuration
```yaml
apiVersion: networking.istio.io/v1alpha3
kind: Gateway
metadata:
  name: microservices-gateway
  namespace: microservices-prod
spec:
  selector:
    istio: ingressgateway
  servers:
  - port:
      number: 80
      name: http
      protocol: HTTP
    hosts:
    - api.mycompany.com
  - port:
      number: 443
      name: https
      protocol: HTTPS
    tls:
      mode: SIMPLE
      credentialName: api-cert
    hosts:
    - api.mycompany.com
```

### Virtual Service Configuration
```yaml
apiVersion: networking.istio.io/v1alpha3
kind: VirtualService
metadata:
  name: microservices-routes
  namespace: microservices-prod
spec:
  hosts:
  - api.mycompany.com
  gateways:
  - microservices-gateway
  http:
  - match:
    - uri:
        prefix: /api/users
    route:
    - destination:
        host: user-service
        port:
          number: 8080
  - match:
    - uri:
        prefix: /api/orders
    route:
    - destination:
        host: order-service
        port:
          number: 8081
```

### Destination Rules (Circuit Breaker)
```yaml
apiVersion: networking.istio.io/v1alpha3
kind: DestinationRule
metadata:
  name: user-service-circuit-breaker
  namespace: microservices-prod
spec:
  host: user-service
  trafficPolicy:
    connectionPool:
      tcp:
        maxConnections: 10
      http:
        http1MaxPendingRequests: 10
        maxRequestsPerConnection: 2
    outlierDetection:
      consecutiveErrors: 3
      interval: 30s
      baseEjectionTime: 30s
```

## Security Configuration

### Azure Key Vault Integration
```yaml
apiVersion: v1
kind: SecretProviderClass
metadata:
  name: app-secrets
  namespace: microservices-prod
spec:
  provider: azure
  parameters:
    usePodIdentity: "false"
    useVMManagedIdentity: "true"
    userAssignedIdentityID: "client-id"
    keyvaultName: "microservices-kv"
    objects: |
      array:
        - |
          objectName: cosmos-connection-string
          objectType: secret
          objectVersion: ""
        - |
          objectName: eventhub-connection-string
          objectType: secret
          objectVersion: ""
  secretObjects:
  - secretName: cosmos-secret
    type: Opaque
    data:
    - objectName: cosmos-connection-string
      key: connection-string
```

### Network Policies
```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: user-service-netpol
  namespace: microservices-prod
spec:
  podSelector:
    matchLabels:
      app: user-service
  policyTypes:
  - Ingress
  - Egress
  ingress:
  - from:
    - podSelector:
        matchLabels:
          app: order-service
    - podSelector:
        matchLabels:
          app: istio-proxy
    ports:
    - protocol: TCP
      port: 8080
  egress:
  - to: []
    ports:
    - protocol: TCP
      port: 443  # HTTPS to external services
    - protocol: TCP
      port: 53   # DNS
    - protocol: UDP
      port: 53   # DNS
```

## DevOps and CI/CD Pipeline

### Azure DevOps Pipeline
```yaml
trigger:
  branches:
    include:
    - main
    - develop
  paths:
    include:
    - src/UserService/*

variables:
  imageRepository: 'user-service'
  containerRegistry: 'myregistry.azurecr.io'
  dockerfilePath: 'src/UserService/Dockerfile'
  tag: '$(Build.BuildId)'

stages:
- stage: Build
  displayName: Build and push stage
  jobs:
  - job: Build
    displayName: Build job
    pool:
      vmImage: ubuntu-latest
    steps:
    - task: Docker@2
      displayName: Build and push an image to container registry
      inputs:
        command: buildAndPush
        repository: $(imageRepository)
        dockerfile: $(dockerfilePath)
        containerRegistry: $(dockerRegistryServiceConnection)
        tags: |
          $(tag)
          latest

- stage: Deploy
  displayName: Deploy stage
  dependsOn: Build
  jobs:
  - deployment: Deploy
    displayName: Deploy job
    pool:
      vmImage: ubuntu-latest
    environment: 'production'
    strategy:
      runOnce:
        deploy:
          steps:
          - task: KubernetesManifest@0
            displayName: Deploy to Kubernetes cluster
            inputs:
              action: deploy
              namespace: microservices-prod
              manifests: |
                k8s/deployment.yaml
                k8s/service.yaml
              containers: |
                $(containerRegistry)/$(imageRepository):$(tag)
```

### GitOps with ArgoCD
```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: user-service
  namespace: argocd
spec:
  project: microservices
  source:
    repoURL: https://github.com/company/microservices-k8s
    targetRevision: HEAD
    path: manifests/user-service
  destination:
    server: https://kubernetes.default.svc
    namespace: microservices-prod
  syncPolicy:
    automated:
      prune: true
      selfHeal: true
```

## Monitoring and Observability

### Prometheus Configuration
```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: prometheus-config
  namespace: monitoring
data:
  prometheus.yml: |
    global:
      scrape_interval: 15s
    scrape_configs:
    - job_name: 'kubernetes-pods'
      kubernetes_sd_configs:
      - role: pod
      relabel_configs:
      - source_labels: [__meta_kubernetes_pod_annotation_prometheus_io_scrape]
        action: keep
        regex: true
    - job_name: 'istio-mesh'
      kubernetes_sd_configs:
      - role: endpoints
        namespaces:
          names:
          - istio-system
          - microservices-prod
```

### Grafana Dashboards
- **Cluster Overview**: Node health, resource utilization
- **Service Metrics**: Request rate, latency, error rate
- **Istio Service Mesh**: Traffic flow, security policies
- **Business Metrics**: Order conversion, user activity

### Application Insights Integration
```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: app-insights-config
data:
  APPINSIGHTS_INSTRUMENTATIONKEY: "your-key-here"
  APPLICATIONINSIGHTS_CONNECTION_STRING: "InstrumentationKey=your-key-here"
```

## Scaling Strategy

### Horizontal Pod Autoscaler
```yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: user-service-hpa
  namespace: microservices-prod
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: user-service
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

### Cluster Autoscaler
```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: cluster-autoscaler-status
  namespace: kube-system
data:
  nodes.max: "20"
  nodes.min: "3"
  scale-down-delay-after-add: "10m"
  scale-down-unneeded-time: "10m"
```

## Cost Optimization

### Resource Recommendations
1. **Right-sizing**: Use VPA for optimal resource allocation
2. **Node pools**: Separate system and user workloads
3. **Spot instances**: Use for non-critical workloads
4. **Storage classes**: Use appropriate storage tiers

### Cost Monitoring
```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: cost-allocation-labels
data:
  labels: |
    team: platform
    environment: production
    cost-center: engineering
    project: microservices
```

## Disaster Recovery

### Multi-Region Strategy
1. **Primary Region**: East US 2
2. **Secondary Region**: West US 2
3. **DNS Failover**: Azure Traffic Manager
4. **Data Replication**: Cosmos DB multi-region writes

### Backup Strategy
```yaml
apiVersion: batch/v1beta1
kind: CronJob
metadata:
  name: backup-job
spec:
  schedule: "0 2 * * *"
  jobTemplate:
    spec:
      template:
        spec:
          containers:
          - name: backup
            image: backup-tool:latest
            command:
            - /bin/sh
            - -c
            - kubectl get all -o yaml > /backup/cluster-backup-$(date +%Y%m%d).yaml
          restartPolicy: OnFailure
```

## Estimated Monthly Cost (East US 2)

| Service | Configuration | Monthly Cost |
|---------|--------------|-------------|
| AKS Cluster | 3 Standard_D4s_v3 nodes | $350 |
| Azure Container Registry | Premium with geo-replication | $167 |
| Application Gateway | Standard_v2 | $246 |
| Cosmos DB | 1000 RU/s multi-region | $350 |
| Event Hubs | Standard tier | $25 |
| Key Vault | Standard | $3 |
| Azure Monitor | 10 GB data | $230 |
| Load Balancer | Standard | $25 |
| **Total** | | **~$1,396** |

*Costs are estimates and may vary based on usage patterns and scaling*