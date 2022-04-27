# Créer la base de donnée MariaDB #

##1. Créer le réseau dbNetwork##

Nous allons commencer par créer un network nommé dbNetwork dans lequel nous ferons tourner nos containers en concernant la db.  
Un network permet d'isolé les containers dans certain "groupes".

`$ docker network create dbNetwork`

##2. Créer le container mariaDB et s'y connecter##

Maintenant on créer le container mariaDB nommé dbWoodyToys 

`$ docker run --detach --network dbNetwork --name dbWoodyToys --env MARIADB_USER=test-user --env MARIADB_PASSWORD=woody --env MARIADB_ROOT_PASSWORD=woody  mariadb:latest`

Pour se connecter à la DB via mySQL/mariaDB rentrer la commande:

`$ docker run -it --network some-network --rm mariadb mysql -hsome-mariadb -uexample-user -p`

