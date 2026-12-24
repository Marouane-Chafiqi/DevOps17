# Lab 17 Git : Déploiement d'une Architecture Microservices sur Kubernetes

Dépôt : `https://github.com/lahsainiyassine/lab17-git`

Architecture Kubernetes complète dans le namespace `microservices-lab` : `user-service` (`:8081`), `product-service` (`:8082`), `order-service` (`:8083`) avec Services `ClusterIP`, `NodePort` (`30081`), sondes `/actuator/health` (`livenessProbe`, `readinessProbe`) et limites CPU/mémoire.

## Commandes principales

```bash
kubectl apply --dry-run=client -f k8s-manifests/
kubectl apply -f k8s-manifests/
kubectl scale deployment product-service -n microservices-lab --replicas=4
```

## Captures d'écran d'exécution

<img width="1920" height="1020" alt="03-probes-resources-et-gateway-nodeport" src="https://github.com/user-attachments/assets/7e018911-ef62-4bd9-9120-e3079921ac23" />
<img width="1920" height="1020" alt="02-kubectl-dry-run-8-manifests" src="https://github.com/user-attachments/assets/c0e9b4cc-b07c-40bb-a04d-6ff276e63126" />
<img width="1280" height="800" alt="01-microservices-live-et-probes" src="https://github.com/user-attachments/assets/5d701363-da55-438a-a14a-d2e4b8be535b" />
