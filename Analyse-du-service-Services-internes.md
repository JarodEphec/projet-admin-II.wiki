# Analyse du service Services internes

Responsable : Jarod Boulanger-Flémal

Statut de l'étape : en cours de réalisation

## Besoins techniques 

Pour les services internes nous aurons besoin d'un serveur SOA interne qui permettra de résoudre toutes les requêtes DNS local et uniquement local pour des raisons de sécurité.


## Identification et comparaison des solutions possibles

Pour cette partie je fais référence au [tableau comparatif de l'analyse DNS](https://github.com/JarodEphec/projet-admin-II/wiki/Analyse-service-DNS#comparatif) qui répond déjà à cette question.

## Choix et justification d'une solution

Pour rester cohérant avec le serveur DNS déjà présent dans le réseau, nous avons décider d'utiliser Bind comme serveur SOA.

## Schéma du réseau WoodyToys

<Lien permettant l'affichage du schéma global>

Présenter et justifier l'agencement des éléments de ce service spécifique dans le schéma réseau global de l'infrastructure telle qu'elle pourrait être déployée dans l'entreprise.  


## Liste des tâches

Présentation des tâches à effectuer pour configurer le service.  Le responsable de la configuration coche les cases réalisées au fur et à mesure de l'avancement.  

Ex : 

- [] Installer le serveur, 
- [] Limiter les requêtes aux clients internes
- [] Ecrire le fichier de zone
- [] Connecter la base de données au serveur web
- [] ... 
