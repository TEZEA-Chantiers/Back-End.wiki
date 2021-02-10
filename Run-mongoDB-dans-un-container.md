# Run mongoDB dans un container

### Installer Docker

Tout d'abords il faut installer docker ! Voici donc un lien qui vous permet de l'installer 
[installez docker](https://olivier.barais.fr/blog/posts/teaching/istic/m2/french/2018/09/10/Operation_portable_M2_ISTIC.html)

### Récupérer une image MongoDB

`docker pull mongo:latest`

Il faudra peut être exécuter la commande ci dessus en sudo. En faisant un `docker images` vous pouvez vous assurer que vous avez bien une image mongo.

### Créer des dossiers permanents pour les bases de données MongoDB

Afin de pouvoirs sauvegarder les bases de données, on spécifiera à Docker un binding de /data/db (qui est le lieu de stockage par défaut de MongoDB) vers un chemin local.

`sudo mkdir -p /opt/mongodb/db`

### Lancer le server MongoDB

`docker run -p 27017:27017 -v /opt/mongodb/db:/data/db --name my-mongo-dev -d mongo`

Explications :

*     docker run => on crée un container
*     -p 27017:27017 => dont le port 27017 (port par défaut de mongod) sera accessible en dehors du container et lier au port 27017 de la machine hôte
*     -v <local_rep>:<container_rep> => le dossier /data/db (localisation des bases MongoDB) sera en fait un “lien” vers le dossier que l’on a créé juste au-dessus et permettra de conserver en local les données qu'on aura créées dans le container
*     –name my-mongo-dev => nom personnalisé du container(vous pouvez mettre ce que vous voulez)
*     -d => le container sera lancé en mode démon au sens linux donc en tâche de fond
*     mongo => nom de l’image associée au container (i.e. celle que l’on a téléchargé plus tôt)* 

Vous devez avoir votre container qui tourne !

Si vous avez envie d'accéder au container il suffit de taper la commande `docker exec -it my-mongo-dev mongo` .