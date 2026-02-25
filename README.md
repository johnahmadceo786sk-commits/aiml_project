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
