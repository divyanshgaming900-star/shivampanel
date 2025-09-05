#!/bin/bash
#
# Pterodactyl Panel Installer (shivam edition)
#

set -e

echo "🚀 Installing Pterodactyl Panel..."

apt update -y && apt upgrade -y
apt install -y software-properties-common curl apt-transport-https ca-certificates gnupg lsb-release
apt install -y mariadb-server mariadb-client redis-server nginx curl tar unzip git supervisor

add-apt-repository ppa:ondrej/php -y
apt update -y
apt install -y php8.1 php8.1-{cli,gd,mysql,mbstring,bcmath,xml,fpm,curl,zip}

useradd -m -d /var/www/pterodactyl -s /bin/bash pterodactyl || true
cd /var/www/pterodactyl

curl -Lo panel.tar.gz https://github.com/pterodactyl/panel/releases/latest/download/panel.tar.gz
tar -xzvf panel.tar.gz
chmod -R 755 storage/* bootstrap/cache

curl -sS https://getcomposer.org/installer | php
mv composer.phar /usr/local/bin/composer
composer install --no-dev --optimize-autoloader

echo "✅ Panel installed at /var/www/pterodactyl"
