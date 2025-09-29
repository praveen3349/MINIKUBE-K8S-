#  Build a Kubernetes Cluster Locally with Minikube

##  Objective
Deploy and manage applications in a local Kubernetes cluster.

## 🛠️ Tools Required
- Minikube
- kubectl
- Docker

---

## ⚙️ Steps

### 1. Install Minikube
Follow the [official installation guide](https://minikube.sigs.k8s.io/docs/start/) for your OS.

1. Verify installation:
```bash
minikube version
```
2. Start a Local Cluster
```bash
minikube start
```
 Check cluster status:
```bash
kubectl cluster-info
```

3. Create a Deployment
Create a file named deployment.yaml:

yaml
```bash
apiVersion: apps/v1
kind: Deployment
metadata:
  name: demo-deployment
spec:
  replicas: 2
  selector:
    matchLabels:
      app: demo-app
  template:
    metadata:
      labels:
        app: demo-app
    spec:
      containers:
      - name: demo-container
        image: nginx:latest
        ports:
        - containerPort: 80
```
Apply the deployment:
```bash
kubectl apply -f deployment.yaml
```

4. Verify Pods
```bash
kubectl get pods
```

5. Expose the Deployment with a Service
Create a file named service.yaml:

yaml
```bash
apiVersion: v1
kind: Service
metadata:
  name: demo-service
spec:
  type: NodePort
  selector:
    app: demo-app
  ports:
    - port: 80
      targetPort: 80
      nodePort: 30007
```
Apply the service:
```bash
kubectl apply -f service.yaml
```
6. Access the App
```bash
minikube service demo-service
```
This will open the application in your browser.


7. Scale the Deployment
```bash
kubectl scale deployment demo-deployment --replicas=5
```
Check updated pods:
```bash
kubectl get pods
```

8. Inspect Resources
```bash
kubectl describe deployment demo-deployment
kubectl describe service demo-service
```
