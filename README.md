# Production-ready-setup-for-CentOS-9
Production-ready setup for CentOS 9 with WildFly + PostgreSQL + Nginx + Let’s Encrypt, step by step, so that your website can be visible on the internet via HTTPS.
production-ready setup за CentOS 9 с WildFly + PostgreSQL + Nginx + Let’s Encrypt, стъпка по стъпка, за да може сайтът ти да бъде видим в интернет през HTTPS.

1️⃣ Подготовка на виртуалката (CentOS 9)

Актуализирай системата:

sudo dnf update -y
sudo dnf install -y epel-release
sudo dnf groupinstall -y "Development Tools"


Инсталирай Docker и Docker Compose:

sudo dnf install -y yum-utils
sudo yum-config-manager --add-repo https://download.docker.com/linux/centos/docker-ce.repo
sudo dnf install -y docker-ce docker-ce-cli containerd.io docker-compose-plugin
sudo systemctl enable --now docker
sudo usermod -aG docker $USER


Важно: След това излез и влез в сесията си, за да заработят груповите права.

Разреши firewall за HTTP/HTTPS:

sudo firewall-cmd --permanent --add-service=http
sudo firewall-cmd --permanent --add-service=https
sudo firewall-cmd --reload

2️⃣ Структура на проекта
/home/user/analytics-web/
├─ docker-compose.yml
├─ wildfly/
│   └─ Dockerfile
├─ webapp/
│   ├─ index.jsp
│   ├─ WEB-INF/
│       └─ web.xml
│   └─ com/example/analytics/DataServlet.java
├─ nginx/
    └─ default.conf

3️⃣ docker-compose.yml (production-ready)
version: "3.9"

services:
  postgres:
    image: postgres:15
    container_name: postgres
    environment:
      POSTGRES_USER: admin
      POSTGRES_PASSWORD: admin123
      POSTGRES_DB: analyticsdb
    volumes:
      - pgdata:/var/lib/postgresql/data
    restart: unless-stopped

  wildfly:
    build: ./wildfly
    container_name: wildfly
    environment:
      DB_HOST: postgres
      DB_PORT: 5432
      DB_NAME: analyticsdb
      DB_USER: admin
      DB_PASS: admin123
    volumes:
      - ./webapp:/opt/jboss/wildfly/standalone/deployments
    depends_on:
      - postgres
    restart: unless-stopped

  nginx:
    image: nginx:latest
    container_name: nginx
    ports:
      - "80:80"
      - "443:443"
    volumes:
      - ./nginx/default.conf:/etc/nginx/conf.d/default.conf:ro
      - ./certbot/conf:/etc/letsencrypt
      - ./certbot/www:/var/www/certbot
    depends_on:
      - wildfly
    restart: unless-stopped

  certbot:
    image: certbot/certbot
    container_name: certbot
    volumes:
      - ./certbot/conf:/etc/letsencrypt
      - ./certbot/www:/var/www/certbot
    entrypoint: "/bin/sh -c 'trap exit TERM; while :; do sleep 12h & wait $${!}; certbot renew; done'"

4️⃣ Nginx конфигурация за HTTPS (nginx/default.conf)
server {
    listen 80;
    server_name yourdomain.com www.yourdomain.com;

    location /.well-known/acme-challenge/ {
        root /var/www/certbot;
    }

    location / {
        return 301 https://$host$request_uri;
    }
}

server {
    listen 443 ssl;
    server_name yourdomain.com www.yourdomain.com;

    ssl_certificate /etc/letsencrypt/live/yourdomain.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/yourdomain.com/privkey.pem;

    ssl_protocols TLSv1.2 TLSv1.3;
    ssl_prefer_server_ciphers on;
    ssl_ciphers HIGH:!aNULL:!MD5;

    location / {
        proxy_pass http://wildfly:8080/analytics-web/;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    }
}


Забележка: смени yourdomain.com с реалния домейн.

5️⃣ Стартирай Docker Compose
docker compose up -d --build

6️⃣ Генериране на SSL сертификат (Let's Encrypt)
docker run --rm -v $(pwd)/certbot/www:/var/www/certbot -v $(pwd)/certbot/conf:/etc/letsencrypt certbot/certbot certonly --webroot --webroot-path=/var/www/certbot -d yourdomain.com -d www.yourdomain.com --email your-email@example.com --agree-tos --no-eff-email


След това рестартирай Nginx:

docker restart nginx

7️⃣ Проверка

Отиди в браузъра: https://yourdomain.com

Трябва да видиш сайта си с WildFly + анализи + HTTPS.

💡 Следващи стъпки / оптимизации:

Автоматичен релоуд на WildFly WAR файлове при промени.

Мониторинг и логове (Prometheus/Grafana).

Оптимизация на Nginx кеширане и security headers.

Автоматичен backup на PostgreSQL.
