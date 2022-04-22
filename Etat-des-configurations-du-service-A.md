# Etat de fonctionnement

# Fichier a modifier

## Fichier named.conf

#### Assurer vous que les options suivant soit bien configurer ainsi:

  * listen-on-v6 { any; };  
> écoute des ipv6
  * listen-on port 53 { any; };  
> écoute sur le port 53

  * allow-transfer {none;} 
> les autre serveur n'ont pas acces aux fichiers de zone

  * allow-recursion { none; }; 
> empeche la recursion car ce n'est pas le résolveur
  * recursion no;

  * pid-file "/var/run/named/named.pid"; 

  * allow-query { any; };

## Fichier de Zone db.2TM1-2.ephec-ti.be

Pour le nom du fichier remplacer tout apres db. par votre nom de domain. <br>
Idem dans les lignes suivant remplacer 2TM1-2.ephec-ti.be.

```$ORIGIN m1-2.ephec-ti.be.
$TTL 86400 ; 1 day
@ IN SOA ns.m1-2.ephec-ti.be. admin.m1-2.ephec-ti.be. (
        1 ; serial
        43200 ; refresh (12 hours)
        3600 ; retry time in case of a problem (1 hours)
        604800 ; expiration time (1 weeks)
        86400 ; minimum (1 day)
 )
;
@       IN      NS      ns.m1-2.ephec-ti.be.
;       IN      NS      ns2.m1-2.ephec-ti.be.
@	IN	A	176.####.####.#### ; mettre votre ip
ns      IN      A       176.####.####.#### ; idem
web     IN      A       176.####.####.#### ; cname
```
Une fois cela fait il faut allez ajouter votre zone dans le named.conf comme ceci:

```
zone "m1-2.ephec-ti.be" IN {
        type master;
        file "/etc/bind/zones/db.m1-2.ephec-ti.be";

};
```
## Mise en place

C'est 2 fichier ce retrouve dans le dossier `/etc/bind` <br>
Il s'agit donc de vérifier que les 2 soit bien présent et modifier.

### Docker

En ce qui concerne docker vous allez utiliser votre docker file (cf: [fichier](https://github.com/JarodEphec/projet-admin-II/wiki/Etat-des-configurations-du-service-A/##Docker)) et effectuer ces commandes:

Création de l'image:

`docker build -t <nom> .`

Puis crée votre conteneur avec :

`docker run -tid -p <port conteneur>:<port-hote> --name <nom-conteneur> <nom-img>`

Pour rentrer dans votre conteneur pour vérifier les fichiers il faut entrée:

`docker exec -ti <nom conteneur> /bin/bash`

## Docker file

Pour votre docker file il va vous falloir:

Choix de l'image:

`FROM ubuntu:latest`

Mise à jour et installation des outils nécessaire:

`RUN apt update && apt upgrade -y`<br>
`RUN apt install bind9 bind9utils dnsutils net-tools -y `

(Facultatif) Copie de vos fichier Named et zone pour un gain de temp:

`COPY named.conf /etc/bind/`<br>
`COPY db.m1-2.ephec-ti.be /etc/bind/zones/db.m1-2.ephec-ti.be`

Les port choisi pour être exposer 

`EXPOSE 53/udp` <br>
`EXPOSE 53/tcp`

La commande effectuer:

`CMD ["named", "-c", "/etc/bind/named.conf", "-g"]`
