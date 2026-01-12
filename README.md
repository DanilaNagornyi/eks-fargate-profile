# EKS Fargate Profile - Nginx Deployment 🚀

![AWS](https://img.shields.io/badge/AWS-232F3E?style=for-the-badge&logo=amazon-aws&logoColor=white)
![EKS](https://img.shields.io/badge/Amazon%20EKS-FF9900?style=for-the-badge&logo=amazon-eks&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=for-the-badge&logo=kubernetes&logoColor=white)
![Fargate](https://img.shields.io/badge/AWS%20Fargate-FF9900?style=for-the-badge&logo=aws-fargate&logoColor=white)
![Nginx](https://img.shields.io/badge/Nginx-009639?style=for-the-badge&logo=nginx&logoColor=white)

Configuration for running nginx in AWS EKS using Fargate profile.

## 📖 Description

This project contains a Kubernetes manifest for deploying an nginx service in an EKS cluster via AWS Fargate. Fargate allows running containers without managing EC2 instances.

## 📁 Files

- `nginx-config.yaml` - Deployment and Service manifest

## 📦 What's Inside

### Deployment
- **Namespace**: `dev`
- **Replicas**: 2
- **Image**: nginx (latest)
- **Labels**: 
  - `app: nginx`
  - `profile: fargate` - for routing pods to Fargate

### Service
- **Type**: LoadBalancer
- **Port**: 80
- **Protocol**: TCP

## ✅ Prerequisites

1. AWS EKS cluster
2. Fargate profile configured for namespace `dev` with selector `profile: fargate`
3. kubectl configured to work with the cluster
4. AWS Load Balancer Controller (for LoadBalancer creation)

## 🚀 Usage

### 1. Create namespace (if it doesn't exist)

```bash
kubectl create namespace dev
```

### 2. Apply configuration

```bash
kubectl apply -f nginx-config.yaml
```

### 3. Check status

Check pods:
```bash
kubectl get pods -n dev
```

Check service and get external URL:
```bash
kubectl get svc -n dev
```

Verify pods are running on Fargate:
```bash
kubectl get pods -n dev -o wide
```

### 4. Get LoadBalancer URL

```bash
kubectl get svc nginx -n dev -o jsonpath='{.status.loadBalancer.ingress[0].hostname}'
```

### 5. Testing

```bash
NGINX_URL=$(kubectl get svc nginx -n dev -o jsonpath='{.status.loadBalancer.ingress[0].hostname}')
curl http://$NGINX_URL
```

## 🧹 Cleanup

Delete all resources:

```bash
kubectl delete -f nginx-config.yaml
```

## 📝 Notes

- Pods are automatically placed on Fargate due to the `profile: fargate` label
- LoadBalancer may take a few minutes to initialize
- Fargate charges for vCPU and memory used by pods
- Each Fargate pod runs in an isolated environment

## 🔧 Troubleshooting

If pods are not starting:

```bash
kubectl describe pod <pod-name> -n dev
```

Check Fargate profile:

```bash
aws eks describe-fargate-profile \
  --cluster-name <cluster-name> \
  --fargate-profile-name <profile-name>
```

Check pod logs:

```bash
kubectl logs <pod-name> -n dev
```
