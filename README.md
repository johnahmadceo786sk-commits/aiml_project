Good. Below is the complete clean command sequence from first login to permanent production service setup on your Amazon Web Services EC2 instance.

No explanations — just the full ordered execution flow.

🔹 1️⃣ Connect to EC2

chmod 400 786.pem

ssh -i 786.pem ubuntu@YOUR_PUBLIC_IP

🔹 2️⃣ Update Server

sudo apt update && sudo apt upgrade -y

🔹 3️⃣ Install Python + Git

sudo apt install python3-pip python3-venv git -y

🔹 4️⃣ Clone Project

git clone https://github.com/johnahmadceo786sk-commits/aiml_project.git

cd aiml_project/backend


🔹 5️⃣ Create Virtual Environment

python3 -m venv venv

source venv/bin/activate


🔹 6️⃣ Install Requirements

pip install --upgrade pip

pip install -r requirements.txt

🔹 7️⃣ Test Backend Manually

uvicorn main:app --host 0.0.0.0 --port 8000

Open browser:

http://YOUR_PUBLIC_IP:8000/docs

Stop server:

CTRL + C


🔹 8️⃣ Create Permanent systemd Service

sudo nano /etc/systemd/system/aiml.service

Paste:


[Unit]
Description=AIML FastAPI Service
After=network.target

[Service]

User=ubuntu

Group=ubuntu

WorkingDirectory=/home/ubuntu/aiml_project/backend

ExecStart=/home/ubuntu/aiml_project/backend/venv/bin/uvicorn main:app --host 0.0.0.0 --port 8000

Restart=always

RestartSec=3


[Install]

WantedBy=multi-user.target


Save & exit.




🔹 9️⃣ Activate Service

sudo systemctl daemon-reload

sudo systemctl start aiml

sudo systemctl enable aiml


🔹 🔟 Check Status

sudo systemctl status aiml

If working, you will see:

Active: active (running)


🔹 1️⃣1️⃣ Open Port 8000 in AWS


AWS Console → EC2 → Security Group → Inbound Rules

Add:

Type	Port	Source

Custom TCP	8000	0.0.0.0/0

SSH	22	0.0.0.0/0



🔹 1️⃣2️⃣ Test Final

http://YOUR_PUBLIC_IP:8000/docs

🔹 Useful Commands

Restart service:

sudo systemctl restart aiml

View logs:

sudo journalctl -u aiml -f

Reboot test:

sudo reboot


✅ Final Result

Your app:

Runs automatically

Survives reboot

Publicly accessible

Runs as background service

<img width="999" height="922" alt="Screenshot 2026-04-02 141918" src="https://github.com/user-attachments/assets/004c5f19-e054-491e-b166-851a8d82e7bb" />


<img width="996" height="834" alt="Screenshot 2026-04-02 142141" src="https://github.com/user-attachments/assets/dff65df2-5f3e-4d2e-bd35-59025f6acc51" />
<img width="1001" height="852" alt="Screenshot 2026-04-02 142256" src="https://github.com/user-attachments/assets/0fecf936-2d15-4bc4-9be8-17f1cf784123" />


<img width="795" height="831" alt="Screenshot 2026-04-02 142433" src="https://github.com/user-attachments/assets/6e4cf013-cbb3-4d08-ad2d-e4b62afe7d44" />
<img width="711" height="464" alt="Screenshot 2026-04-02 142508" src="https://github.com/user-attachments/assets/ab1cb27a-d5ff-45bd-8fdc-641b28fa1c23" />



# 🚀 Full Stack Deployment (Docker + EC2)

## 📌 Overview

This project is deployed using:

* Backend: FastAPI
* Frontend: Static HTML served via NGINX
* Database: PostgreSQL (Docker container)
* Infrastructure: AWS EC2
* Containerization: Docker & Docker Compose

---

# 🧱 1. Project Structure

```
aiml_project/
├── backend/
│   ├── Dockerfile
│   ├── main.py
│   ├── database.py
│   └── requirements.txt
├── frontend/
│   └── index.html
├── docker-compose.yml
```

---

# ⚙️ 2. Install Docker & Docker Compose (EC2)

```bash
sudo apt update
sudo apt install docker.io -y
sudo systemctl start docker
sudo systemctl enable docker

sudo apt install docker-compose -y
```

---

# 🔐 3. Grant Docker Permissions

```bash
sudo usermod -aG docker $USER
newgrp docker
```

---

# 🐳 4. Backend Dockerfile

```Dockerfile
FROM python:3.10

WORKDIR /app

COPY backend/ .

RUN pip install --no-cache-dir -r requirements.txt

CMD ["uvicorn", "main:app", "--host", "0.0.0.0", "--port", "8000"]
```

---

# 🗄️ 5. Database Configuration (backend/database.py)

```python
import os
from sqlalchemy import create_engine

DATABASE_URL = os.getenv(
    "DATABASE_URL",
    "postgresql://postgres:postgres@db:5432/aiml_db"
)

engine = create_engine(DATABASE_URL)
```

---

# 🧩 6. Docker Compose Setup

```yaml
version: "3"

services:
  db:
    image: postgres:15
    container_name: postgres_db
    restart: always
    environment:
      POSTGRES_USER: postgres
      POSTGRES_PASSWORD: postgres
      POSTGRES_DB: aiml_db
    ports:
      - "5432:5432"
    volumes:
      - postgres_data:/var/lib/postgresql/data

  backend:
    build:
      context: .
      dockerfile: backend/Dockerfile
    container_name: backend
    depends_on:
      - db
    environment:
      DATABASE_URL: postgresql://postgres:postgres@db:5432/aiml_db
    ports:
      - "8000:8000"

  frontend:
    image: nginx:latest
    container_name: frontend
    ports:
      - "3000:80"
    volumes:
      - ./frontend:/usr/share/nginx/html

volumes:
  postgres_data:
```

---

# 🚀 7. Run Application

```bash
docker-compose up --build
```

---

# 🌐 8. Access Application

* Backend (API Docs):
  http://<EC2_PUBLIC_IP>:8000/docs

* Frontend:
  http://<EC2_PUBLIC_IP>:3000

---

# 🔄 9. Restart Services

```bash
docker-compose down
docker-compose up --build
```

---

# 🔓 10. Enable CORS (Backend)

```python
from fastapi.middleware.cors import CORSMiddleware

app.add_middleware(
    CORSMiddleware,
    allow_origins=["*"],
    allow_credentials=True,
    allow_methods=["*"],
    allow_headers=["*"],
)
```

---

# 📦 11. Key Features

* Containerized full-stack deployment
* PostgreSQL with persistent volume
* NGINX serving frontend
* FastAPI backend with Swagger UI
* Ready for production scaling

---

# 🎯 Result

Application successfully deployed and accessible via public EC2 IP.

---





