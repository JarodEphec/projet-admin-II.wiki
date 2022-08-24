# Sécurisation du service web

Responsable : Jarod Boulanger-Flémal

Statut de l'étape : en attente de validation
# Identification des risques
* Attaques de type "Déni de service" (Denial of Service - DoS) : une ou plusieurs machines envoie beaucoup de requête au serveur ce qui créé un grand ralentissement du service.
* Protection des fichiers du serveur : Certain fichier du système pourrait est présent sur le web serveur et créé une faille de sécurité. 
* Cross-site scripting (XSS): Permet au d'envoyer du code malveillant à la personne qui navigue sur le site pendant l'échange de requête avec le serveur.
* Intrusion SQL : Le hacker test plein de mot de passe pour ce connecter en temps que root à la base de donnée. 
* Injection SQL : Le hacker envoie des requête sql pour trouver des failles ce qui lui permet d'envoyer son propre code malveillant à la base de donnée. 
