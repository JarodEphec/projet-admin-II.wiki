# Organisation des configurations
Les fichiers de configuration du service VoIP se trouvent [ici](https://github.com/JarodEphec/projet-admin-II/tree/main/voip).

Ils ont organisés de la manière suivante :

* Les utilisateurs sont définis dans le fichier [users.conf](https://github.com/JarodEphec/projet-admin-II/blob/main/voip/users.conf)
* Le service principal est configuré dans le fichier [sip.conf](https://github.com/JarodEphec/projet-admin-II/blob/main/voip/sip.conf)
* Les extensions sont configurer dans le fichier [extensions.conf](https://github.com/JarodEphec/projet-admin-II/blob/main/voip/extensions.conf)
# Maintenance
## Procédure pour mettre à jour le(s) logiciel(s) serveur
L'image docker utilise debian lite, pour mettre a jour n'import quel packet du conteneur il faut donc s'y connecter avec la commande `docker exec -it asterisk asterisk -rvvvvv` et ensuite lancer la commande de mise a jour `apt update` pour vérifier que tout les packets sont a jour puis `apt ugrade` pour les installer.

## Procédure en cas d'ajout d'un nouvel utilisateur
L'ajout d'un utilisateur va demander la modification de deux fichier : [users.conf](https://github.com/JarodEphec/projet-admin-II/blob/main/voip/users.conf) pour la création du compte avec sont numéro et le changement de [extensions.conf](https://github.com/JarodEphec/projet-admin-II/blob/main/voip/extensions.conf) pour ajouter un chemin vers le numéro précédemment créé.

Voici la template pour la création d'un utilisateur dans le fichier [users.conf](https://github.com/JarodEphec/projet-admin-II/blob/main/voip/users.conf) : 

```
[100 _numero d'utilisateur_]
type=peer _type_
username=jarod nom _d'utilisateur_
callerid=100 _numero a appeler _
secret=_mot de passe_
context=_pourquoi ce numéro est créé_
host=dynamic
allow=all _qui peux appeler se numéro_
```

Puis ajouter ça route dans le fichier [extensions.conf](https://github.com/JarodEphec/projet-admin-II/blob/main/voip/extensions.conf) : 

```
exten => 100,1,Dial(SIP/100) 100 étant le numéro de l'utilisateur ajouter et _SIP le protocole_
```
une fois les fichier modifier, relancer le Conteneur avec la commande `docker restart asterisk`

## Procédure en cas de départ d'un employé
Même procédure que plus au mais en suppriment la configuration de l'utilisateur.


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