# Docker Production App

A production-ready containerized web application built using Docker, Node.js, MongoDB, and NGINX.
This project demonstrates real-world DevOps practices including multi-stage builds, reverse proxy configuration, persistent storage, environment variables, and cloud deployment readiness.

---

## 📌 Project Overview

This application consists of three services:

* **App** – Node.js backend (Express)
* **Database** – MongoDB with persistent storage
* **Reverse Proxy** – NGINX for routing external traffic

The services are orchestrated using Docker Compose and connected through a custom Docker network.

---

## 🏗 Architecture

```
Browser
   |
NGINX (Port 80)
   |
Node.js App (Port 3000 internal)
   |
Docker Network
   |
MongoDB
   |
Persistent Volume
```

---

## 🚀 Features

* Multi-stage Docker build for optimized image size
* Reverse proxy configuration using NGINX
* Custom Docker network for container communication
* Persistent MongoDB storage using Docker volumes
* Environment variable configuration via `.env`
* Automatic restart policies
* Cloud deployment ready (tested via SSH on VPS/EC2)

---

## 🛠 Tech Stack

* Node.js
* Express
* MongoDB
* Docker
* Docker Compose
* NGINX
* Git & GitHub

---

## 📂 Project Structure

```
docker-production-app/
│
├── app/
│   ├── Dockerfile
│   ├── package.json
│   └── server.js
│
├── nginx/
│   └── nginx.conf
│
├── docker-compose.yml
├── .env
└── README.md
```

---

## ⚙️ Environment Variables

Create a `.env` file in the root directory:

```
MONGO_URI=mongodb://mongo:27017/proddb
PORT=3000
```

---

## ▶️ Run Locally

Clone the repository:

```bash
git clone https://github.com/YOUR_USERNAME/docker-production-app.git
cd docker-production-app
```

Build and start the application:

```bash
docker compose up --build -d
```

Access the application:

```
http://localhost
```

---

## 🧪 Verify Containers

```bash
docker ps
```

You should see:

* app container
* mongo container
* nginx container

---

## 💾 Test Volume Persistence

Stop containers:

```bash
docker compose down
```

Start again:

```bash
docker compose up -d
```

MongoDB data remains intact because of Docker volume configuration.

---

## ☁️ Cloud Deployment (SSH Method)

1. SSH into your server:

   ```bash
   ssh -i your-key.pem ubuntu@YOUR_PUBLIC_IP
   ```

2. Install Docker:

   ```bash
   sudo apt update
   sudo apt install docker.io docker-compose-plugin -y
   ```

3. Clone the repository:

   ```bash
   git clone https://github.com/YOUR_USERNAME/docker-production-app.git
   cd docker-production-app
   ```

4. Run:

   ```bash
   docker compose up --build -d
   ```

5. Ensure port 80 is open in your cloud security group.

Access via:

```
http://YOUR_PUBLIC_IP
```

---

## 🧠 DevOps Concepts Demonstrated

* Multi-stage Docker builds
* Container networking
* Reverse proxy architecture
* Persistent storage management
* Environment configuration
* Manual deployment via SSH
* Infrastructure setup on cloud VM

---

## 🔮 Future Improvements

* HTTPS with Let's Encrypt
* CI/CD pipeline (GitHub Actions)
* Docker image push to registry
* Kubernetes migration
* Monitoring (Prometheus + Grafana)
* Automated deployment pipeline

---

## 👤 Author

Timmyxz
DevOps & Cloud Engineering Enthusiast

---

## 📄 License

This project is open-source and available for educational and portfolio purposes.
