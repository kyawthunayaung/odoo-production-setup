# Enterprise Odoo 19 Production Deployment Guide with Nginx Reverse Proxy

This repository contains a production-ready, step-by-step framework for deploying **Odoo 19 (Community/Enterprise Edition)** on **Ubuntu Server**, completely optimized with an **Nginx Reverse Proxy** for high performance, long-polling chat support, and security.

---

## 🚀 Deployment Architecture Overview
* [cite_start]**Target OS:** Ubuntu 22.04 / 24.04 LTS Server [cite: 70]
* [cite_start]**Database Backend:** PostgreSQL [cite: 89]
* **Web Server / Reverse Proxy:** Nginx (with multi-port routing for web & live-chat longpolling)
* [cite_start]**Python Environment:** Isolated Virtual Environment (Python 3 venv) [cite: 112]

---

## 🛠️ Step 1: System Provisioning & Dependencies
[cite_start]First, update the repository core caches and install the required dependencies for Python compilation, PostgreSQL database connectors, and image/PDF engines. [cite: 72]

```bash
sudo apt update && sudo apt upgrade -y
sudo apt install -y git python3-pip build-essential wget python3-dev \
python3-venv libxslt-dev libzip-dev libldap2-dev libsasl2-dev \
python3-setuptools node-less libjpeg-dev libpq-dev libxml2-dev \
libffi-dev libssl-dev libxrender1 libxext6 libfreetype6 \
libjpeg8-dev liblcms2-dev libblas-dev libatlas-base-dev

Step 2: System Hardening & User Isolation

sudo adduser odoo
sudo usermod -aG sudo odoo
sudo mkdir -p /home/odoo/.ssh
sudo chmod 700 /home/odoo/.ssh
sudo cp /root/.ssh/authorized_keys /home/odoo/.ssh/authorized_keys
sudo chmod 600 /home/odoo/.ssh/authorized_keys
sudo chown -R odoo:odoo /home/odoo/.ssh

Step 3: PostgreSQL Database Setup

sudo apt install -y postgresql
sudo su - postgres
createuser --createdb odoo
exit

Step 4: PDF Report Engine & Node.js Frontend Assets

# Install Wkhtmltopdf
sudo apt install -y xfonts-75dpi xfonts-base
wget [https://github.com/wkhtmltopdf/wkhtmltopdf/releases/download/0.12.5/wkhtmltox_0.12.5-1.bionic_amd64.deb](https://github.com/wkhtmltopdf/wkhtmltopdf/releases/download/0.12.5/wkhtmltox_0.12.5-1.bionic_amd64.deb)
sudo apt install ./wkhtmltox_0.12.5-1.bionic_amd64.deb

# Install Node.js & RTL Compiler
curl -fsSL [https://deb.nodesource.com/setup_18.x](https://deb.nodesource.com/setup_18.x) | sudo -E bash -
sudo apt install -y nodejs
sudo npm install -g rtlcss

Step 5: Source Code Compilation (Odoo 19)
sudo su - odoo
cd /home/odoo
git clone [https://www.github.com/odoo/odoo](https://www.github.com/odoo/odoo) --depth 1 --branch 19.0 --single-branch odoo-source
cd odoo-source
python3 -m venv venv
source venv/bin/activate
pip install wheel
pip install -r requirements.txt
deactivate
exit

Step 6: Enterprise Configuration Mapping
[options]
admin_passwd = your_secure_admin_master_password
db_host = False
db_port = False
db_user = odoo
db_password = False
addons_path = /home/odoo/odoo-source/addons,/home/odoo/odoo-source/odoo/addons
logfile = /var/log/odoo/odoo19.log
log_level = info
http_port = 8069
proxy_mode = True

Make sure to execute log provisioning parameters:
sudo mkdir -p /var/log/odoo
sudo chown odoo:root /var/log/odoo

Systemd Automation Mapping (/etc/systemd/system/odoo19.service)
[Unit]
Description=Odoo 19 Service Engine
Requires=postgresql.service
After=network.target postgresql.service

[Service]
Type=simple
User=odoo
Group=odoo
ExecStart=/home/odoo/odoo-source/venv/bin/python3 /home/odoo/odoo-source/odoo-bin -c /etc/odoo19.conf
StandardOutput=journal+console

[Install]
WantedBy=multi-user.target

Run service triggers:
sudo systemctl daemon-reload
sudo systemctl enable --now odoo19

Step 7: Nginx Reverse Proxy Production Setup

upstream odoo-production-web {
    server 127.0.0.1:8069; # Replace with your target Odoo Web Port
}

upstream odoo-production-chat {
    server 127.0.0.1:8070; # Replace with your target Longpolling Port
}

server {
    listen 80;
    server_name yourdomainname.com www.yourdomainname.com;
    
    add_header Content-Security-Policy 'upgrade-insecure-requests';
    client_max_body_size 2000M; # Accommodates large database/document attachment uploads

    # Base Application Traffic Mapping
    location / {
        proxy_read_timeout 30000;
        proxy_pass http://odoo-production-web;
        proxy_next_upstream error timeout invalid_header http_500 http_502 http_503 http_504;
        proxy_redirect off;
        
        # Enforce HTTP/1.1 Web Socket and Request Header Protocols
        proxy_http_version 1.1;
        proxy_hide_header X-Frame-Options;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";
        proxy_set_header Host $host;
        proxy_cache_bypass $http_upgrade;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-NginX-Proxy true;
        proxy_set_header X-Forwarded-Proto https;
        proxy_set_header X-Forwarded-Host $host;
        proxy_request_buffering off;
    }

    # Real-Time Chat & Notification Longpolling Optimization
    location /longpolling {
        proxy_read_timeout 300000;
        proxy_pass http://odoo-production-chat;
        proxy_next_upstream error timeout invalid_header http_500 http_502 http_503 http_504;
        proxy_redirect off;
        
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto http;
    }
}


💡 Maintained by Kyaw Thu Nay Aung — Infrastructure & Open-Source Cloud Engineer.
