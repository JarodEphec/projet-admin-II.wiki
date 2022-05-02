# Créer la base de donnée MariaDB #

## 1. Créer le container mariaDB et s'y connecter ##

Maintenant on créer le container mariaDB nommé dbWoodyToys 

`docker run --detach --name dbWoodyToys --env MARIADB_USER=test-user --env MARIADB_PASSWORD=woody --env MARIADB_ROOT_PASSWORD=woody  mariadb:latest`

Pour se connecter à la DB via mySQL/mariaDB rentrer la commande:

`docker exec -it dbWoodyToys mysql -u root -p`

## 2. Configurer la base de données ##

Créer la database nommé woodyToys:
``` MySQL
CREATE DATABASE woodyToys;
```

Créer maintenant un utilisateur et donné lui les droits:
``` MySQL
CREATE USER 'admin'@'127.0.0.1' IDENTIFIED BY 'validerSVP';
GRANT SELECT ON woodyToys.* TO 'admin'@'127.0.0.1';
--recharge la db
FLUSH PRIVILEGES;
```

Accéder maintenant dans la db grâce à `USE woodyToys;´ et créer 3 tables:

### La table "domains" ###

Qui permet de gérer les différents dommaines qui recevront des mails

``` MySQL
CREATE TABLE `domains` (
  `id` int(11) NOT NULL auto_increment,
  `domain_name` varchar(50) NOT NULL,
  PRIMARY KEY (`id`)
);
```

### La table "users" ###

Qui de toutes évidences va stocker tous nos utilisateurs et leur adresse mails:
``` MySQL
CREATE TABLE `users` (
  `id` int(11) NOT NULL auto_increment,
  `domain_id` int(11) NOT NULL,
  `password` varchar(106) NOT NULL,
  `email` varchar(100) NOT NULL,
  PRIMARY KEY (`id`),
  UNIQUE KEY `email` (`email`),
  FOREIGN KEY (domain_id) REFERENCES domains(id) ON DELETE CASCADE
);
```
### La table "aliases" ###

Qui permettra de lié deux emails ensemble:
```MySQL
CREATE TABLE `aliases` (
  `id` int(11) NOT NULL auto_increment,
  `domain_id` int(11) NOT NULL,
  `source` varchar(100) NOT NULL,
  `destination` varchar(100) NOT NULL,
  PRIMARY KEY (`id`),
  FOREIGN KEY (domain_id) REFERENCES domains(id) ON DELETE CASCADE
);
```

## Insérer des données ##

Insérer les premières données dans votre db grâce à:
```MySQL
INSERT INTO domains (domain_name) 
VALUES ('m1-2.ephec-ti.be');

INSERT INTO users (domain_id, password , email) 
VALUES ('1', 'CenClair', 'user1@m1-2.ephec-ti.be');

INSERT INTO users (domain_id, password , email) 
VALUES ('1', 'pasHash', 'user2@m1-2.ephec-ti.be');

```

Vérifier que tous c'est bien passé avec:
```MySQL
SELECT * FROM domains;
```
et
```MySQL
SELECT * FROM users;
```

# Créer le service postfix #

## 1. Créer le container mail et installer postfix ## 

Pour commencer créer un simple containeur ubuntu nommé "mail" grâce à la commande:

`docker run -it -d --name mail-p 25:25 ubuntu`

Rendez-vous ensuite dans le container grâce à la commande:

`docker exec -it mail bash`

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

Aller dans le container mail grâce à:

`docker exec -it mail bash`

Installer maintenant docker grâce à:

`apt install dovecot-imapd dovecot-pop3d`
