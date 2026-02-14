# Kubernetes Portfolio Project

Bu layihə sadə HTML/CSS portfolio saytının Docker və Kubernetes üzərində deploy edilməsini nümayiş etdirir.

Layihənin məqsədi real mühitə yaxın DevOps və Kubernetes arxitekturasını praktik olaraq tətbiq etməkdir.

### İstifadə olunan texnologiyalar

- Docker (containerization)
- Docker Hub (image registry)
- Kubernetes (kubeadm)
- Namespace izolyasiyası
- Deployment və Service (ClusterIP)
- Ingress Controller (NGINX)
- HTTPS (cert-manager + Let's Encrypt)
- GitLab (source control)

---

### Arxitektura

Client  
→ Ingress Controller  
→ ClusterIP Service  
→ Pod (NGINX container)  

---

# Kubernetes Portfolio Project

This project demonstrates the deployment of a simple HTML/CSS portfolio website using Docker and Kubernetes.

The purpose of this project is to practically implement a production-like DevOps and Kubernetes architecture.

---

### Technologies Used

- Docker (containerization)
- Docker Hub (image registry)
- Kubernetes (kubeadm)
- Namespace isolation
- Deployment and Service (ClusterIP)
- NGINX Ingress Controller
- HTTPS using cert-manager and Let's Encrypt
- GitLab (source control)

---

### Architecture

Client  
→ Ingress Controller  
→ ClusterIP Service  
→ Pod (NGINX container)

---


