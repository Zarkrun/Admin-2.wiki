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

![image](https://github.com/user-attachments/assets/5f4779c7-ce95-4e77-8f06-c4d05b65f466)


### 1.2.2. Configuration du mode autoritaire 

- Pour chacune des trois fonctionnalités listées plus haut, quelle(s) instruction(s) permet sa mise en oeuvre? 
  
  **Interdiction de la récursion et de la mise en cache:**
  ```
  allow-query { any; };
  allow-query-cache { none; };
  ```
  **Requêtes acceptées depuis tout l’Internet (nous souhaitons définir une zone publique):**
  ```
  recursion no;
  ```
- Pourquoi interdit-on la récursion ? 

  - Pour empêcher une attaque DDOS par amplification et limiter une utilisation importante du cpu pour des taches inutiles.

- Devez-vous configurer une zone inverse pour votre sous-domaine ?  Pourquoi ?  

  Non, il ne faut pas configurer une zone inverse car OVH s'en occupe déjà mais on peut en faire une pour et cela donnera des logs plus claire.

Reproduisez ici votre fichier ```named.conf``` ainsi que votre fichier de zone.  Indiquez également pour chacun le lien vers la version courante sur le repository.  

ficher [named.conf](https://github.com/Zarkrun/Admin-2/blob/main/DNS/named.conf)
```
options {
    directory "/var/cache/bind";
    version "not currently available";
    allow-query { any; };
    allow-query-cache { none; };
    recursion no;

    // Active la validation DNSSEC automatique
    dnssec-validation auto;
};

zone "l1-10.ephec-ti.be." {
    type master;
    file "/etc/bind/mazone.zone";
    allow-transfer { none; };
    inline-signing yes;
    dnssec-policy default;
};
```
fichier de zone [mazone.zone](https://github.com/Zarkrun/Admin-2/blob/main/DNS/mazone.zone)

```$ORIGIN l1-10.ephec-ti.be.
$TTL 86400

@    IN    SOA   ns.l1-10.ephec-ti.be. admin.l1-10.ephec-ti.be. (
               2025051101 ; Serial
               14400      ; Refresh
               3600       ; Retry
               1209600    ; Expire
               86400 )    ; Minimum TTL

@         IN    NS    ns.l1-10.ephec-ti.be.
ns        IN    A     54.36.180.176
www       IN    CNAME ns.l1-10.ephec-ti.be.
blog      IN    CNAME ns.l1-10.ephec-ti.be.
```
[mazone.zone](https://github.com/Zarkrun/Admin-2/blob/main/DNS/mazone.zone)

Faites le bilan de la validation : 
- Quelles commandes avez-vous utilisées? 

  Les dig **dig @localhost www.google.com**, **dig@localhost www.\l1-10.ephec-ti.be**

- Quels résultats avez-vous obtenus, et quelles conclusions pouvez-vous en tirer sur le fonctionnement de votre serveur DNS ?  

  Il fonctionne

- Comment avez-vous configuré les logs ? Y avez-vous bien accès ? 

  En modifiant le docker run.

  On y accès via la commande **docker logs dn4**.

## 1.2.3. Construction d'une image pour votre serveur autoritaire

- Documentez votre Dockerfile. 

  [Dockerfile](https://github.com/Zarkrun/Admin-2/blob/main/tp04/Dockerfile)

- Comment avez-vous validé votre image ? 

  Grâce à un dig www.l2-7.ephec.ti.be

## 1.3. Délégation de la zone

- Indiquez ici les deux Resource Records à transférer à la zone parente
  
  - l1-10    IN    NS    ns.l1-10.ephec-ti.be. 
  - ns.l1-10 IN    A     54.36.180.176

- Montrez via des screenshots que la délégation fonctionne.  
 
![image](https://github.com/user-attachments/assets/78d52c43-ca12-4805-bbb0-b8a07a24aeb4)

## 1.4. Validation du serveur autoritaire

- Indiquez le screenshot avec l'état de validation Zonemaster

[validation](https://www.zonemaster.net/fr/result/0c5b1873d15f26c1)

![image](https://github.com/user-attachments/assets/c008aed5-4fa1-493b-87da-a182a3d5fbd6)
![image](https://github.com/user-attachments/assets/596d10e9-b617-4426-9f43-58fc459457b9)
![image](https://github.com/user-attachments/assets/313deaa4-293d-4d31-8331-7916ae53886e)
![image](https://github.com/user-attachments/assets/aca12cfc-beb9-45e9-b4ce-692746ceffd4)


- Expliquez avec vos mots ce que signifie chaque test

  1. Syntaxe : Vérifie que les enregistrements DNS sont bien écrits et conformes aux normes.
  2. Système : S'assure que les serveurs DNS respectent les bonnes pratiques et ne présentent pas de problèmes techniques.
  3. Zone : Analyse la configuration générale de la zone DNS pour détecter d'éventuelles erreurs.
  4. Basique : Contrôle d'éléments comme les enregistrements DNS.
  5. Adresse : Vérifie si les adresses IP des serveurs DNS sont correctes et joignables.
  6. Connectivité : Teste si les serveurs DNS sont accessibles depuis différents réseaux, en IPv4 et IPv6.
  7. Cohérence : Vérifie si toutes les copies des enregistrements DNS sont identiques sur tous les serveurs.
  8. DNSSEC : Teste si la zone est sécurisée avec DNSSEC.
  9. Serveur de nom : Vérifie la configuration des serveurs de noms, leur réponse et leur fonctionnement.
  10. Délégation : Vérifie si les serveurs de noms de la zone sont bien fonctionnels.

- Faites le bilan de cette validation sur votre zone : quels sont les points d'amélioration ?  Si vous pouvez les réalisez, documentez les changements réalisés et montrez bien les screenshots du test de validation Zonemaster avant et après les modifications. 

  - Diversité des AS.

      Cela indique que toutes les adresses de serveur se trouve dans le même AS.

  - Diversité des préfixes IP.

      Cela indique que toutes les adresses de serveur de nom on le même préfixes.

  - Si un enregistrement DNSKEY est présent dans la zone enfant, la zone parente doit avoir un DS.

      Cela indique qu’un enregistrement DNSKEY est présent dans la zone du domaine, mais qu’aucun enregistrement DS correspondant n’est trouvé au niveau du registre parent.

      Cela indique que la chaine de confiance n'est pas complète.

# 2.  Sécurisation DNSSEC

## 2.1. Génération des clés et signature de la zone

- Documentez les modifications effectuées

  Pour activer DNSSEC avec Bind9, il faut ajouter ces lignes dans la config. de la zone :
```
inline-signing yes;
dnssec-policy default;
```

- Après redémarrage de votre serveur, quels changements observez-vous? 

  La zone est maintenant protégé par DNSKEY, grâce aux signatures et aux clés associées générées. De nouveaux enregistrements de signature apparaissent dans la zone.

## 2.2. Validation de la clé publique via la zone parente

- Documentez la procédure de création du record DS
  ```
  dnssec-dsfromkey -2 <zonekey>.key
  ```
    - `dnssec-dsfromkey` génère l'enregistrement DS à partir de la clé DNSSEC.

    - `-2` spécifie l'utilisation de SHA-256.

    - et `<zonekey>.key` le fichier contenant la clé publique KSK de la zone. Il se trouve dans /var/cache/bind

- Reproduisez ici votre record DS. 

l1-10.ephec-ti.be. IN DS 58458 13 2 55A5DE7E5D43419849F40CB80C365638B6EE9FCB12D9BAF10A943CEC8B2555F5

## 2.3. Tester la sécurisation d'une zone DNS

 - Documentez et commentez ici les résultats obtenus en validant votre configuration avec les trois outils mentionnés. 

**Avec [verisign](https://dnssec-analyzer.verisignlabs.com/l1-10.ephec-ti.be)**

![image](https://github.com/user-attachments/assets/01496ebd-aa1b-40ac-b244-edf6c348d9f3)

C'est normal si il y a une erreur avec le record DS car il n'est pas présent dans la zone parente

**Avec un dig**

![image](https://github.com/user-attachments/assets/c515e793-ddec-4864-aedd-ad1c45529742)

On récupère bien le **RRSIG**

![image](https://github.com/user-attachments/assets/425648f9-e8dc-46f4-beb7-7aab91651411)


## 2.4. Configurer un résolveur pour valider le DNSSEC

- Quelle(s) instruction(s) Bind permettent de contrôler si un résolveur effectue une validation DNSSEC ou non?  

`dnssec-validation yes;`
