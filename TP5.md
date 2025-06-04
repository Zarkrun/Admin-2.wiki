# TP5 : Configuration du service web public

### Mise en place de l'environnement de travail

Documentez ou mettez à jour votre documentation concernant votre infrastructure et votre environnement de travail : quels VPS sont utilisés pour quels services? 
- Nous utilisons le même VPS pour tout les services 

Pour le service Web en particulier : quelle organisation utilisez-vous pour vos fichiers de config, sur Github et sur le VPS qui héberge le service Web? 

# 1. Configuration de base d'un serveur web

Documentez la première version de votre configuration Web avec : 

- la configuration de base pour le premier site

Voici notre configuration pour `www` :

Le [nginx.conf](https://github.com/Zarkrun/Admin-2/blob/main/TP5/nginx.conf)
 
![image](https://github.com/user-attachments/assets/d505fe2a-db9f-460c-a872-d88d037c4997)

Le [Dockerfile](https://github.com/Zarkrun/Admin-2/blob/main/TP5/Dockerfile)

![image](https://github.com/user-attachments/assets/f4997298-e555-4b1e-9346-8ae689b2d482)

![image](https://github.com/user-attachments/assets/f3ae83a9-eb14-40af-a364-89fdb7325a33)


- le Virtual Hosting

Avec blog :

 Le [nginx.conf](https://github.com/Zarkrun/Admin-2/blob/main/TP5/nginx.conf)

![image](https://github.com/user-attachments/assets/3e920a3e-9377-4997-b297-bba3d6247871)

Le [Dockerfile](https://github.com/Zarkrun/Admin-2/blob/main/TP5/Dockerfile)

![image](https://github.com/user-attachments/assets/11cc6710-be6c-4a4e-a560-232960777631)

![image](https://github.com/user-attachments/assets/3b972ad6-12f2-46ae-8422-e80ba91b53af)

- la configuration des logs.

Pour accéder aux logs voici la commande à utilisé  

```
docker logs -f container
```

On observe des entrées telles que : 

![image](https://github.com/user-attachments/assets/f4251053-6e85-4c35-a6aa-8c026beb4140)

Ce format confirme que le Virtual Host est correctement identifié dans chaque ligne de log.

# 2. Site web dynamique

- Documentez la mise en oeuvre de votre site web dynamique.  

C'est la recherche de l'ip de la base de donnée:

![image](https://github.com/user-attachments/assets/bb1e12ae-e5d5-4ebf-8f29-3f7b61696358)

Affichage de la base de données:

![image](https://github.com/user-attachments/assets/2618f0a1-819a-4d0c-a8f2-22e8efc6deca)

### Pour lancé mon container nginx j'ai utilisé les commandes :

```
docker build -t TP6-nginx .
docker run -p80:80 --name web --rm --mount type=bind,source=/home/julian/TP5/,target=/var/www/html/ -d TP6-nginx
```

Et pour php :

```
docker build -t TP6-php .
docker run -d --name php --mount type=bind,source=/home/julian/TP5/www,target=/var/www/html/www TP6-php
```

![image](https://github.com/user-attachments/assets/2b27f5d9-b67c-43ca-89a5-26fa6b94bc3a)

- Rédigez une procédure de validation et les scenarii qu'elle comporte.  

On peut vérifier que nos container tourne sans erreur avec docker ps et tester si la connexion fonctionne 

- Appliquez votre procédure de validation à votre configuration et prouvez, via quelques screenshots bien choisis et soigneusement expliqués, que chaque élément fonctionne comme attendu. 

Les conteneurs sont bien en fonctionnement

![image](https://github.com/user-attachments/assets/d42b15f7-4144-4e26-bcd2-0209d39f3266)

On peut voire que la connexion fonctionne:

![image](https://github.com/user-attachments/assets/1d1c8dc7-3bb2-441c-a10c-013dc052e0da)

- Documentez votre déploiement Docker Compose, et vérifiez, via la même procédure de validation que plus haut, que tout fonctionne de la même manière qu'à l'étape précédente.

Voici le docker-compose 

```services:
  web:
    build: .
    ports:
      - "80:80"
    volumes:
      - ./nginx.conf:/etc/nginx/nginx.conf
      - ./www:/var/www/html/www
      - ./blog:/var/www/html/blog
    networks:
      - webnet
    depends_on:
      - php
  php:
    build:
      context: ./php
    volumes:
      - ./www:/var/www/html/www
    networks:
      - webnet
    depends_on:
      - db
  db:
    image: mariadb:latest
    environment:
      MYSQL_ROOT_PASSWORD: "mypass"
      MYSQL_DATABASE: "woodytoys"
    volumes:
      - maria-db:/var/lib/mysql
      - ./woodytoys.sql:/docker-entrypoint-initdb.d/woodytoys.sql
    networks:
      - webnet


volumes:
  maria-db:
networks:
  webnet:
```

Tout fonctionne correctement: 

![image](https://github.com/user-attachments/assets/465e4623-355e-4ae6-81f5-52b6c9441eed)

![image](https://github.com/user-attachments/assets/999db1b2-0949-4376-ad95-02bf27f7c3ba)

