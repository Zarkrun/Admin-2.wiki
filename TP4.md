# # TP4 : Mise en place et sécurisation du DNS public


Noms des auteurs :  Arthur Gaylor
Date de réalisation : 23-03-25

# 1. Installation et configuration de Bind en tant que serveur autoritaire sur un VPS

Pour pouvoir disposer d'un DNS public, il faut avant tout disposer d'un **nom de domaine**.  Nous utiliserons comme domaine parent le domaine **ephec-ti.be**, et chacun de votre groupe disposera de son propre sous-domaine, nommé selon le pattern suivant : ```l[1|2]-[#groupe].ephec-ti.be```. Par exemple, le groupe 2TL1-1 disposera du nom de domaine ```l1-1.ephec-ti.be```.     
## 1.1. Préparation

### Mise en place de l'environnement de travail.  

**Organisation du VPS**

vps/imageCrea/folder
- /Dockerfile
- /index.html
- /mazone.zone
- /named.conf
- /html/

Quelle sera votre hiérarchie de répertoires?  

**Votre repository Github et son Wiki**

Quelle structure allez-vous donner au repository et au wiki ?  

https://github.com/Zarkrun/Admin-2/
- /tp1/
- /tp2/
- /tp3/
- /tp4/

https://github.com/Zarkrun/Admin-2/wiki/
- /TP01
- /TP02
- /TP03
- /TP04

**Méthode de configuration**

Quelle procédure de gestion des configurations votre groupe a-t'il choisi ? 

bind mount

### Nom de domaine 

**www.l1-10.ephec-ti.be**

## 1.2. Mise en place du serveur autoritaire

### 1.2.1 Premier test du container

Qu'observez-vous comme comportement pré-défini dans ce serveur Bind?  Indiquez vos observations et vos conclusions.  

Le dig sur www.google.com fonctionne.

### 1.2.2. Configuration du mode autoritaire 

- Pour chacune des trois fonctionnalités listées plus haut, quelle(s) instruction(s) permet sa mise en oeuvre? 
1. allow-query { any; };
2. allow-query-cache { none; };
3. recursion no;

- Pourquoi interdit-on la récursion ? 
1. Pour empécher une attaque DDOS par amplification et limiter une utilisation importante du cpu pour des taches inutiles

- Devez-vous configurer une zone inverse pour votre sous-domaine ?  Pourquoi ?  

Non, il ne faut pas configurer une zone inverse car il y a une seul adresse ip.

Reproduisez ici votre fichier ```named.conf``` ainsi que votre fichier de zone.  Indiquez également pour chacun le lien vers la version courante sur le repository.  

Faites le bilan de la validation : 
- Quelles commandes avez-vous utilisées? 

Les dig **dig @localhost www.google.com**, **dig@localhost www.\l1-10.ephec-ti.be**

- Quels résultats avez-vous obtenus, et quelles conclusions pouvez-vous en tirer sur le fonctionnement de votre serveur DNS ?  

Google ne fonctionne pas mais **l1-10.ephec-ti.be** oui, pour accéder à google nous avons besoin de la récursion.

- Comment avez-vous configuré les logs ? Y avez-vous bien accès ? 

En modifiant le docker run.

On y accès via la commande **docker logs dn4**.

## 1.2.3. Construction d'une image pour votre serveur autoritaire

- Documentez votre Dockerfile. 

https://github.com/Zarkrun/Admin-2/blob/main/tp04/Dockerfile

- Comment avez-vous validé votre image ? 

Idem qu'avant, avec les dig

## 1.3. Délégation de la zone

- Indiquez ici les deux Resource Records à transférer à la zone parente
  l1-10    IN    NS    ns.l1-10.ephec-ti.be. 
  ns.l1-10 IN    A     54.36.180.176
- Montrez via des screenshots que la délégation fonctionne.  
 
![image](https://github.com/user-attachments/assets/78d52c43-ca12-4805-bbb0-b8a07a24aeb4)


## 1.4. Validation du serveur autoritaire

- Indiquez le screenshot avec l'état de validation Zonemaster

![image](https://github.com/user-attachments/assets/7dfa05cc-2cbe-4302-988c-dd328750c773)

- Expliquez avec vos mots ce que signifie chaque test
- Faites le bilan de cette validation sur votre zone : quels sont les points d'amélioration ?  Si vous pouvez les réalisez, documentez les changements réalisés et montrez bien les screenshots du test de validation Zonemaster avant et après les modifications. 

