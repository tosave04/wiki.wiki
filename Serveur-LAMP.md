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

On sécurise l'installation
```
sudo mysql_secure_installation```

## Configuration

### Changer le mot de passe root (si nécessaire)
```
sudo passwd root
```

### Utilisateur droit root

On ajoute un utilisateur qui aura les droits root
```
sudo adduser NOM_UTILISATEUR
```

On donne les droits `root` à l'utilisateur
```
sudo usermod -aG sudo NOM_UTILISATEUR
```

On se connecte sous le nouveau nom utilisateur
```
su - NOM_UTILISATEUR
```