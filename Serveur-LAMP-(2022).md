# Debian 11

Configuration d'un serveur LAMP sur une `Debian 11`

`Apache 2` `MySQL 8.0` `PHP 8.1` `Configuration` `Port SSH` `Fail2ban` `Virtual Hosts` `Let's Encrypt (SSL)` `Composer`

## Installation

### Apache 2

Mettre à jour les packages de Debian
```
sudo apt-get update && sudo apt-get upgrade -y
```

Installer Apache 2
```
sudo apt-get install apache2 apache2-doc
```

Vérifier l'installation sur l'adresse IP ou : 
```
sudo service apache2 status
```

### PHP 8.1

Installer les dépendances utiles
```
sudo apt-get install ca-certificates apt-transport-https software-properties-common wget curl lsb-release -y
```

Importer le référentiel PHP Ondřej Surý
```
curl -sSL https://packages.sury.org/php/README.txt | sudo bash -x
```

Actualiser la liste de référentiels APT pour refléter les modifications puis mettre à jour
```
sudo apt update && sudo apt upgrade
```

Installer PHP 8.1 avec l'option Apache
```
sudo apt install php8.1 libapache2-mod-php8.1
```

Redémarrer Apache, on peut vérifier l'installation avec `php -v`
```
sudo systemctl restart apache2
```

On configure PHP
```
sudo nano /etc/php/8.1/apache2/php.ini
```
```
upload_max_filesize = 6M
date.timezone = Europe/Paris
```

### MySQL 8.0

On télécharge le dépôt de [https://dev.mysql.com/downloads/repo/apt/](https://dev.mysql.com/downloads/repo/apt/)
```
wget https://dev.mysql.com/get/mysql-apt-config_0.8.22-1_all.deb
```

On installe le package
```
sudo apt install ./mysql-apt-config_0.8.22-1_all.deb
```
```
sudo apt update && sudo apt install mysql-server
```

On vérifie l'installation
```
sudo service mysql status
```

On sécurise l'installation, dire oui (y) à tous est préférable
```
sudo mysql_secure_installation
```

## Configuration

### Changer le mot de passe root (si nécessaire)
```
sudo passwd root
```

### Utilisateur avec droit root

On ajoute un utilisateur qui aura les droits root
```
sudo adduser NOM_UTILISATEUR
```

On donne les droits `root` à l'utilisateur
```
sudo usermod -aG sudo NOM_UTILISATEUR
```

Ajouter l'utilisateur au groupe www-data (on peut vérifier avec `groups NOM_UTILISATEUR`)
```
sudo gpasswd -a NOM_UTILISATEUR www-data
```

On se connecte sous le nouveau nom utilisateur
```
su - NOM_UTILISATEUR
```

### Configuration des droits de www

Donner le dossier www au groupe www-data
```
sudo chown -R www-data:www-data /var/www/ && sudo chmod -R 775 /var/www/
```

### Changer le port d'écoute du service SSH

On change le port d'écoute pour accéder au serveur (penser à le changer sur PuTTY)
```
sudo nano /etc/ssh/sshd_config
```

Dé-commenter la ligne `#Port 22` et changer le numéro de port (max 65535)

Redémarrer le service
```
sudo /etc/init.d/ssh restart
```

### Installation de Fail2ban
On installe Fail2ban
```
sudo apt-get install fail2ban
```

On fait un backup du fichier de configuration
```
sudo cp /etc/fail2ban/jail.conf /etc/fail2ban/jail.conf.backup
```

Configuration de Fail2ban
```
sudo nano /etc/fail2ban/jail.conf
```
```bash
ignoreip = 127.0.0.1 127.0.0.2 # Liste blanche
findtime = 10m # Recherche d'anomalies dans les logs (ne pas mettre plus d'1h)
bantime = 6h # Durée d'un banissement
maxretry = 5 # Essais avant banissement
```

Redémarrage du service
```
/etc/init.d/fail2ban restart
```

## Gestion des Virtual Hosts

Le vhost par defaut redirige tout ce qui vient du port 80 vers `/var/www/html`

### Nouveau fichier de configuration

Créer un fichier de configuration
```
sudo nano /etc/apache2/sites-available/example.com.conf
```

On y ajoute les informations suivantes
```bash
<VirtualHost *:80>
  ServerName example.com # Le domaine qui correspond à cette configuration
  ServerAlias www.example.com # Les autres domaines/sous-domaines qui doivent correspondre (ex: le www)
  ServerAdmin webmaster@example.com # E-mail de l'administrateur
  DocumentRoot /var/www/html/example.com/public # Dossier vers lequel pointer
  
  <Directory /var/www/html/example.com/public> # Configuration pour un dossier spécifique
    # -Indexes : Empèche les listings
    # FollowSymLinks : Apache utilise les liens symboliques quand actif
    Options -Indexes +FollowSymLinks 
    AllowOverride All # Directives de .htaccess qui peuvent remplacer la configuration
  </Directory>
  
  # Spécifie l'emplacement des fichiers logs
  ErrorLog ${APACHE_LOG_DIR}/example.com-error.log
  CustomLog ${APACHE_LOG_DIR}/example.com-access.log combined
</VirtualHost>
```

### Activer une configuration

On active un Virtual Host et on test la configuration
```
sudo a2ensite example.com && sudo apachectl configtest
```

Pour désactiver un `Virtual Host`
```
sudo a2dissite example.com
```

On redémarre Apache
```
sudo systemctl restart apache2
```

## Let's Encrypt

Let's Encrypt permet d'obtenir des certificats `SSL` gratuits

Il va configurer les ports `SSL` des `Virtual Host` concernés

### Ressources

Aller sur le site officiel [https://certbot.eff.org](https://certbot.eff.org) pour récupérer la procédure d'installation la plus récente.

### Installation de snapd

```
sudo apt update && sudo apt install snapd -y && sudo snap install core -y
```

### Installation de Let's Encrypt

```
sudo snap install --classic certbot
```
```
sudo ln -s /snap/bin/certbot /usr/bin/certbot
```

### Configuration automatique pour Apache

A faire de préférence après avoir configurer les `Virtual Hosts` et les noms de domaines

Première utilisation, création des certificats ET configuration d'Apache
```
sudo certbot --apache
```

Pour obtenir de nouveaux certificats après qu'Apache est été configuré
```
sudo certbot certonly --apache
```

## Composer

Installation de composer en global sur la machine (gestionnaire PHP)
```
cd ~
php -r "copy('https://getcomposer.org/installer', 'composer-setup.php');"
sudo php composer-setup.php --install-dir=/usr/local/bin --filename=composer
sudo chmod +x /usr/local/bin/composer
```

Vérification avec la commande `composer --version`

Mise à jour avec la commande `composer self-update`

## Node.js

Installation de Node.js en global sur la machine
