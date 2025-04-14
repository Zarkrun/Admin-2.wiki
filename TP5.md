# TP5 : Configuration du service web public

### Mise en place de l'environnement de travail

Documentez ou mettez à jour votre documentation concernant votre infrastructure et votre environnement de travail : quels VPS sont utilisés pour quels services? 
- Nous utilisons le même VPS pour tout les services 

Pour le service Web en particulier : quelle organisation utilisez-vous pour vos fichiers de config, sur Github et sur le VPS qui héberge le service Web? 

# 1. Configuration de base d'un serveur web

Documentez la première version de votre configuration Web avec : 
- la configuration de base pour le premier site

Voici notre configuration :

![image](https://github.com/user-attachments/assets/d505fe2a-db9f-460c-a872-d88d037c4997)
![image](https://github.com/user-attachments/assets/f4997298-e555-4b1e-9346-8ae689b2d482)
![image](https://github.com/user-attachments/assets/154c0615-ce66-4324-81e2-47f66d81b3f4)

- le Virtual Hosting

Avec blog :
 
![image](https://github.com/user-attachments/assets/3e920a3e-9377-4997-b297-bba3d6247871)
![image](https://github.com/user-attachments/assets/11cc6710-be6c-4a4e-a560-232960777631)
![image](https://github.com/user-attachments/assets/d9e70009-4526-4577-941a-991b259d982b)

- la configuration des logs.
docker logs -f container

![image](https://github.com/user-attachments/assets/f4251053-6e85-4c35-a6aa-8c026beb4140)


Prouvez, via quelques screenshots bien choisis et soigneusement expliqués, le bon fonctionnement de chaque élément.   


# 2. Site web dynamique

- Documentez la mise en oeuvre de votre site web dynamique.  

Voici l'addresse ip de mon container
![image](https://github.com/user-attachments/assets/bb1e12ae-e5d5-4ebf-8f29-3f7b61696358)

![image](https://github.com/user-attachments/assets/2618f0a1-819a-4d0c-a8f2-22e8efc6deca)
Pour lancé mon container nginx j'ai utilisé les commandes :

docker build -t TP6-nginx .

docker run -p80:80 --name web --rm --mount type=bind,source=/home/julian/TP5/,target=/var/www/html/ -d TP6-nginx

Et pour php :

docker build -t TP6-php .

docker run -d --name php --mount type=bind,source=/home/julian/TP5/www,target=/var/www/html/www TP6-php

![image](https://github.com/user-attachments/assets/2b27f5d9-b67c-43ca-89a5-26fa6b94bc3a)

- Rédigez une procédure de validation et les scenarii qu'elle comporte.  

On peut vérifier que nos container tourne sans erreur avec docker ps et tester si la connexion fonctionne 

- Appliquez votre procédure de validation à votre configuration et prouvez, via quelques screenshots bien choisis et soigneusement expliqués, que chaque élément fonctionne comme attendu. 

On peut voire que la connexion fonctionne:

![image](https://github.com/user-attachments/assets/1d1c8dc7-3bb2-441c-a10c-013dc052e0da)

- Documentez votre déploiement Docker Compose, et vérifiez, via la même procédure de validation que plus haut, que tout fonctionne de la même manière qu'à l'étape précédente.

Voici le docker-compose 
![image](https://github.com/user-attachments/assets/60b4251b-228e-4746-a84c-0fdc03f195b6)



