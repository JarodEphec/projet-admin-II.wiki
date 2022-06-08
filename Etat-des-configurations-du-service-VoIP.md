# Etat des configurations du service VoIP

Responsable : Jarod Boulanger-Flémal

Statut de l'étape : en attend de validation
# Etat de fonctionnement
Toutes les fonctionnalités ont été configurées [ici](https://github.com/JarodEphec/projet-admin-II/tree/main/voip).

Les fichiers principaux étant [extensions.conf](https://github.com/JarodEphec/projet-admin-II/blob/main/voip/extensions.conf), [sip.conf](https://github.com/JarodEphec/projet-admin-II/blob/main/voip/sip.conf) et [users.conf](https://github.com/JarodEphec/projet-admin-II/blob/main/voip/users.conf).

Voici les fonctionnalités qui fonctionnent :

* Se connecter a compte enregistrer dans la configuration d'asterik via un client voip
* Lancer un appel vers un autre compte enregistré
* Avoir une communication stable et claire de manière illimité

Ne fonctionnent pas :


* Se connecter et téléphoner en utilisant le nom d'utilisateur au lieu de l'id
* La boite vocal

# Docker
## L'image
Pour l'image docker j'ai choisi [christoofar/asterisk](https://hub.docker.com/r/christoofar/asterisk) car après avoir essayer plusieurs images différents, cette image avait les fichiers de configuration présente et permettait de facilement transmettre les fichiers de configuration du host vers le conteneur.
## Lancer le conteneur 
Pour ce faire il faut avant tout télécharger l'image avec cette commande : `docker pull christoofar/asterisk`.

Le plus simple est de maintenant créé un dossier nommer "asteriskconfig" ou vont ce trouver les fichiers de configuration d'asterisk. `mkdir asteriskconfig`

Dans la commande je spécifie : 
* Le numéro de port udp avec l'argument `-p 5060:5060/udp`.
* Le dossier a copié dans le dossier de configuration d'asterisk avec l'argument `-v ~/asteriskconfig:/etc/asterisk`
* Le nom du conteneur avec l'argument `--name asterisk asterisk`

La commande finale : 
```
docker run -p 5060:5060/udp -p 4569:4569/udp -v ~/asteriskconfig:/etc/asterisk --name asterisk asterisk
``` 
