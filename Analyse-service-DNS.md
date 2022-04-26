# Besoins techniques

Pour répondre à la problématique du client , Mr Cooper, posé dans le cdc :"L’entreprise
souhaite ne pas dépendre de fournisseurs de services extérieurs pour la résolution de noms.", il a été décidé d'installé un service dns dans l'infrastructure informatique de l'entreprise.  

De plus la quantité de services demandé dans l'infrastructure étant relativement élevé, comptant notamment deux sites web, la décision d'installé un SOA pour gérer les différents services à été prise.

# Identification et comparaison des solutions possibles


## Descriptif des solutions possibles
- Bind: est le DNS le plus utilisé, il est rapide, fiable et étant le plus utilisé, possède beaucoup de documentation 
- Dnsmasq: est  moins puissant que les autres options et possède moins de fonctionnalités mais est plus simple d'utilisation et peut faire office de DHCP
- Microsoft DNS: est le DNS de Microsoft il est performant et complet mais ne tourne que sur Microsoft serveur et est payant
- Unbound: est le DNS n°2 après Bind, mais ne permet pas de faire SOA


## Comparatif 

| Solution | Gratuit | IPV6 | Autoritaire | Récursif | Secondaire | DNSSEC | TSIG |
|---   |---	|---	|---	|---	|---   |---	|---	|
| Bind | OUI | OUI | OUI | OUI | OUI | OUI | OUI |
| DNSmasq | OUI | OUI | PARTIELLEMENT | NON | NON | OUI | NON |
| MicrosoftDNS | NON | OUI | OUI | OUI | OUI | OUI | OUI |
| Unbound | OUI | OUI | PARTIELLEMENT | OUI | NON | OUI | NON |


- Autoritaire: Le DNS traduit les noms de domaine.
- Récursif: Si le DNS n'est pas capable de répondre à une requête, il est capable de questionner d'autre DNS plus haut dans la hiérarchie.
- Secondaire (slave mode): Permet au serveur de devenir un serveur secondaire.
- DNSSEC: Permet de sécuriser l'authentification.
- TSIG: Permet de sécuriser la connexion.

## Choix, descriptif précis et justification de la solution

Suite à l'analyse, nous avons décidé d'éliminer DNSmasq et Unbound dont les fonctionnalités ne sont pas aussi complète que leur rivales (notament du point de vue sécurité avec le manque du protocol TSIG) .  
Nous avons ensuite décidé de MicrosoftDNS qui est payant.  
Il a donc été décider de garder Bind comme solution pour le client. Bind est est un DNS très populaire, il est capable de jouer le rôle de résolveur ainsi que de SOA. Bind possède aussi tous les protocoles de sécurité nécessaire et est capable de gérer l'IPV6.
En conclusion Bind est un DNS complet, polyvalent et gratuit: parfait pour répondre au besoins du client.


## Eléments de configuration
Étapes suivantes à suivre :

- Configurer les options dans config/named.conf.options
- Configurer les RR dans config/db.2TM1-2.ephec-ti.be
- Ajouter la zone 2TM1-2.ephec-ti.be dans config/named.conf.local
- Créer un container Docker pour le service DNS sur base du Dockerfile
- Lancer le Container Docker en spécifiant les ports tcp et udp
- [Pour installer la solution...](https://doc.ubuntu-fr.org/bind9) 


