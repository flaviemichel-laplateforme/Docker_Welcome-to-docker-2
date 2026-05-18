## "L'erreur présente à la page 4 du sujet est docker-version. La syntaxe correcte sous Windows/Linux nécessite un espace et deux tirets : docker --version."

[docker-version erreur](images\1.2 Ces commandes permettent de valider l'état de ton moteur Docker.png)

## docker -version

[docker -verision succès](images\Ces commandes permettent de valider l'état de ton moteur Docker.png)

## Récupérer et lancer l'image officielle

[docker pull docker/welcome-to-docker](images\2 Récupérer l'image officielle (Pull)r.png)

## vérifie que l'image est bien présente sur ton PC

[docker images](images\5 docker images .png)

## Nettoyage Docker

Supprimer un conteneur spécifique : docker rm <ID_DU_CONTENEUR>

Supprimer plusieurs conteneurs : docker rm <ID_1> <ID_2>

Tous les conteneurs arrêtés : docker container prune -f

Forcer la suppression d'un conteneur actif : docker rm -f <ID_DU_CONTENEUR>

Une image spécifique : docker rmi <ID_OU_NOM_IMAGE>

Plusieurs images : docker rmi <IMAGE_1> <IMAGE_2>

Toutes les images inutilisées : docker image prune -a -f

Forcer la suppression d'une image : docker rmi -f <ID_IMAGE>

Référence PDF : c:\Users\Hp\Documents\FORMATION\AIDE\DOCKER\Exercice La Plateforme\Job-01_Jour-1 Docker_Welcome-to-docker-2.pdf
