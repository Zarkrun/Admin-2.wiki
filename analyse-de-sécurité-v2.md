Voici un schéma de notre configuration actuelle : 


![image](https://github.com/user-attachments/assets/7912923b-130b-43ac-a764-517edcd2479a)


VPS ouvert sur le port 53822 protéger par un parefeu ufw qui gèrent nos port ouverts (80,443,993,...)

DNS : Docker DNS utilisant le port 53 (DNS) avec comme ip 172.23.0.2

PHP : Docker PHP avec comme ip 172.19.0.3 pour la dmz_net et ip 172.18.0.2 pour la dmz_db

DB : Docker MariaDB avec comme ip 172.18.0.2

Web : Docker nginx utilisant les ports 80 (HTTP) et 443 (HTTPS) avec comme ip 172.18.0.3

Mail : Docker Mail utilisant le port 465 (SMTPS) et 993 (IMAPS)

DMZ : On utilise 2 DMZ, une dmz_net utilisés par le docker web et le docker PHP avec comme port 9000 et une dmz_db utilisés par le docker MariaDB et le docker PHP avec comme port 3306


## 1) **Identification des biens**

| # | Asset | Propriété | Importance | Description |
|---|--------------------------|------|-----|-----|
| 1 | VPS   | Physique | Élevée | _Trois machines chez OVH._ |
| 2 | DNS   | Logique | Élevée | _Service DNS autoritaire pour la zone l1-10.ephec-ti.be, facilitant la résolution des noms de domaine._ |
| 3 | Mail | Logique  | Élevée | _Platforme de messagerie contenant les mails et comptes des utilisateurs des mails Woodytoys._ |
| 4 | _Backups_ | _Logique_ | _Modérée_ | _Données sauvegardées pour assurérer la continuiter des services en cas de dysfonctionnement._ |
| 5 | Site web | Logique | Faible | _Présence en ligne de Woodytoys, permettant aux utilisateurs de consulter les produits et les informations clés._ |
| 6 | _Accès à la DB_ | Logique | Modérée | _Accès à la base de donnée._  |
| 7 | _données dans la DB_ | _Logique_ | _Élevée_ | _Système de gestion de base de données stockant les informations sur les produits proposés par Woodytoys._ |


## 2) **Vulnérabilités et menaces (CIA)**

_**Contexte**_ : Le système est hébergé sur un VPS dont nous ne sommes pas propriétaires. Cela signifie que nous ne pouvons pas en garantir la sécurité physique. Par conséquent, notre action se limite à sécuriser la connexion à distance et les services exposés.

_**Port ssh :** _
Dans le cadre d’une connexion distante non sécurisée, l’utilisation du port SSH par défaut (22) représente une vulnérabilité courante. Ce port est régulièrement scanné sur Internet, ce qui en fait une cible privilégiée pour les attaques par brute-force. Lorsque cette configuration est combinée à la possibilité de se connecter directement en tant que root, le risque est d’autant plus élevé : en cas de succès, l’attaquant obtient un accès complet au système.

_**Mise à jour :**_
Au-delà de l'accès initial, la sécurité globale du système repose sur la mise à jour régulière de l’environnement. Un système ou des services non maintenus à jour — que ce soit le système d’exploitation principal ou des applications contenues dans des services comme Docker — peuvent contenir des vulnérabilités connues. Celles-ci peuvent être exploitées pour compromettre le serveur et propager une attaque.

_**Logging et Backup :**_
Un autre point critique est l’absence de journaux et de sauvegardes. Sans logs, il est impossible de détecter ou d’analyser un incident de sécurité. Sans backups, aucun retour à un état antérieur n’est possible en cas de défaillance ou de compromission. Par ailleurs, un pare-feu non configuré expose l’ensemble des services à Internet, ce qui augmente considérablement la surface d’attaque. L'absence de séparation réseau (DMZ) aggrave cette exposition : si un service est compromis, les autres peuvent rapidement être affectés par effet de cascade.

_**Attaque sur le DNS :**_
Le service DNS constitue également un point d’entrée pour des attaques. Il peut être la cible d’un cache poisoning via spoofing d’identifiants, ou être exploité dans des attaques DDoS. Le DNS tunneling peut permettre à un attaquant de voler des données ou de contourner les contrôles réseau, notamment les pares-feux, si la configuration n’est pas correctement sécurisée.

_**Absence de chiffrement TLS :**_
Le serveur de messagerie, enfin, présente plusieurs risques spécifiques. En l’absence de chiffrement TLS, les courriels peuvent être interceptés durant leur transmission. Une mauvaise configuration en relais ouvert permettrait à un tiers d’utiliser notre serveur pour envoyer du spam ou des messages malveillants. L’utilisation du protocole SMTP non sécurisé, au lieu de SMTPS, expose les identifiants d’utilisateurs à l’interception. Enfin, une attaque par flood SMTP peut saturer les files d’attente, provoquant des retards ou des pertes dans la réception de courriels légitimes.

_**Service Web :**_
_Le service web représente une surface d’attaque importante, car il est accessible publiquement. L’utilisation du protocole HTTP sans chiffrement expose les échanges entre utilisateurs et serveur à l’interception ou à la modification par un attaquant. De plus, si les composants du site ne sont pas régulièrement mis à jour, des vulnérabilités connues peuvent être exploitées pour compromettre le système._

## 3) **Analyse des risques**

| #   | Menace                                      | Probabilité   | Impact    | Estimation du risque | Contre-mesure                                                                                      |
|-----|---------------------------------------------|---------------|-----------|---------------------|--------------------------------------------------------------------------------------------------|
| 1   | Port par défaut ssh                          | Très élevée   | Critique  | Très élevée         | Modification du port SSH (changer 22 en 53822)                                                   |
| 2   | Login avec root                             | Élevée        | Critique  | Élevée              | Update de la config SSH pour interdire le login root                                             |
| 3   | Système non mis à jour                       | Élevée        | Modérée   | Modérée             | Mise à jour régulière du système (`apt update && apt upgrade`)                                   |
| 4   | Aucun backup et logging                      | Modérée       | Modérée   | Modérée             | Mise en place d'un backup externe des données (ex: GitHub, stockage cloud sécurisé)              |
| 5   | Aucun pare-feu                              | Très élevée   | Critique  | Très élevée         | Activation et configuration de UFW (firewall)                                                   |
| 6   | DNS - ID Spoofing                           | Élevée        | Élevée    | Élevée              | Installation et configuration de DNSSEC                                                         |
| 7   | DNS - DNS Tunneling                         | Élevée        | Élevée    | Élevée              | Installation et configuration de DNSSEC                                                         |
| 8-10| Mail - Pas de certificat TLS, Relais ouvert, Utilisation de SMTP au lieu de SMTPS | Élevée        | Élevée    | Élevée              | Installation de certificats SSL/TLS (Let's Encrypt), implémentation DKIM/DMARC/SPF               |
| 11  | Mail - Saturation de la file / Flood SMTP  | Moyenne       | Élevée    | Élevée              | Mise en place de limites de connexion, filtrage anti-spam, surveillance des logs                  |
| 12  | Serveur Web - Utilisation de HTTP           | Élevée        | Fort      | Critique            | Implémentation de HTTPS via certificat SSL/TLS                                                  |
| 13  | Serveur Web - Pas de logs                   | Moyenne       | Modéré    | Modéré              | Activation des logs d’accès et d’erreur          |
| 14  | DB - Mot de passe par défaut                 | Moyenne       | Élevée    | Élevée              | Changement obligatoire des mots de passe par défaut, mise en place d’une politique de mots de passe sécurisés |
| 16  | VPS/Docker - Pas de DMZ                      | Moyenne       | Élevée    | Élevée              | Mise en place d’une DMZ, segmentation réseau entre services                                       |
| 17  | Crash d'un conteneur                         | Faible        | Fort      | Élevé               | Configuration `restart: unless-stopped` dans `docker-compose`            |


## 4) **Contre-mesures**

**VPS**  
Voir risques #1, #2, #3, #4, #5

- Modification du port SSH (autre que 22)  
  Pour réduire les tentatives de scan automatisé et les attaques par force brute.  
  _→ Risque #1_

- Création d’un utilisateur à privilèges restreints  
  Pour éviter l’utilisation d’un compte trop puissant et limiter les dégâts en cas de compromission.  
  _→ Risque #2_

- Mise à jour régulière du système d’exploitation  
  Pour corriger les vulnérabilités connues et renforcer la stabilité du système.  
  _→ Risque #3_

- Désactivation de l’accès SSH pour root  
  Pour interdire toute connexion directe au compte administrateur, réduisant ainsi les risques de prise de contrôle.  
  _→ Risque #2_

- Configuration d’un pare-feu avec UFW  
  Pour restreindre les connexions réseau aux seuls ports nécessaires au bon fonctionnement du service.  
  _→ Risque #5_

- Mise en place de sauvegardes régulières  
  Pour assurer la récupération rapide en cas de perte de données ou d’incident système.  
  _→ Risque #4_

- Installation de Fail2ban  
  Pour bloquer automatiquement les adresses IP qui effectuent des tentatives de connexion infructueuses répétées, en particulier sur SSH.  
  _→ Risque #1_

**DNS**  
Voir risques #6, #7

- Activation de DNSSEC  
  Pour garantir l’authenticité des réponses DNS et empêcher l’empoisonnement de cache (DNS spoofing).  
  _→ Risque #6, #7_

- Chaîne de confiance DNS  
  Pour s’assurer que chaque niveau de la hiérarchie DNS peut être vérifié de manière fiable.  
  _→ Risque #6, #7_

- Délégation correcte de zone DNS  
  Pour éviter les redirections malveillantes en s’assurant que les serveurs autorisés sont bien déclarés.  
  _→Risque #6, #7_

**Mail**  
Voir risques #8-11

- TLS forcé pour les communications SMTP  
  Pour chiffrer les échanges de mails entre serveurs et éviter leur interception.  
  _→ Risque #8-10_

- Mise en place des mécanismes SPF, DKIM et DMARC  
  Pour empêcher le spoofing (usurpation d’identité de l’expéditeur) et limiter le spam.  
  _→ Risque #8-10_

- Fermeture du relais SMTP ouvert  
  Pour empêcher que le serveur ne soit utilisé comme plateforme d’envoi de spam par des tiers.  
  _→ Risque #8-10_

- Utilisation de SMTPS au lieu de SMTP  
  Pour assurer une sécurisation systématique des échanges en utilisant un port dédié aux connexions chiffrées.  
  _→ Risque #8-10_

- Mise en place de limites de connexion, filtrage anti-spam, surveillance des logs  
  Pour éviter la saturation de la file d’attente et limiter les attaques par flood SMTP.  
  _→ Risque #11_

**Web (avec PHP et base de données)**  
Voir risques #3, #4, #5, #12, #13, #14, #16, #17

- Implémentation de HTTPS avec certificat Let’s Encrypt  
  Pour chiffrer les communications entre le client et le serveur web.  
  _→ Risque #12_

- Mise à jour régulière des services web (Apache, PHP, etc.)  
  Pour réduire les risques liés à des vulnérabilités connues.  
  _→ Risque #3, #12_

- Utilisation d’un utilisateur non privilégié pour la base de données  
  Pour limiter l’impact en cas de compromission de l’application web.  
  _→ Risque #14, #16_

- Activation des logs pour la base de données et le serveur web  
  Pour assurer un suivi des activités, identifier les anomalies et permettre un audit de sécurité.  
  _→ Risque #13_

- Sauvegarde régulière de la base de données  
  Pour garantir la disponibilité et l’intégrité des données en cas d’incident.  
  _→ Risque #4, #14_

- Ouverture uniquement des ports nécessaires (HTTP/HTTPS)  
  Pour réduire la surface d’attaque en exposant uniquement les services indispensables.  
  _→ Risque #5, #12_

- Isolation réseau via une DMZ  
  Pour contenir les attaques et éviter la propagation aux systèmes internes.  
  _→ Risque #16_

- Utilisation d’images Docker versionnées (éviter latest)  
  Pour assurer une meilleure traçabilité, éviter les mises à jour imprévues et conserver un environnement stable.  
  _→ Risque #3, #17_


## 4) **Planification de la gestion en cas d’attaque**

L’ensemble des services numériques de l’entreprise (site web, messagerie, base de données, DNS, etc.) est hébergé sur un VPS. En cas d’incident, il est important de définir des objectifs de reprise pour garantir la continuité d’activité et limiter l’impact sur les utilisateurs et les données.

### __RTO – Recovery Time Objective__

Le RTO représente le temps maximal durant lequel un service peut rester indisponible sans compromettre l’activité.

- Pour le site web, la disponibilité est essentielle à l’image de l’entreprise et à la relation client. Le délai de rétablissement visé est de moins de 2 heures.

- La base de données, cœur du fonctionnement applicatif, doit être remise en service dans un délai équivalent de 2 heures, idéalement simultanément avec le site web.

- Le service de messagerie est important pour la communication, mais peut tolérer une latence modérée. La reprise est estimée à moins de 4 à 6 heures, les messages étant généralement mis en file d’attente côté expéditeur.

- Le serveur DNS, indispensable à la résolution de noms, doit être opérationnel en moins de 2 heures, car son indisponibilité affecterait tous les autres services.

- L’accès au VPS (SSH) est prioritaire pour toute opération de dépannage. Le RTO pour ce service est de moins de 2 heures.

Ces délais sont alignés avec les exigences de disponibilité des services et les moyens techniques mis en place, comme les sauvegardes, la surveillance et la documentation de reprise.

### __RPO – Recovery Point Objective__

 Le RPO définit la quantité de données qu’il est acceptable de perdre en cas de restauration après incident.

- Pour la base de données, dont les données sont sensibles et évolutives, un RPO de 1 heure est fixé. Cela impose des sauvegardes fréquentes.

- Pour le système de messagerie, un RPO de 2 heures est tolérable.  Au delà, le nombre de messages perdus sera trop important et risque de frustré les clients.

- Les fichiers web (code source, pages, ressources statiques) changent peu fréquemment. Une sauvegarde quotidienne suffit, avec un RPO de 24 heures.

- Les configurations système et les zones DNS évoluent rarement. Un RPO de 24 heures est également suffisant pour garantir une reprise stable et cohérente.



--------
Groupe  L1-10 Lamand Gaylor, Gavage Arthur