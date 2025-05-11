# TP8 :  Docker Swarm & High availability


# 1.  Publier une image Docker sur dockerHub

Documentez brièvement l'image que vous avez conçue et publiée sur le Docker Hub, ainsi que les vérifications effectuées pour valider son fonctionnement. 

Je crée un Dockerfile et mon index.html

![image](https://github.com/user-attachments/assets/6fba7d1c-c975-493e-8d7d-6e261acf1373)

![image](https://github.com/user-attachments/assets/1ee151ca-b2ff-4afe-8ffb-1094e79cb44f)

Puis je push mon image sur docker hub docker

![image](https://github.com/user-attachments/assets/96500b58-afcc-4078-9fdd-cc3f5dc41653)


et je la retrouve bien sur docker hub 


![image](https://github.com/user-attachments/assets/734c611c-ab1c-4120-b7f1-cd24c6269bbd)

# 2. Mise en place de votre Swarm

Documentez ce que vous avez mis en place pour obtenir votre Swarm.  En particulier, faites, pour chaque configuration testée, un schéma qui représente votre service avec les différents noeuds du swarm, leurs rôles respectifs et les containers qu'ils font tourner.  Notez, après chaque manipulation, vos observations et les conclusions que vous en tirez.  

Je crée un Swarm 

![image](https://github.com/user-attachments/assets/146d7b9c-aebe-4ffb-a2c0-8aa3bfea4f9f)

je rejoin le swarm entant que worker sur un autre vps 

![image](https://github.com/user-attachments/assets/fc83cf3d-4437-48ac-8fb7-09002931b645)

On voit bien que mon docker est actif 

![image](https://github.com/user-attachments/assets/fc68dc10-9cb0-4ffa-972e-e8f1505a8b45)



## Réponses aux questions

- Comment changer le type d'un node? 
- Quelles commandes `docker node` sont disponibles, et lesquelles pourraient vous être utiles ? 
- Après avoir lancé pour la première fois votre service, sur quels nodes ce service est-il exécuté?  Comment avez-vous obtenu la réponse ?
- Le service a été lancé sur un port spécifique.  Sur quel(s) VPS ce port est-il ouvert ? 
- Que se passe-t'il si vous stoppez un node ?  Et si vous aviez 'scalé' votre service à un seul replica et que vous stoppez le node sur lequel il tourne ?

# 3. DNS Round robin

Documentez la mise en oeuvre du Round Robin DNS, et montrez qu'il fonctionne en documentant les commandes ou manipulations de validation.

On peut voire que ma configuration est bien mise dans le bind sur le containeur DNS

![image](https://github.com/user-attachments/assets/d30b4ca3-a6ee-44f4-b56b-7edc7e606ff7)
   
Je vois bien mes trois VPS s'afficher avec ma requete curl 

![image](https://github.com/user-attachments/assets/f5def330-5c63-40f0-bfb1-a9f046c0be4e)

La page s'affiche bien sur mon navigateur

![image](https://github.com/user-attachments/assets/90c99a85-aecf-4cd6-a247-cebd24bf188a)


# 4. Pour aller plus loin

Documentez vos recherches, manipulations et conclusions sur les trois points d'approfondissement proposés si vous les avez réalisés.  
## 4.1. Sécurité

## 4.2. Configuration (et secrets)

## 4.3 Woodytoys

