# MERN Chat Application

Real-time chat application built with MERN stack and deployed on Kubernetes.

## 🛠️ Technologies

**Frontend:** React 19, Vite, Tailwind CSS, DaisyUI, Zustand, Socket.io Client  
**Backend:** Node.js, Express, MongoDB, Mongoose, Socket.io, JWT  
**DevOps:** Docker, Kubernetes, NGINX Ingress

## 🚀 Features

- Real-time messaging
- User authentication
- Image sharing (Cloudinary)
- Responsive design
- Theme switching

## 🔧 Commands

### Local Development

```bash
# Install dependencies
npm run build

# Run backend
cd backend && npm run dev

# Run frontend
cd frontend && npm run dev
```

### Docker

```bash
# Build images
docker build -t mern-chat-backend ./backend
docker build -t mern-chat-frontend ./frontend

# Run containers
docker run -p 5001:5001 mern-chat-backend
docker run -p 80:80 mern-chat-frontend
```

### Kubernetes

```bash
# Deploy all
kubectl apply -f k8s/

# Check status
kubectl get all -n chat-app

# View logs
kubectl logs -f deployment/backend -n chat-app

# Cleanup
kubectl delete namespace chat-app
```

## 🌐 Access

- **Local:** http://localhost:3000
- **K8s:** http://chat-mohib.com

## 📁 Structure

```
├── backend/        # Node.js API
├── frontend/       # React app
└── k8s/           # Kubernetes manifests
```
