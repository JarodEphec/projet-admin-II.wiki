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

Le plus simple est de maintenant créé un dossier nommer "asteriskconfig" ou va ce trouver les fichiers de configuration d'asterisk. `mkdir asteriskconfig`
 
