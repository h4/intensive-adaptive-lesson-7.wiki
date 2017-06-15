```bash
apt-get update
apt-get install -y git nginx
rm -rf /var/www/html/index.nginx-debian.html
git clone https://github.com/h4/intensive-adaptive-lesson-7.git /var/www/html/
cp /var/www/html/nginx/default /etc/nginx/sites-available/
service nginx restart
```