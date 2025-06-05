![image](https://github.com/user-attachments/assets/45133668-26fb-47ec-a856-e169afd1d541)


Voici un schéma de notre configuration actuelle : 

![diagramme vps](https://github.com/user-attachments/assets/8182d2c1-94ff-4ff4-a66e-7cd398ed7cb0)


1) **Identification des biens**

| # | Asset | Propriété | Importance |
|----|--------------------------|------|-----|
| 1 |  VPS | Physique | Élevée |
| 2 | DNS | Logique | Élevée |
| 3 | serveur mail | Logique  | Élevée |
| 4 | serveur web| | Logique  | Modérée |
| 5 | PHP | Logique | Modérée |
| 6 | DB | Logique | Modérée |
| 7 | réputation de l'entreprise | Logique | Élevée |

- Le VPS
- Le DNS   Il sert a traduire le nom de domaine de mon site a l'ip de mon vps 
- Le serveur mail
- Le serveur web
- Le PHP
- La DB
- La réputation de l'entreprise 

2) **Vulnérabilités et menaces (CIA)**

__VPS__

   Comme nous ne sommes pas propriétaire de la machine en elle-même nous ne pouvons pas la sécuriser en état physique.    
   De ce fait nous ne pouvons que sécuriser la connexion à distance.

| # | Confidentialité         | Vulnérabilités et menaces |
|----|--------------------------|------|
| 1  | Port par défaut ssh    | vulnérabilité |
| 2  | mot de passe OVH | menace |
| 3  | login avec root | menace |


| # | Intégrité| Vulnérabilités et menaces |
|----|--------------------------|-------|
| 1  | Utilisation de Debian  | vulnérabilité |
| 2  | système non mis a jour | vulnérabilité |
| 3  | Aucune backup et de log | vulnérabilité |


| # | Disponibilité  | Vulnérabilités et menaces |
|----|--------------------------|-------|
| 1  | Aucun pare-feu             | menace |
| 2  | Attaque brute force | menace |
  
 
__DNS__

| # | Confidentialité | Vulnérabilités et menaces |
|----|--------------------------|-------|
| 1  | ID Spoofing      | menace |
| 2  | DNS Tunneling | menace |

| # | Intégrité | Vulnérabilités et menaces |
|----|--------------------------|-------|
| 1  | Cache Poisoning  | menace |
| 2  | Pas de DNSSEC | vulnérabilité |

| # | Disponibilité  | Vulnérabilités et menaces |
|----|--------------------------|-------|
| 1  | Déni de service      | menace |
| 2  | Récursivité DNS activée | vulnérabilité |
| 3  | Pas de Chiffrement DNS  | vulnérabilité |


__MAIL__

| # | Confidentialité | Vulnérabilités et menaces |
|----|--------------------------|-------|
| 1  | Interception des mails sans TLS | vulnerabilité |
| 2  | Relais ouvert | vulnerabilité |

| # | Intégrité | Vulnérabilités et menaces |
|----|--------------------------|-------|
| 1  | Modification des contenus | vulnerabilité |
| 2  | Spoofing | vulnerabilité |

| # | Disponibilité  | Vulnérabilités et menaces |
|----|--------------------------|-------|
| 1  | Saturation de la file | vulnerabilité |
| 2  | Flood SMTP | menace |
  
 
__WEB__ avec PHP et DB

| # | Confidentialité | Vulnérabilités et menaces |
|----|--------------------------|-------|
| 1  |       Utilisation de HTTP      | menace |
| 2  | Pas de TLS | vulnérabilité |
| 3  | Pas de logs | vulnérabilité |

| # | Intégrité | Vulnérabilités et menaces |
|----|--------------------------|-------|
| 1  | DB non sécurisé      | vulnérabilité  |
| 2  | Pas de chaine de confiance |  vulnérabilité |
| 3  | service non mis a jour | vulnérabilité |

| # | Disponibilité  | Vulnérabilités et menaces |
|----|--------------------------|-------|
| 1  | Pas de DMZ    | vulnérabilité |

3) **Analyse des risques**

| #  | Menace                         | Probabilité | Impact | Estimation du risque | Contre-mesure                                      |
|----|--------------------------------|-------------|--------|----------------------|----------------------------------------------------|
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