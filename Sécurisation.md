# Analyse de sécurité
## Danger
* Connexion par force brute ou mots de passe dérober.<br><br>
* DDOS c'est-à-dire faire planter le serveur.<br><br>
* Installation de Virus, Malware, etc.<br><br>
* Vole d'information ou ransomware.<br><br>
* Attaque physique.<br><br>
* Le facteur humain.<br><br>
## Contre-mesures
* Tout d'abord s'assurer que vos utilisateurs et votre serveur ont des mots de passe forts.
* Mettre en place une connexion SSH et modifier le port d'écoute par défaut de SSH.
* Changer absolument le mot de passe par défaut des utilisateurs déjà présents.
* Désactiver la connexion avec le root login.
* Crée un utilisateur avec des permissions restreintes.
* Mettre en place fail2ban.
* Mettre en place un firewall tels que iptable et Netfilter.
* Garder votre serveur à jour pour avoir les derniers mise à jour de sécurité.
* Encrypté vos transferts de données avec GnuPG.
* Désactiver les ports inutiles.
* Installer un anti-virus.
* Mettre les permissions read-only sur le dossier /boot.
* Utiliser TCPWrapper pour contrer le spoofing.
* Utiliser Plesk pour désactiver les transferts FTP anonymes.


## Choix des contre-mesures et justification. 

* Nous avons mis en place une connexion SSH ainsi que changer le port par défaut (port 22) car comme nous avons pu le voir avec l'attaque de nos serveurs il faut absolument sécuriser sa connexion au serveur.
* Mise en place de fail2ban pour éviter les attaques par brute force vu que fail2ban va les bannir pour une certaine période de temps après trop de tentative.
* Désactiver la connexion avec le root ainsi que par mots de passe comme cela nous évitons tout risques que le mot de passe soit craqué ainsi que le fait que si les hackers veulent se connecter ils n'aient pas de nom d'utilisateur (car root est un nom d'utilisateur même si c'est un super utilisateur)
* Mettre en place un firewall tel que Netfilter/iptables ils sont tous les deux intégré à Linux de base.
* Désactiver les ports inutiles pour éviter tout faille de sécurité éventuel sur un port inutile.
* Garder le serveur à jour, tout simplement car c'est très simple et que beaucoup de patchs de sécurité sont disponibles à chaque mise à jour.
* Mettre le /boot en read only pour éviter que n'importe qui aille modifier des fichiers du kernel qu'il n'est pas censé atteindre.

## Identification des risques résiduels (non-couverts par des contre-mesures)
* Virus, malware et autre
* Spoofing
* transfert ftp anonyme
* risque humain ( il faudrait sensibiliser les utilisateurs )

# Source
https://docs.ovh.com/fr/vps/conseils-securisation-vps/ , Consulter le 15-05-22 <br>
https://www.eurovps.com/blog/20-ways-to-secure-linux-vps/ , Consulter le 15-05-22<br>
https://aisn.net/10-dangerous-risks-to-your-server-security/ , Consulter le 15-05-22<br>