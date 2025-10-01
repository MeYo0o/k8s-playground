# SynergyChat Kubernetes Project

A comprehensive Kubernetes learning project implementing a microservices-based chat application with sentiment analysis capabilities. This project demonstrates core Kubernetes concepts including Deployments, Services, ConfigMaps, Persistent Volumes, Ingress, Horizontal Pod Autoscaling, and Namespaces.

## 🎯 Project Overview

SynergyChat is a distributed chat application built with microservices architecture, deployed on Kubernetes. The application consists of multiple components working together to provide a scalable, resilient chat platform with real-time sentiment analysis.

### Architecture Components

- **Web Frontend**: React-based user interface
- **API Backend**: RESTful API service with persistent storage
- **Crawler Service**: Multi-instance sentiment analysis crawler
- **Test Applications**: CPU and memory stress testing tools

## 🏗️ System Architecture

```mermaid
graph TB
    subgraph "External Traffic"
        U[Users] --> I[Ingress Controller]
    end

    subgraph "Kubernetes Cluster"
        I --> WS[Web Service]
        I --> AS[API Service]

        WS --> WD[Web Deployment]
        AS --> AD[API Deployment]

        AD --> PVC[Persistent Volume]
        AD --> CS[Crawler Service]

        CS --> CD1[Crawler Pod 1]
        CS --> CD2[Crawler Pod 2]
        CS --> CD3[Crawler Pod 3]

        subgraph "Testing & Monitoring"
            TCPU[CPU Test Deployment]
            TRAM[RAM Test Deployment]
            HPA1[Web HPA]
            HPA2[CPU Test HPA]
        end
    end

    subgraph "Namespaces"
        CD1 --> CN[crawler namespace]
        CD2 --> CN
        CD3 --> CN
    end
```

## 📁 Project Structure

```
kube_project/
├── api-deployment.yaml          # API backend deployment
├── api-service.yaml             # API service definition
├── api-configmap.yaml           # API configuration
├── api-pvc.yaml                 # Persistent volume claim for API
├── web-deployment.yaml          # Web frontend deployment
├── web-service.yaml             # Web service definition
├── web-configmap.yaml           # Web configuration
├── web-hpa.yaml                 # Web horizontal pod autoscaler
├── crawler-deployment.yaml      # Crawler service deployment
├── crawler-service.yaml         # Crawler service definition
├── crawler-configmap.yaml       # Crawler configuration
├── app-ingress.yaml             # Ingress configuration
├── testcpu-deployment.yaml      # CPU stress test deployment
├── testcpu-hpa.yaml             # CPU test autoscaler
├── testram-deployment.yaml      # Memory stress test deployment
├── testram-configmap.yaml       # Memory test configuration
└── README.md                    # This documentation
```

## 🚀 Quick Start

### Prerequisites

