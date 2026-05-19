## "L'erreur présente à la page 4 du sujet est docker-version. La syntaxe correcte sous Windows/Linux nécessite un espace et deux tirets : docker --version."

![docker-version erreur](images/1.2%20Ces%20commandes%20permettent%20de%20valider%20l%27%C3%A9tat%20de%20ton%20moteur%20Docker.png)

## docker -version

![docker -verision succès](images/Ces%20commandes%20permettent%20de%20valider%20l%27%C3%A9tat%20de%20ton%20moteur%20Docker.png)

## Récupérer et lancer l'image officielle

![docker pull docker/welcome-to-docker](images/2%20R%C3%A9cup%C3%A9rer%20l%27image%20officielle%20%28Pull%29r.png)

## vérifie que l'image est bien présente sur ton PC

![docker images](images/5%20docker%20images%20.png)

## Construire et lancer le conteneur

![docker run -it --rm -p 8020:80 “welcome-to-docker”](<images/3%20Construire%20et%20lancer%20le%20conteneur%20(Run).png>)

## Résultat localhost 8020

![Résultat affichage 8020](images/4%20Localhost%208020.png)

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
