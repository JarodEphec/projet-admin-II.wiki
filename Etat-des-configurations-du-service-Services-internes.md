# Etat de fonctionnement

## Contenue du SOA interne : 
### Named.conf
Premier fichier le named.conf on modifie les options: 

```
options {
        directory "/etc/bind";

        listen-on { any; };
        listen-on-v6 { none; };

        allow-query {
                192.168.0.0/24;
                198.20.0.0/24; // Secrétariat
                198.20.1.0/24; // Direction
                198.20.2.0/24; // Atelier
		198.20.3.0/24; // Compta
		198.20.4.0/24; // Hangar
		198.20.5.0/24; // Commerciaux
        };

        allow-transfer {
                none;
        };

        pid-file "/var/run/named/named.pid";


        allow-recursion { none; };
        recursion no;
};
```

Puis on ajoute les zones qu'il gère toujours dans named.conf : 
```
zone "intranet.m1-2.ephec-ti.be" IN {
    type master;
    file "/etc/bind/db.intranet.m1-2.ephec-ti.be";
};

zone "0.168.192.in-addr.arpa" IN {
    type master;
    file "/etc/bind/reverse.intranet";
};
```
### Zone Intranet
Puis il faut remplir la zone Intranet.m1-2.ephec-ti.be : 
```
$ORIGIN intranet.m1-2.ephec-ti.be.
$TTL 86400 ; 1 day
@ IN SOA ns.intranet.m1-2.ephec-ti.be. admin.m1-2.ephec-ti.be. (
        2 ; serial
        43200 ; refresh (12 hours)
        3600 ; retry time in case of a problem (1 hours)
        604800 ; expiration time (1 weeks)
        86400 ; minimum (1 day)
 )
;
@               IN      NS      ns.intranet.m1-2.ephec-ti.be.

;
ns              IN      A       192.168.0.1
cloud		IN      A	192.168.0.2
db	        IN      A       192.168.0.3
www             IN      A       192.168.0.4
```
### Zone Reverse
Ensuit il faut remplir la zone reverse.intranet : 
```
$ORIGIN 0.168.192.in-addr.arpa.
$TTL 86400 ; 1 day
@ IN SOA ns.intranet.m1-2.ephec-ti.be. admin.m1-2.ephec-ti.be. (
        2 ; serial
        43200 ; refresh (12 hours)
        3600 ; retry time in case of a problem (1 hours)
        604800 ; expiration time (1 weeks)
        86400 ; minimum (1 day)
 )
;
@    IN   NS    ns.intranet.m1-2.ephec-ti.be.

1		IN     PTR		ns.intranet.m1-2.ephec-ti.be.
2		IN     PTR		cloud.intranet.m1-2.ephec-ti.be.
3		IN     PTR		db.intranet.m1-2.ephec-ti.be.
4		IN     PTR		www.intranet.m1-2.ephec-ti.be.
```
## Contenue du resolver : 
### Named.conf
Modification du named.conf, on accepte la récursion par les postes internes : 
```
options {
        directory "/etc/bind";
		
	listen-on { any; };
        listen-on-v6 { none; };

        allow-recursion {
            192.168.0.0/24;
            198.20.0.0/24; // Secrétariat
            198.20.1.0/24; // Direction
            198.20.2.0/24; // Atelier
	    198.20.3.0/24; // Compta
	    198.20.4.0/24; // Hangar
	    198.20.5.0/24; // Commerciaux
            127.0.0.1/32;
        };

	forwarders {
            8.8.8.8;
            8.8.4.4;
        };

        pid-file "/var/run/named/named.pid";

        allow-transfer { none; };
};
```
On précise quelles zones il doit forward, les 2 zones internes et la zone externe : 
```
zone "." IN {
        type hint;
        file "/usr/share/dns/root.hints";
};

zone "localhost" IN {
        type master;
        file "db.local";
        allow-update { none; };
        notify no;
};

zone "127.in-addr.arpa" IN {
        type master;
        file "db.127";
        allow-update { none; };
        notify no;
};

zone "intranet.m1-2.ephec-ti.be" {
    type forward;
    forwarders { 192.168.0.1; };
    forward only;
};

zone "0.168.192.in-addr.arpa" IN {
    type forward;
    forwarders { 192.168.0.1; };
    forward only;
};

zone "m1-2.ephec-ti.be" IN {
    type forward;
    forwarders { 176.96.231.200; };
    forward only;
};
```

# Ajout de NextCloud

1. Aller sur le site de Next cloud et télécharger l'archive<br>
 https://nextcloud.com/install/ <br><br>
2. Puis allez voire le guide qui fait un walkthrough et explique les prerequis au lien suivant https://docs.nextcloud.com/server/latest/admin_manual/installation/source_installation.html<br><br>
3. Dans votre serveur apache il faut installer les fichiers ici <br>
```/etc/apache2/sites-available/nextcloud.conf```<br><br>
4. Dans nextcloud.conf il faut modifier les chemins par ce qui correspond à votre système.<br>
5. Pour ajouter le Virtualhost il faut ajouter cette config dans nextcloud.conf<br>
```
<VirtualHost *:80>
  DocumentRoot /var/www/nextcloud/
  ServerName  your.server.com

  <Directory /var/www/nextcloud/>
    Require all granted
    AllowOverride All
    Options FollowSymLinks MultiViews

    <IfModule mod_dav.c>
      Dav off
    </IfModule>
  </Directory>
</VirtualHost>
```
6. Pour activer le service il faut entrée cette commande <br>
```a2ensite nextcloud.conf```<br><br>
7. Pour finir l'installation il faut donne l'ownership de nextcloud à son dossier puis entré la commande suivante : <br>
```
sudo chown -R www-data:www-data /var/www/nextcloud/
```
```
sudo -u www-data php occ  maintenance:install --database \
"mysql" --database-name "nextcloud"  --database-user "root" --database-pass \
"password" --admin-user "admin" --admin-pass "password"
```
## Deuxième manière
1. Installer ce script : <br>
```https://github.com/nextcloud/vm/blob/master/nextcloud_install_production.sh/```<br><br>
2. Exécuter cette commande : <br>
```sudo bash nextcloud_install_production.sh```<br>