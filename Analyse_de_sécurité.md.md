Voici un schéma de notre configuration actuelle : 

"image"

1) **Identification des biens**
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
| 1  |     | |
| 2  | | |

| # | Intégrité | Vulnérabilités et menaces |
|----|--------------------------|-------|
| 1  |           |  |
| 2  | |  |

| # | Disponibilité  | Vulnérabilités et menaces |
|----|--------------------------|-------|
| 1  |           | |
| 2  |  |  |
  
 
__WEB__

| # | Confidentialité | Vulnérabilités et menaces |
|----|--------------------------|-------|
| 1  |             | |
| 2  | | |

| # | Intégrité | Vulnérabilités et menaces |
|----|--------------------------|-------|
| 1  |           |  |
| 2  | |  |

| # | Disponibilité  | Vulnérabilités et menaces |
|----|--------------------------|-------|
| 1  |           | |
| 2  |  |  |


__PHP__

| # | Confidentialité | Vulnérabilités et menaces |
|----|--------------------------|-------|
| 1  |             | |
| 2  | | |

| # | Intégrité | Vulnérabilités et menaces |
|----|--------------------------|-------|
| 1  |           |  |
| 2  | |  |

| # | Disponibilité  | Vulnérabilités et menaces |
|----|--------------------------|-------|
| 1  |           | |
| 2  |  |  |


__DB__

| # | Confidentialité | Vulnérabilités et menaces |
|----|--------------------------|-------|
| 1  |             | |
| 2  | | |

| # | Intégrité | Vulnérabilités et menaces |
|----|--------------------------|-------|
| 1  |           |  |
| 2  | |  |

| # | Disponibilité  | Vulnérabilités et menaces |
|----|--------------------------|-------|
| 1  |           | |
| 2  |  |  |

Analyse de sécurité : 
| #  | Menace                                       | Probabilité | Impact                                                   | Estimation du risque | Contre-mesure                                                  |
|----|----------------------------------------------|-------------|-----------------------------------------------------------|----------------------|----------------------------------------------------------------|
| 1  | Crash d'un conteneur    | faible | Fort                                                      | Élevé                | Rajout de "restart: unless_stopped" dans le compose up                                              |
| 2  | Perte de donnée du VPS                            | faible | fort |  Critique              | Backup régulière dans notre github                          |
| 3  | Accès non autorisé depuis le réseau          | Moyenne     | Fort                                                      | Élevé                | Sécurisation des accès administrateur et ségrégation en VLANs |
| 4  | Intrusion physique dans le local serveur     | Moyenne     | Fort                                                      | Élevé                | Accès protégé au local                                         |
| 5  | Déni de service (ne peut provenir que du réseau interne) | Faible      | Faible (service non essentiel au fonctionnement de l’entreprise) | Faible               | Système de détection de DoS                                    |


Utilisation de l'ia : Je lui est demandé comment avoir avoir la mise en forme juste au dessus