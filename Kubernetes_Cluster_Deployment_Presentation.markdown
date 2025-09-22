---
marp: true
theme: default
paginate: true
header: "Kubernetes Cluster Deployment on AKS"
footer: "macOS Instructions | September 2025"
---

# Kubernetes Cluster Deployment on Azure Kubernetes Service (AKS)

**Project Description**: Deploy a Kubernetes cluster on AKS and run containerized workloads efficiently.

**Deliverables**: Kubernetes Cluster Deployment on Cloud

---

## Prerequisites

- Azure account with active subscription
- macOS device
- Basic familiarity with terminal commands

---

## Step 1: Install Required Tools on macOS

### 1.1 Install Homebrew
```bash
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```

### 1.2 Install Azure CLI
```bash
brew update && brew install azure-cli
```

### 1.3 Install kubectl
```bash
brew install kubectl
```

### 1.4 Install Helm (Optional)
```bash
brew install helm
```

---

## Step 2: Set Up Azure Account and Login

### 2.1 Login to Azure CLI
```bash
az login
```
*Follow browser prompt to authenticate.*

### 2.2 Set Default Subscription
```bash
az account set --subscription <subscription-id>
```

### 2.3 Create Resource Group
```bash
az group create --name <resource-group-name> --location <location>
```
*Example location: eastus*

---

## Step 3: Create Kubernetes Cluster Using AKS

### 3.1 Create AKS Cluster
```bash
az aks create --resource-group <resource-group-nameಮ
name <cluster-name> --node-count 1 --enable-addons monitoring \
--generate-ssh-keys --location <location> --node-vm-size Standard_DS2_v2
```

### 3.2 Get kubectl Credentials
```bash
az aks get-credentials --resource-group <resource-group-name> \
--name <cluster-name>
```

### 3.3 Verify Cluster
```bash
kubectl get nodes
```

---

## Step 4: Deploy Applications

### 4.1 Create Deployment YAML (`deployment.yaml`)
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx-deployment
spec:
  selector:
    matchLabels:
      app: nginx
  replicas: 2
  template:
    metadata:
      labels:
        app: nginx
    spec:
      containers:
      - name: nginx
        image: nginx:1.14.2
        ports:
        - containerPort: 80
```
```bash
kubectl apply -f deployment.yaml
```

### 4.2 Create Service YAML (`service.yaml`)
```yaml
apiVersion: v1
kind: Service
metadata:
  name: nginx-service
spec:
  type: LoadBalancer
  ports:
  - port: 80
  selector:
    app: nginx
```
```bash
kubectl apply -f service.yaml
```

---

## Step 5: Expose Services

### 5.1 Using LoadBalancer
```bash
kubectl get services nginx-service
```
*Access via `http://<external-ip>`*

### 5.2 Using Ingress (Alternative)
- Add Helm repo:
```bash
helm repo add ingress-nginx https://kubernetes.github.io/ingress-nginx
helm repo update
```
- Install NGINX Ingress Controller:
```bash
helm install ingress-nginx ingress-nginx/ingress-nginx \
--namespace ingress-nginx --create-namespace
```
- Create `ingress.yaml`:
```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: nginx-ingress
  annotations:
    kubernetes.io/ingress.class: nginx
spec:
  rules:
  - http:
      paths:
      - path: /
        pathType: Prefix
        backend:
          service:
            name: nginx-service
            port:
              number: 80
```
```bash
kubectl apply -f ingress.yaml
kubectl get ingress nginx-ingress
```

---

## Step 6: Monitor and Scale Workloads

### 6.1 Check Pod Status
```bash
kubectl get pods
```

### 6.2 Describe Pod
```bash
kubectl describe pod <pod-name>
```

### 6.3 View Logs
```bash
kubectl logs <pod-name>
```

### 6.4 Scale Deployment
```bash
kubectl scale --replicas=3 deployment/nginx-deployment
kubectl get deployments
```

---

## Step 7: Clean Up (Optional)

### 7.1 Delete Deployment and Service
```bash
kubectl delete -f deployment.yaml
kubectl delete -f service.yaml
```

### 7.2 Delete Cluster
```bash
az aks delete --resource-group <resource-group-name> \
--name <cluster-name> --yes --no-wait
```

### 7.3 Delete Resource Group
```bash
az group delete --name <resource-group-name> --yes --no-wait
```

---

## Conclusion

- Successfully deployed an AKS cluster
- Ran Nginx application with LoadBalancer/Ingress
- Monitored and scaled workloads
- macOS commands provided for all steps

For more details, visit the [Azure AKS Documentation](https://docs.microsoft.com/en-us/azure/aks/).

---