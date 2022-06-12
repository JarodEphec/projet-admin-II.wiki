# Risques de sécurité susceptibles de nuire au service :  
## Résolveur
- DNS Cache poisonning (ou DNS spoofing): attaque le DNS pour enregistrer une fausse information dans son cache et ainsi rediriger les utilisateurs vers un mauvais site web.
- Attaque DoS ou DDoS : empêche l'utilisation le serveur d'utiliser ces ressources (et donc de fournir le service) en surchargeant ce derniers de requêtes.  

## web interne
-  Attaque DoS ou DDoS : empêche l'utilisation le serveur d'utiliser ces ressources (et donc de fournir le service) en surchargeant ce derniers de requêtes.  
- Injection SQL: modifie une requête SQL en injectant un autre morceau de requête. Le pirate peut ainsi avoir accès à la db.  
- Cross-Site Scripting (ou XSS): est comme l'injection SQL mais ici le SQL est remplacer par un script malveillant.  

## NextCloud
Le service Nextcloud étant direcetement lié au web interne ce dernier dépend entièrement de la sécuriter apporter à l'intranet.  

## SOA interne
- DNS Cache poisonning (ou DNS spoofing): attaque le DNS pour enregistrer une fausse information dans son cache et ainsi rediriger les utilisateurs vers un mauvais site web.
- Attaque DoS ou DDoS : empêche l'utilisation le serveur d'utiliser ces ressources (et donc de fournir le service) en surchargeant ce derniers de requêtes.  

# Contre-mesures:  
## SOA interne
Pour évitez que le SOA interne ne soit attaquer et redirige vers des sites frauduleux nous allons lui installer un DNSSEC qui grâce à des certificats échanger au début et fin de connexion nous permettent de valider l'authenticité des données.
De plus nous allons limiter l'accès du service au IPs de l'entreprise. 
### Installer DNNSEC (baser sur [ce tuto](https://github.com/JarodEphec/projet-admin-II/wiki/S%C3%A9curisation-du-service-DNS#dnssec) pour plus d'infos aller le consulter)
1. Activer DNSSEC
Ouvrer le fichier `/etc/bind/named.conf.options` et ajouter ces deux lignes : 
```
dnssec-enable yes;
dnssec-validation auto;
```
2. Générer la paire de clé ZSK et KSK

```
dnssec-keygen -a RSASHA256 -b 1024 -n ZONE m1-2.ephec-ti.be
dnssec-keygen -a RSASHA256 -b 2048 -fKSK -n ZONE m1-2.ephec-ti.be
```
3. Signé automatiquement la zone

Pour cela nous allons nous rendre dans le fichier `/etc/bind/named.conf.local` et y ajouter notre zone.

```
zone “intranet.m1-2.ephec-ti.be.” {
                        type master;
                        file “/etc/bind/db.m1-2.ephec-ti.be”;
                        key-directory “/etc/bind/keys”;
                        auto-dnssec maintain;
                        inline-signing yes;
};
```

Pour appliquer la configuration, nous allons utiliser **Remote Name Daemon Control (RNDC)** avec ces commandes :    

```
rndc reload
rndc reconfig
rndc loadkeys m1-2.ephec-ti.be
```

Et pour finir signé la zone avec cette commande : 


```
rndc signing -list intranet.m1-2.ephec-ti.be
```
### Limiter l'accès 

1. Aller dans le dossier contenant le fichier **named.conf.options** grâce à la commande:  
`cd /etc/bind`
2. Autoriser les IPs souhaiter en ajoutant au fichier:
```
allow-query {
		198.20.0.0/24; 
		198.20.1.0/24; 
		198.20.2.0/24; 
		198.20.3.0/24; 
		198.20.4.0/24; 
		198.20.5.0/24; 
};
```

## résolveur 

L'environnement dans qu'utilise le résolveur  étant un environnement de confiance (l'intranet), il n'est pas nécessaire d'installer un DNSSEC. Nous allons cependant limiter l'accès de ce services aux IPs de l'entreprise.

### Limiter l'accès 

1. Aller dans le dossier contenant le fichier **named.conf.options** grâce à la commande:  
`cd /etc/bind`
2. Autoriser les IPs souhaiter en ajoutant au fichier:
```
allow-query {
		198.20.0.0/24; 
		198.20.1.0/24; 
		198.20.2.0/24; 
		198.20.3.0/24; 
		198.20.4.0/24; 
		198.20.5.0/24; 
};
```

## web interne

Tout comme pour le SOA interne l'environnement qu'utilise le Web interne étant un environnement de confiance (l'intranet), il n'est pas nécessaires d'installer des mesures de sécurité tel que HTTPS. Nous allons cependant limiter l'accès de ce services aux IPs de l'entreprise.



### Limiter l'accès 
1. Aller dans le dossier contenant le fichier **named.conf.options** grâce à la commande:  
`cd /etc/intranet.conf`
2. Autoriser les IPs souhaiter en ajoutant au fichier:  
```
<RequireAny>
   Require ip 192.168.0.0/24
   Require ip 192.20.0.0/24
   Require ip 192.20.1.0/24
   Require ip 192.20.2.0/24
   Require ip 182.20.3.0/24
   Require ip 192.20.4.0/24
   Require ip 192.20.5.0/24
</RequireAny>
```