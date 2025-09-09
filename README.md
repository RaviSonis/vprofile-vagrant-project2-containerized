# VProfile Vagrant Project 2 — Containerized

This repo contains the **VProfile multi-tier Java web application** along with its full source code and containerized environment.  
The project demonstrates how to **take an existing local application**, containerize it into multiple Docker images, orchestrate them with **Docker Compose**, run everything inside a **Vagrant VM**, and finally **push the images to DockerHub**.

---

## Learning Objectives
- Containerize an existing multi-tier Java application.
- Write **Dockerfiles** for each service (web, app, db).
- Create and configure a **Docker Compose** file for multi-service orchestration.
- Run the stack inside a **Vagrant-managed VM**.
- Build and push custom images to **DockerHub**.

---

## Architecture

The project includes **five services**:

- **Nginx** → reverse proxy / load balancer (port 80).  
- **Tomcat** → runs the VProfile Java application (port 8080).  
- **MySQL** → backend relational database, seeded with `db_backup.sql` (port 3306).  
- **Memcached** → in-memory caching layer (port 11211).  
- **RabbitMQ** → messaging broker with optional management UI (ports 5672, 15672).

```
               ┌────────────┐
   http:80  →  │   Nginx    │
               └─────┬──────┘
                     │
                     ▼
             ┌────────────┐
             │   Tomcat   │ (App Layer)
             └────────────┘
               │    │    │
     ┌─────────┘    │    └───────────┐
     ▼              ▼                ▼
┌───────────┐  ┌───────────┐   ┌────────────┐
│   MySQL   │  │ Memcached │   │  RabbitMQ  │
└───────────┘  └───────────┘   └────────────┘
```

---

## Repository Layout

```
.
├── src/                     # full local project source code (Java, configs, etc.)
├── Dockerfiles/
│   ├── app/                 # Tomcat app image build (multi-stage Maven → Tomcat)
│   │   └── Dockerfile
│   ├── db/                  # MySQL image with seed DB
│   │   ├── Dockerfile
│   │   └── db_backup.sql
│   └── web/                 # Nginx reverse proxy
│       ├── Dockerfile
│       └── nginvproapp.conf
├── compose.yml               # Docker Compose orchestration file
├── Vagrantfile               # Vagrant config (Ubuntu VM)
├── .gitignore
└── README.md
```

---

##  Prerequisites

### On the host
- [Vagrant 2.3+](https://developer.hashicorp.com/vagrant/downloads)
- VirtualBox, VMware, or any Vagrant provider

### Inside the VM
- Docker Engine 24+
- Docker Compose v2

---

##  Quickstart

### 1. Clone the repo
```bash
git clone https://github.com/<your-username>/vprofile-vagrant-project2-containerized.git
cd vprofile-vagrant-project2-containerized
```

### 2. Start the VM
```bash
vagrant up
vagrant ssh
cd /vagrant/   # project root inside VM
```

### 3. Build & run the stack
```bash
docker compose build
docker compose up -d
```

### 4. Verify
```bash
docker compose ps
curl -I http://localhost
```

Open in browser:
- **App via Nginx:** http://localhost  
- **Test username** admin_vp
- **Test password** admin_vp

---

### Build locally
```bash
docker compose build
```

### Push to DockerHub
```bash
docker login
docker compose push
```

> Example pushed images:
> - `docker.io/<user>/vprofileapp:latest`
> - `docker.io/<user>/vprofiledb:latest`
> - `docker.io/<user>/vprofileweb:latest`

---

## 📚 Key Takeaways
- How to **containerize a legacy-style Java app** with multiple dependencies.  
- Writing service-specific **Dockerfiles** (app, db, web).  
- Using **Docker Compose** for multi-container orchestration.  
- Running containers inside a **Vagrant VM**.  
- Building and **pushing images** to DockerHub for reuse.  

---

## Credits

- Original app: **/hkhcoder/vprofile-project** sample (Java/Spring, MySQL, Memcached, RabbitMQ)
- Vagrant multi-VM lab & documentation: your implementation (this repo)

