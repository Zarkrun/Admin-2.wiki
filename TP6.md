# TP6 : Sécurisation du service web public

Noms des auteurs :  Arthur, Gaylor
Date de réalisation : 07/04/25

# 2. Sécurisation serveur

Fail2ban est fonctionnel, le tutoriel de Pierre-Alexandre à été suivi. Les images docker utilisé ne sont pas celle avec le tag **:latest**

# 3. Sécurisation des données

## 3.1. Isolation de la base de données

La séparation du réseau docker : 
* Le conteneur **db** est sur le réseau db_net
* Le conteneur **php** est connecté aux deux réseaux (dmz_net et db_net) afin de servir l’application web et d’accéder à la DB.
* Le conteneur **web** est connecté  est uniquement sur le réseau dmz_net, rendant impossible de se connecté en direct à la base de donnée.


Voici le docker-compose.yml
```
services:
  web:
    build: nginx
    ports:
      - "80:80"
      - "443:443"
    volumes:
      - ./nginx/nginx.conf:/etc/nginx/nginx.conf
      - ./html:/var/www/html
      - ../certificate/letsencrypt/letsencrypt/:/etc/letsencrypt/	
    networks:
      - dmz_net
    depends_on:
      - php

  php:
    build: php
    volumes:
      - ./html/www:/var/www/html/www
    networks:
      - dmz_net
      - db_net
    depends_on:
      - db
    env_file:
      - db.env

  db:
    image: mariadb:11.1
    env_file:
      - ./db/root.env
    volumes:
      - maria-db:/var/lib/mysql
      - ./db/sql/woodytoys.sql:/docker-entrypoint-initdb.d/woodytoys.sql
      - ./db/my-resolve.cnf:/etc/mysql/conf.d/my-resolve.cnf
    networks:
      - db_net

volumes:
  maria-db:

networks:
  dmz_net:
  db_net:
``` 

## 3.2. Configuration d'un utilisateur non privilégié

On a rajouter le fichier my-resolv.cnf :

![image](https://github.com/user-attachments/assets/1b82366c-7194-4c92-b086-aa1ab8dc7afd)

Et ajouter le nouvelle utilisateur dans user.sql :

![image](https://github.com/user-attachments/assets/640c3b21-37d5-4261-9fd0-3bb798a3c4e3)


## 3.3.  Backup de la DB

La commande `docker exec tp6-db-1 mariadb-dump --all-databases -uroot -p"mypass" > ./backup_db/all-databases.sql`

est utilisé pour faire un backup de la db.

![image](https://github.com/user-attachments/assets/bb8cfd01-fc75-4700-9882-8348451f5c17)


## 3.4. Logs de la DB

La commande `docker logs tp6-db-1`

![image](https://github.com/user-attachments/assets/d7f4eb2f-e119-4e31-b036-3202fbbad5c4)

# 4. Sécurisation des communications avec HTTPS

## 4.1. HTTPS via un certificat auto-signé

### 4.1.1. Génération du certificat auto-signé avec OpenSSL

![image](https://github.com/user-attachments/assets/ba6edba3-45a1-4047-896c-872089ab48f7)

### 4.1.2. Configuration de Nginx en HTTPS pour le virtualhost ```www```

Dans le fichier nginx.cnf on a fait en sorte qu'il écoute sur le port 443 et qu'un tentative de connexion sur le port 80, il est redirigé vers le port sécurisé.

![image](https://github.com/user-attachments/assets/fcf9bede-08a3-41e5-b643-6e61742a4a76)

Dans le docker-compose, on a fait en sorte qu'il prenne le certificat en compte.

![image](https://github.com/user-attachments/assets/469072fc-451e-40ed-823e-6b0d4450c244)

On peut voir que le navigateur ne vois pas la connexion comme privé mais on peut quand même l'ouvrir.

![Capture d'écran 2025-03-31 125215](https://github.com/user-attachments/assets/36d13b4f-669e-4413-b67a-367033b07cdf)


## 4.2. Obtention d'un certificat Let's Encrypt pour le site ```www```

Certificat : 

![image](https://github.com/user-attachments/assets/316e6527-d3d0-411e-b25f-d1d885ec2ddf)

Documentez et prouvez la mise en place du certificat let's Encrypt sur vos virtuals hosts.  

{: .question}
>1. Examinez les logs dans le fichier ```/var/log/letsencrypt/letsencrypt.log```
	- Trouvez les trois challenges ACME proposés par let's encrypt, et le token utilisé 
	- Trouvez la configuration nginx temporaire utilisée par certbot pour répondre au challenge
	- Quelle est l'URL où se trouve le token sur votre serveur nginx? 
	- Voyez-vous le certificat reçu? De combien de parties se compose-t-il? 
	- Où sont stockés les fichiers du certificat et de la clé privée générées par ```certbot```?

On n'a temporairement plus de log car on a redémarrer y a pas longtemps.

>2. Vérifiez votre configuration ```nginx```: qu'est ce qui a changé? 

Les clefs ssl on été ajouté et ouvert le port 443.

>3. Vérifiez si votre site web possède à présent un certificat signé par Let's Encrypt et s'il est accepté par votre navigateur

![image](https://github.com/user-attachments/assets/2bb5c8c0-3da5-438d-a793-986453e74db0)


>4. Examinez le certificat reçu avec l'outil OpenSSL, et identifiez les champs indiquant la signature du CA. 

![image](https://github.com/user-attachments/assets/70c7367d-f8e4-474f-bc6e-a19e94be239a)

>5. Vérifiez également le statut HTTPS du second Virtual Host : ```blog.lx-y.ephec-ti.be```.  Que se passe-t-il?  Comment pouvez-vous corriger ça ? 

Un certificat ne couvrant que `www.l1-10.ephec-ti.be` ne comprendras pas `blog.l1-10.ephec-ti.be`
Il faut un certificat wildcard pour régler le problème, ce qui à été fait sur le vps.

## 4.3.  Obtention manuelle d'un certificat pour le domaine

Si vous avez réalisé l'obtention d'un certificat wildcard, documentez la procédure et prouvez qu'elle fonctionne sur votre domaine (par ex. via des screenshots). 

![image](https://github.com/user-attachments/assets/ec5aad56-e8ff-487a-abe0-39370d2409f0)

Il y a un "*" devant l1-10.ephec-ti.be qui montre l'utilisation de la wildcard.
