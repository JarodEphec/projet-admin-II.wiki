# Sécurisation du service web

Responsable : Jarod Boulanger-Flémal

Statut de l'étape : en attente de validation
# Identification des risques
* Attaques de type "Déni de service" (Denial of Service - DoS) : une ou plusieurs machines envoie beaucoup de requête au serveur ce qui créé un grand ralentissement du service.
* Protection des fichiers du serveur : Certain fichier du système pourrait est présent sur le web serveur et créé une faille de sécurité. 
* Cross-site scripting (XSS): Permet au d'envoyer du code malveillant à la personne qui navigue sur le site pendant l'échange de requête avec le serveur.
* Intrusion SQL : Le hacker test plein de mot de passe pour ce connecter en temps que root à la base de donnée. 
* Injection SQL : Le hacker envoie des requête sql pour trouver des failles ce qui lui permet d'envoyer son propre code malveillant à la base de donnée.

# Contre-mesures contrant les risques identifiés
* Mettre un `TimOut` dans la configuration d'apache, par défaut à 60 seconds, il peut être baissé.
* Bien mettre les fichiers visible par l'utilisateur dans un fichier appart et utiliser docker pour isoler le service de la machine host.
* Utiliser un certificat SSL sur les sites pour assurer leurs identités et encrypter les échanges entre l'utilisateur et le serveur.
* Bloquer le port public mysql et utiliser ssh pour se connecter depuis l'extérieure.

# Choix des contre-mesures et justification
 





# Source

* https://httpd.apache.org/docs/2.4/misc/security_tips.html
* https://httpd.apache.org/docs/2.4/ssl/ssl_faq.html
* https://www.cloudways.com/blog/php-security/#security-primare
* https://dev.mysql.com/doc/refman/8.0/en/security-against-attack.html


