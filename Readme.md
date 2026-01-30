
---

## Implementation Overview

### 1. Pods
- Multiple Pods are created and managed by a Deployment.
- Pods run the **nginx** container image.

Screenshot:  
![Pod Screenshot](Screenshots/pod.png)

---

### 2. Deployment
- A Deployment manages **3 replicas** of nginx Pods.
- Provides self-healing and scalability.

Screenshot:  
![Deployment Screenshot](Screenshots/deployment.png)

---

### 3. Service
- A **NodePort Service** exposes the application.
- Service routes traffic to Pods using labels.

Screenshot:  
![Service Screenshot](Screenshots/service.png)

---

### 4. Load Balancing
- Traffic is automatically distributed across multiple Pods.
- When a Pod is deleted, Kubernetes recreates it automatically.

Screenshot:  
![Load Balancing Screenshot](Screenshots/loadbalancing.png)

---

### 5. Application Access
- The application is accessible via browser using NodePort.
- Nginx welcome page confirms successful deployment.

Screenshot:  
![Browser Screenshot](Screenshots/browser.png)

---

## Case Study Summary

This case study demonstrates how Kubernetes ensures **high availability and scalability** by using a Deployment with multiple Pods and a Service for load balancing. Even if a Pod fails, Kubernetes automatically recovers without downtime.

---

## Conclusion

- Pods run the application containers
- Deployment manages replicas and self-healing
- Service exposes and load-balances traffic
- The system remains available under failures

---
