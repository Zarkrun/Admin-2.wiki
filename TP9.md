# TP9 :  High Throughput on Woodytoys

Noms des auteurs :  arthur gaylor
Date de réalisation : 11-05-25


# 1. Un nouveau service Web pour WoodyToys avec Docker Stack

## Découverte du service Web 

- Expliquez sur votre Wiki pourquoi l'utilisation de la directive `build` ne convient pas dans le contexte Docker Swarm. 

La directive `build` construit le docker à partir d'une image locale alors que `Docker Swarm` attend une image poussée dans un registre Docker.

- Documentez sur votre Wiki les flux de données présents, en vous basant sur un schéma commenté.  

<img src="../img/woody_base.png" width="700" />
<figcaption><small>Stack Woodytoys</small></figcaption>



## Déploiement sur Swarm

- Documentez l'adaptation du service afin de le faire tourner sur Swarm. 
- Documentez vos observation et analyses des limitations, en détaillant les performances chiffrées observées. 
- Documentez votre campagne de mesure


#### Questions 
>1. Est-ce que l'augmentation du nombre de replicas résout les problèmes ? Répondez en comparant les premiers chiffres de performance observés avec des mesures effectuées après la modification.  Pour chacune des trois limitations, commentez les éventuelles améliorations en étant critiques (les limitations artificielles ne sont peut-être pas représentatives de la réalité). 

Augmenté le nombre de replica permet d'augmenter la stabilité d'un service mais dans notre cas cela n'aide pas.

![image](https://github.com/user-attachments/assets/a1fdabd0-2107-4754-86e8-1890a8907833)

>2. Est-ce qu'il y des choses que vous pouvez mettre en place au niveau de Docker Swarm (outre les réplicas) pour améliorer les performances ? (Hints: `healthchecks`(pour l'api) et `placement constraint` (pour la database))

### healthchecks
L'ajout de `healthchecks` permet d'ajouté un outils de diagnostique sur l'état d'un docker.
Cela se fait en ajoutant cette ligne dans le DockerFile 

`HEALTHCHECK CMD /usr/bin/curl --fail http://localhost/ || exit 1`

Elle permet de tester le docker via une commande curl toutes les 30 secondes (par défault), dans un docker cela n'aura pas un impact très important mais dans une docker swarm c'est une autre histoire. Dans un docker swarm un service qui passe de healthy à unhealthy peut être automatiquement tué puis redémarré.

https://statusq.org/archives/2022/02/01/10830/

### placement constraint

Constraint permet de forcer un container sur une node précise comme une node manager pour un service de diagnostique ou pour des raison de sécurité.

![image](https://github.com/user-attachments/assets/465ea495-e28e-43c3-b97f-07f11b62ddea)

https://www.sweharris.org/post/2017-07-30-docker-placement/

# 2. Mise en place d'une cache

- Documentez la mise en place du service Redis
- Documentez les mesures de performances obtenues après cette modification. 
- Analysez ces mesures : Est-ce que cette cache améliore les performances ? de combien ?

# 3. CDN

- Documentez la mise en oeuvre du CDN dans le service Web
- Documentez les mesures de performances obtenues après cette modification. 
- Analysez les résultats obtenus.  
# 4. Database

Citer et expliquer sur votre Wiki une solution pour améliorer les performances au niveau d'une DB? (une brève description et la présentation de l'un ou l'autre avantage, inconvenient, particularité, ... sont suffisants)


Par exemple celle ci:
<img src="../img/woody_cqrs.png" width="700" />