- [kubectl](https://kubernetes.io/docs/tasks/tools/) installed and configured
- [minikube](https://minikube.sigs.k8s.io/docs/start/) or a Kubernetes cluster
- Docker (for local development)

### 1. Start Minikube

```bash
minikube start
```

### 2. Enable Ingress Controller

```bash
minikube addons enable ingress
```

### 3. Deploy the Application

```bash
# Deploy all components
kubectl apply -f .

# Verify deployments
kubectl get pods
kubectl get services
kubectl get ingress
```

### 4. Access the Application

```bash
# Get the ingress IP
kubectl get ingress

# Add to /etc/hosts (or equivalent)
echo "$(minikube ip) synchat.internal synchatapi.internal" | sudo tee -a /etc/hosts

# Access the application
open http://synchat.internal
```

## 🔧 Kubernetes Concepts Demonstrated

### 1. **Deployments** (`api-deployment.yaml`, `web-deployment.yaml`, `crawler-deployment.yaml`)

- **Purpose**: Manage application lifecycle and updates
- **Features**: Rolling updates, replica management, health checks
- **Example**: Web deployment with rolling update strategy

### 2. **Services** (`api-service.yaml`, `web-service.yaml`, `crawler-service.yaml`)

- **Purpose**: Provide stable network access to pods
- **Types**: ClusterIP (internal communication)
- **Features**: Load balancing, service discovery

### 3. **ConfigMaps** (`*-configmap.yaml`)

- **Purpose**: Externalize configuration data
- **Usage**: Environment variables, application settings
- **Benefits**: Separation of config from code, easy updates

### 4. **Persistent Volumes** (`api-pvc.yaml`)

- **Purpose**: Provide persistent storage for stateful applications
- **Type**: ReadWriteOnce PVC
- **Usage**: API database storage

### 5. **Ingress** (`app-ingress.yaml`)

- **Purpose**: Expose services to external traffic
- **Features**: Path-based routing, host-based routing
- **Configuration**: Nginx ingress controller with rewrite rules

### 6. **Horizontal Pod Autoscaling** (`web-hpa.yaml`, `testcpu-hpa.yaml`)

- **Purpose**: Automatically scale pods based on metrics
- **Metrics**: CPU utilization, custom metrics
- **Configuration**: Min/max replicas, target utilization

### 7. **Namespaces** (`crawler-deployment.yaml`)

- **Purpose**: Organize and isolate resources
- **Usage**: Crawler service in dedicated namespace
- **Benefits**: Resource isolation, access control

### 8. **Resource Management** (`testcpu-deployment.yaml`, `testram-deployment.yaml`)

- **Purpose**: Define resource limits and requests
- **Types**: CPU limits, memory limits
- **Benefits**: Resource optimization, cluster stability

## 🎛️ Component Details

### Web Frontend (`web-deployment.yaml`)

- **Image**: `bootdotdev/synergychat-web:latest`
- **Port**: 8080
- **Features**: Rolling update strategy, HPA enabled
- **Configuration**: API URL via ConfigMap

### API Backend (`api-deployment.yaml`)

- **Image**: `bootdotdev/synergychat-api:latest`
- **Port**: 8080
- **Storage**: Persistent volume for database
- **Configuration**: Database path, crawler URL

### Crawler Service (`crawler-deployment.yaml`)

- **Image**: `bootdotdev/synergychat-crawler:latest`
- **Instances**: 3 pods with different ports
- **Namespace**: `crawler`
- **Features**: Shared cache volume, sentiment analysis

### Test Applications

- **CPU Test**: Stress tests CPU resources with 10m CPU limit
- **Memory Test**: Allocates 40GB memory for testing
- **Purpose**: Demonstrate resource limits and autoscaling

## 🔍 Monitoring and Scaling

### Horizontal Pod Autoscaling

- **Web Service**: Scales 1-4 replicas based on 50% CPU utilization
- **CPU Test**: Maintains 1 replica with CPU-based scaling

### Resource Management

- **CPU Limits**: Defined for test applications
- **Memory Limits**: 40GB allocation for memory testing
- **Storage**: 1Gi persistent volume for API data

## 🛠️ Development and Testing

### Local Development

```bash
# View logs
kubectl logs -f deployment/synergychat-web
kubectl logs -f deployment/synergychat-api

# Scale deployments
kubectl scale deployment synergychat-web --replicas=3

# Port forwarding for local access
kubectl port-forward service/web-service 8080:80
```

### Testing Commands

```bash
# Check pod status
kubectl get pods -o wide

# View service endpoints
kubectl get endpoints

# Check ingress status
kubectl describe ingress app-ingress

# Monitor HPA
kubectl get hpa
kubectl describe hpa web-hpa
```

## 📚 Learning Objectives

This project demonstrates the following Kubernetes concepts from the [Boot.dev Kubernetes Course](https://www.boot.dev/courses/learn-kubernetes):

1. **Pods**: Basic building blocks and lifecycle
2. **Deployments**: Application management and updates
3. **ConfigMaps**: Configuration management
4. **Services**: Network communication
5. **Gateway/Ingress**: External access management
6. **Storage**: Persistent data management
7. **Namespaces**: Resource organization
8. **Scaling**: Horizontal and vertical scaling
9. **Nodes**: Resource allocation and management

## 🔧 Troubleshooting

### Common Issues

1. **Pods not starting**

   ```bash
   kubectl describe pod <pod-name>
   kubectl logs <pod-name>
   ```

2. **Services not accessible**

   ```bash
   kubectl get services
   kubectl describe service <service-name>
   ```

3. **Ingress not working**

   ```bash
   kubectl get ingress
   kubectl describe ingress app-ingress
   ```

4. **HPA not scaling**
   ```bash
   kubectl get hpa
   kubectl describe hpa <hpa-name>
   ```

### Cleanup

```bash
# Remove all resources
kubectl delete -f .

# Remove specific namespace
kubectl delete namespace crawler
```

## 📖 Additional Resources

- [Kubernetes Documentation](https://kubernetes.io/docs/)
- [Boot.dev Kubernetes Course](https://www.boot.dev/courses/learn-kubernetes)
- [Minikube Documentation](https://minikube.sigs.k8s.io/docs/)
- [Kubernetes Best Practices](https://kubernetes.io/docs/concepts/configuration/overview/)

## 🤝 Contributing

This is a learning project. Feel free to experiment with:

- Adding new services
- Implementing different scaling strategies
- Adding monitoring and logging
- Exploring different storage options
- Testing various networking configurations

## 📄 License

This project is part of the Boot.dev Kubernetes course and is intended for educational purposes.

---

**Happy Learning! 🚀**

_This project demonstrates real-world Kubernetes concepts through a practical, hands-on approach to container orchestration._
