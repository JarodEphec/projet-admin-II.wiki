# Maintenance du VPS

## Mise à jour du VPS
Pour mettre à jour le VPS entrer la commande:  
`apt-get update && upgrade`

## Installation de Docker 
Pour installer Docker utiliser la commande:  
`sudo apt-get install docker-ce docker-ce-cli containerd.io docker-compose-plugin`

## Organisation des fichiers

## gestions de utilisateurs


# Guide de déploiement 

1. Commencer par copier le contenu de ce github sur le vps grâce à:  
`git clone https://github.com/JarodEphec/projet-admin-II.git`  
2. Rendez-vous ensuite dans le répertoire du service souhaiter (ex: cd projet-admin-II/Mail pour installer le mail)
3. Créer l'image du container grâce à: `docker build -t NOM_QUE_VOUS_SOUHAITER .`
4. Lancer ensuite le service grâce à la commande docker run que vous trouverez sur le wiki dans la partie configuration du service correspondant.