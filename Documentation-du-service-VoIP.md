# Organisation des configurations
Les fichiers de configuration du service VoIP se trouvent [ici](https://github.com/JarodEphec/projet-admin-II/tree/main/voip).

Ils ont organisés de la manière suivante :

* Les utilisateurs sont définis dans le fichier [users.conf](https://github.com/JarodEphec/projet-admin-II/blob/main/voip/users.conf)
* Le service principal est configuré dans le fichier [sip.conf](https://github.com/JarodEphec/projet-admin-II/blob/main/voip/sip.conf)
* Les extensions sont configurer dans le fichier [extensions.conf](https://github.com/JarodEphec/projet-admin-II/blob/main/voip/extensions.conf)
# Maintenance
## Procédure pour mettre à jour le(s) logiciel(s) serveur
L'image docker utilise debian lite, pour mettre a jour n'import quel packet du conteneur il faut donc s'y connecter avec la commande `docker exec -it asterisk asterisk -rvvvvv`

## Procédure en cas d'ajout d'un nouvel utilisateur
<Liste des commandes avec explication de chaque étape>

## Procédure en cas de départ d'un employé
<Liste des commandes avec explication de chaque étape>

## Procédure en cas d'ajout d'une nouvelle page web
<Liste des commandes avec explication de chaque étape>

# Troubleshooting
## Procédures et collecte d'information
En cas de dysfonctionnement, voici les éléments à observer pour trouver des informations de debug :

Logs : Fichiers /X/Y/logs.log
Procédure de test 1 : Taper la commande "...." pour tester la joignabilité du service. Si résultat XXX : Le problème vient de <...>, sinon, le problème ailleurs.
Procédure de test 2 : Taper la commande "...." pour tester si le service répond XX à une requête YY. Si résultat XXX : Le problème vient de <...>, sinon, le problème ailleurs.
## Erreurs fréquentes
Oubli de la configuration des ports UDP => le service n'est pas joignable
Permissions incorrectes sur le fichier XXX => La page demandée ne s'affiche pas
...