![image](https://github.com/user-attachments/assets/45133668-26fb-47ec-a856-e169afd1d541)


Voici un schéma de notre configuration actuelle : 

![schemav2](https://github.com/user-attachments/assets/b94393f8-55f3-4893-b1cf-2f3db112b9e0)

1) **Identification des biens**

| # | Asset | Propriété | Importance |
|---|--------------------------|------|-----|
| 1 | VPS   | Physique | Élevée |
| 2 | DNS   | Logique | Élevée |
| 3 | serveur mail | Logique  | Élevée |
| 4 | serveur web | Logique  | Modérée |
| 5 | PHP   | Logique | Modérée |
| 6 | DB    | Logique | Modérée |

2) **Vulnérabilités et menaces (CIA)**

__VPS__

   Comme nous ne sommes pas propriétaire de la machine en elle-même nous ne pouvons pas la sécuriser en état physique.    
   De ce fait nous ne pouvons que sécuriser la connexion à distance.

| #  | Item      | Vulnérabilité | Menace |
|----|----------------------|---------------|--------|
| 1  | Port par défaut ssh  | Souvent scanné sur Internet | Risque d'attaque par brute force par un cybercriminel | 
| 2  | login avec root      | Un accès root permet d'avoir un accès complet au système | En cas de login avedc root, tout le système peut être compromis |
| 3  | système non mis a jour | Risque de faille de sécurité | Utilisation d'une faille pour prendre le contrôle d'un asset |
| 4  | Aucun backup et logging | - | Aucune moyen de savoir ce qui s'est passé en cas de problème |
| 5  | Aucun pare-feu | tous les services du serveur peuvent être accéder depuis l'extérieur | un cybercriminel pourrait utiliser une faille ou un service non sécurisé pour compromettre le système |
| 6  | DNS | ID Spoofing      | - Empoisonnement du cache par un cybercriminel qui envoie de fausse réponse (Cache Poisoning)
- Une attaque DDOS par amplification pour inonder le serveur de requêtes |
| 7  | DNS | DNS Tunneling | Utilisation du DNS pour exfiltrer des données et passer outre le pare-feu |
| 8  | Mail | Pas de certificat TLS | Un cybercriminel peut intercepter les mails |
| 9  | Mail | Relais ouvert | Utilisation de notre serveur mail pour envoyer de faux mails, spam (risque de blocage de notre serveur)|
| 10 | Mail | Utilisation de SMTP au lieu de SMTPS | Interception des identifiants, modification du contenu des mails, ... |
| 11 | Mail | Saturation de la file/Flood SMTP | Saturation du serveur mail et blocage du traitement des mails légitimes |
| 12 | Serveur Web | Utilisation de HTTP | Site non sécurisé, tout passe en clair sur le réseau, risque d'attaque de man-in-the-middle  |
| 13 | Serveur Web | Pas de logs | Impossibilité d'analyser ce qui s'est passé en cas de problème ou d'attaque sur le serveur |
| 14 | DB | Mot de passe par défaut | Tout le monde pouvait se connecter à la base de données  |
| 15 | VPS | service non mis à jour | Risque d'avoir des vulnérabilités accessible pour des cybercriminels |
| 16 | VPS/Docker | Pas de DMZ    | Une image docker compromise pourrait accéder à d'autres images et les corrompre également |

3) **Analyse des risques**

| #  | Menace                         | Probabilité | Impact   | Estimation du risque | Contre-mesure                                      |
|----|--------------------------------|-------------|----------|----------------------|----------------------------------------------------|
| 1  | Port par défaut ssh            | Très élevée | Critique | Très élevée          | Modification du port SSH (changer 22 en 53822) | 
| 2  | login avec root      | Elevée | Critique | Elevée | Update de la confif ssh pour interdire le login root |
| 3  | système non mis a jour | Elevée  | Modérée | Modérée | Mise à jour du système (apt update & apt upgrade) |
| 4  | Aucun backup et logging | Modérée | Modérée | Modérée | Mise en place d'un backup externe des données (sur github) |
| 5  | Aucun pare-feu | Très élevée | Critique | Très élevée | Activation et configuration de ufw (firewall) |
| 6  | DNS | ID Spoofing | Elevée | Elevée | Elevée | Installation et configuration de DNSSEC |
| 7  | DNS | DNS Tunneling | Elevée | Elevée | Elevée | Installation et configuration de DNSSEC |
| 8  | Mail | - Pas de certificat TLS 
- Relais ouvert 
- Utilisation de SMTP au lieu de SMTPS 
| Elevée | Elevée | Elevée | Installatiuon de certificats OPENSSL et Let's Encrypt pour utilisation de SMTPS au lieu de SMTP |
| 11 | Mail | Saturation de la file/Flood SMTP | Saturation du serveur mail et blocage du traitement des mails légitimes |
| 12 | Serveur Web | Utilisation de HTTP | Site non sécurisé, tout passe en clair sur le réseau, risque d'attaque de man-in-the-middle  |
| 13 | Serveur Web | Pas de logs | Impossibilité d'analyser ce qui s'est passé en cas de problème ou d'attaque sur le serveur |
| 14 | DB | Mot de passe par défaut | Tout le monde pouvait se connecter à la base de données  |
| 15 | VPS | service non mis à jour | Risque d'avoir des vulnérabilités accessible pour des cybercriminels |
| 16 | VPS/Docker | Pas de DMZ    | Une image docker compromise pourrait accéder à d'autres images et les corrompre également |

| 1  | Données envoyées en clair (HTTP)| Élevée      | Fort   | Critique             | Implémentation de HTTPS                           |
| 2  | Spam depuis le service mail | Élevée | Fort | Critique | Implémentation de DKIM/DMARC/SPF |
| 3  | Crash d'un conteneur           | Faible      | Fort   | Élevé                | `restart: unless-stopped` dans le `docker-compose` |
| 4 | Perte de données du VPS        | Faible      | Fort   | Critique             | Backups réguliers dans GitHub                      |

4) **Contre-mesures**

__VPS__

-Mise a jour du système d'exploitation

-Modification du port SSH

-Création d'un utilisateur avec des droits restreints

-Désactivation de l'accès SSH de l'utilisateur root

-Configuration d'un pare-feu ufw

-Mise en place de Fail2ban

-Backup plus fréquente

----------------------
__DNS__


-Activation de DNSSEC

-Chaîne de confiance

-Délégation de zone

----------------------

__MAIL__

-Sécurisation du serveur mail (TLS forcé, SPF/DKIM/DMARC)

----------------------

__WEB__ avec PHP et DB


-Mise en place de HTTPS

-Sécurisation de la DB

-Mise a jour des services

-Seul web actif en TCP/UDP

-Utilisation d'image mis a jour (Pas de latest)

-Isolation avec DMZ

-Configuration d’un utilisateur non privilégié pour la DB

-Backup de la DB

-Logs de la DB 

-Certificat Let’s Encrypt

----------------------

4) **Planification de la gestion en cas d’attaque**


Nous essayons de n'avoir que 2h de RPO 

Le RTO maximal est de 5h

En attendant la réparation de l'image principale on utilisera une image de secours.




Utilisation de l'ia : Je lui est demandé comment avoir la mise en forme des tableaux