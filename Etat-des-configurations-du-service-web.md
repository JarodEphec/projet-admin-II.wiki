# Etat des configurations du service web

Responsable : Jarod Boulanger-Flémal

Statut de l'étape : en attend de validation
# Les fichiers de configuration
## L'agencement des fichiers
![Screenshot_20220824_135938](https://user-images.githubusercontent.com/92374656/186413027-ed1fe50f-4e36-4265-acc9-e703de14c5af.png)

Le fichier [WEB](https://github.com/JarodEphec/projet-admin-II/tree/main/WEB) contient deux fichiers, le fichier static pour le site www.woodytoys.store et le fichier dynamic pour le site b2b.woodytoys.store. Cette séparation des deux sites permet de ne pas s’embrouiller lors de la création des dockers via leurs Dockerfile respectif. Comme cela, pas besoin de mettre le chemin absolue de chaque fichier pour que le Dockerfile les copies, ils sont tous dans la même directory. 