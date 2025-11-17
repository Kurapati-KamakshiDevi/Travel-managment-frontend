Kubernetes manifests for TMS Frontend
====================================

Files added:
- k8s/deployment.yaml  -> Deployment for tms-frontend (replicas: 3)
- k8s/service.yaml     -> Service (LoadBalancer) exposing port 80
- k8s/ingress.yaml     -> Optional Ingress example (requires ingress controller)

How to use (on your terminal)
-----------------------------
1. Build and push your frontend image (example):
   docker build -t <your-registry>/tms-frontend:latest .
   docker push <your-registry>/tms-frontend:latest

2. Apply manifests to your cluster:
   kubectl apply -f k8s/deployment.yaml
   kubectl apply -f k8s/service.yaml
   # optional:
   kubectl apply -f k8s/ingress.yaml

3. Check status:
   kubectl get pods,svc,deployments -l app=tms-frontend

Pushing to GitHub (example commands)
------------------------------------
git init
git add .
git commit -m "Add Kubernetes manifests for tms-frontend"
git remote add origin <your-git-remote-url>
git branch -M main
git push -u origin main

Notes
-----
- Update the image field in deployment.yaml to the image you pushed to your container registry.
- If your cluster doesn't support LoadBalancer (e.g., bare metal or minikube), change Service type to NodePort:
  spec:
    type: NodePort
and add 'nodePort: 30080' under ports if you want a fixed port.
