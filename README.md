# Kubernetes Test Application — MongoDB + WebApp Deployment

This project demonstrates how to deploy a simple web application connected to a MongoDB instance inside a Kubernetes cluster.
It includes:

* MongoDB Deployment + Service
* Web Application Deployment + NodePort Service
* ConfigMap & Secret injection
* How to run on **minikube (MacOS Docker driver)**
* How to expose and access the application

---

## 📂 Project Structure

```
k8s-demo/
├── mongo-config.yaml
├── mongo-secret.yaml
├── mongo.yaml
└── webapp.yaml
```

Each file describes one part of the Kubernetes setup. Below is a detailed explanation of each component.

---

# 1. Configuration Files

## 1.1 `mongo-config.yaml` — ConfigMap

Stores non-secret configuration data that the webapp needs to connect to MongoDB.

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: mongo-config
data:
  mongo-url: mongo-service
```

**Purpose**

* Defines `mongo-url` as the internal DNS name of MongoDB (`mongo-service`)
* Injected into the webapp as an environment variable

---

## 1.2 `mongo-secret.yaml` — Secret

Stores sensitive values (MongoDB username & password) in base64.

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: mongo-secret
type: Opaque
data:
  mongo-user: bW9uZ291c2Vy
  mongo-password: bW9uZ29wYXNzd29yZA==
```

Base64 values (decoded):

| Key            | Value         |
| -------------- | ------------- |
| mongo-user     | mongouser     |
| mongo-password | mongopassword |

---

## 1.3 `mongo.yaml` — MongoDB Deployment + Service

### Deployment

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: mongo-deployment
  labels:
    app: mongo

spec:
  replicas: 1
  selector:
    matchLabels:
      app: mongo
  template:
    metadata:
      labels:
        app: mongo
    spec:
      containers:
        - name: mongodb
          image: mongo:5.0
          ports:
            - containerPort: 27017
          env:
            - name: MONGO_INITDB_ROOT_USERNAME
              valueFrom:
                secretKeyRef:
                  name: mongo-secret
                  key: mongo-user
            - name: MONGO_INITDB_ROOT_PASSWORD
              valueFrom:
                secretKeyRef:
                  name: mongo-secret
                  key: mongo-password
```

### Service

```yaml
apiVersion: v1
kind: Service
metadata:
  name: mongo-service
spec:
  selector:
    app: mongo
  ports:
    - protocol: TCP
      port: 27017
      targetPort: 27017
```

**Purpose**

* Runs MongoDB container with credentials from a Secret
* Exposes MongoDB internally via `mongo-service:27017`

---

## 1.4 `webapp.yaml` — WebApp Deployment + NodePort Service

### Deployment

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: webapp-deployment
  labels:
    app: webapp

spec:
  replicas: 1
  selector:
    matchLabels:
      app: webapp
  template:
    metadata:
      labels:
        app: webapp
    spec:
      containers:
        - name: webapp
          image: nanajanashia/k8s-demo-app:v1.0
          ports:
            - containerPort: 3000
          env:
            - name: USER_NAME
              valueFrom:
                secretKeyRef:
                  name: mongo-secret
                  key: mongo-user
            - name: USER_PWD
              valueFrom:
                secretKeyRef:
                  name: mongo-secret
                  key: mongo-password
            - name: DB_URL
              valueFrom:
                configMapKeyRef:
                  name: mongo-config
                  key: mongo-url
```

### Service (NodePort)

```yaml
apiVersion: v1
kind: Service
metadata:
  name: webapp-service
spec:
  type: NodePort
  selector:
    app: webapp
  ports:
    - protocol: TCP
      port: 3000
      targetPort: 3000
      nodePort: 30100
```

**Purpose**

* Deploys a simple NodeJS web app
* Injects MongoDB credentials + DB URL via environment variables
* Exposes the app externally via NodePort (`30100`)

---

# 2. Deployment Instructions

Run the following commands in order:

### 1. Apply ConfigMap

```sh
kubectl apply -f mongo-config.yaml
```

### 2. Apply Secret

```sh
kubectl apply -f mongo-secret.yaml
```

### 3. Apply MongoDB Deployment + Service

```sh
kubectl apply -f mongo.yaml
```

### 4. Apply WebApp Deployment + Service

```sh
kubectl apply -f webapp.yaml
```

### Verify everything is running:

```sh
kubectl get all
```

Example output:

```
pod/mongo-deployment-xxx     Running
pod/webapp-deployment-xxx    Running

service/mongo-service        ClusterIP
service/webapp-service       NodePort (3000:30100)

deployment/mongo-deployment  1/1
deployment/webapp-deployment 1/1
```

---

# 3. Checking Logs

### MongoDB logs

```sh
kubectl logs deployment/mongo-deployment
```

### WebApp logs

```sh
kubectl logs deployment/webapp-deployment
```

Expected:

```
app listening on port 3000!
```

---

# 4. Accessing the WebApp

## 🧪 IMPORTANT FOR macOS USERS (Docker driver)

When using **minikube with Docker on macOS**, NodePort **cannot be accessed directly** from your host.
So this does NOT work:

```
http://<minikube-ip>:30100    ❌ (blocked by Docker VM networking)
```

### ✅ Correct way on macOS:

Use:

```sh
minikube service webapp-service --url
```

Example output:

```
http://127.0.0.1:60567
Because you are using a Docker driver on darwin, the terminal needs to be open.
```

Access the app in your browser:

👉 **[http://127.0.0.1:60567](http://127.0.0.1:60567)**

---

# 5. Explanation: Why NodePort Doesn’t Work on macOS

`minikube` creates a lightweight Linux VM inside Docker Desktop.
NodePort opens the port **inside the VM**, but Docker does not expose it to macOS.

`minikube service <service-name> --url` creates a temporary tunnel to forward the port to localhost.

---

# 6. Summary

This project demonstrates:

* Kubernetes Deployments (MongoDB + WebApp)
* ConfigMap and Secret injection into pods
* Internal and external Services
* Using minikube to expose a NodePort app on macOS
* Verifying pods, logs, and service accessibility

The final application is successfully accessible at:

👉 **[http://127.0.0.1](http://127.0.0.1):<random-port>** (generated by minikube tunnel)

