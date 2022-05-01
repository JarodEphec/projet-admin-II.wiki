# Créer la base de donnée MariaDB #

## 1. Créer le container mariaDB et s'y connecter ##

Maintenant on créer le container mariaDB nommé dbWoodyToys 

`docker run --detach --name dbWoodyToys --env MARIADB_USER=test-user --env MARIADB_PASSWORD=woody --env MARIADB_ROOT_PASSWORD=woody  mariadb:latest`

Pour se connecter à la DB via mySQL/mariaDB rentrer la commande:

`docker exec -it dbWoodyToys mysql -u root -p`

# Créer le service postfix #
https://github.com/
## 1. Créer le container et installer postfix ## 

Pour commencer créer un simple containeur ubuntu nommé "mail" grâce à la commande:

`docker run -it -d --name mail-p 25:25 ubuntu`

Rendez-vous ensuite dans le container grâce à la commande:

`docker exec -it postfix bash`

Mettez ensuite tous à jour avec:

`apt update`

Et installer postfix grâce à:

`apt install postfix`

Pendant l'installation, il vous serra demandé d'accepter quelque chose donc entrer 'y'.
Ensuite sélectionnez le type de configuration "internet site" donc entrer '2'.
Enfin lorsqu'on vous demande "System mail name" entrer 'm1-2.ephec-ti.be'


## 2. ##

# Créer le service dovecot #

## 1. Installer dovecot ## 
