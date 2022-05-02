# Debian 11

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