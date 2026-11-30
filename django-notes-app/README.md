## 🐳 Build Docker Image *(Optional)*

You can build the Docker image locally, or use the pre-built image available on Docker Hub.

```bash
docker build -t sohambagade/djangonotesapp:1 .
```

> 💡 **Note:** A pre-built image `sohambagade/djangonotesapp:1` is already available, so building the image locally is optional.

---

## ☸️ Deploy on Kubernetes

Deploy the application using the Kubernetes manifest files:

```bash
kubectl apply -f deployment.yml
kubectl apply -f svc.yml
```

---

## 🔍 Verify Deployment

Check the status of your Pods, Services, and Endpoints to ensure the application is running successfully:

```bash
kubectl get pods,svc,endpoints
```

---

## 🌐 Access the Application

Forward the Kubernetes Service port to expose the application on port `8000`:

```bash
kubectl port-forward service/notesvc 8000:8000 --address=0.0.0.0
```

Once port forwarding is running, access the application using:

- **Local access:** `http://localhost:8000`
- **EC2 access:** `http://<YOUR-EC2-PUBLIC-IP>:8000`

> ⚠️ **EC2 Note:** If accessing the application remotely, ensure your EC2 Security Group allows inbound traffic on port `8000`.

---

<p align="center">
  <b>🚀 Django Notes App deployed on Kubernetes!</b>
</p>
