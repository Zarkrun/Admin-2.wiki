Voici un schéma de notre configuration actuelle : 


![image](https://github.com/user-attachments/assets/11ec2494-888d-409d-a719-c7e7f7ed15f4)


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

| #  | Menace                                             | Vulnérabilité                                               | Probabilité   | Impact    | Estimation du risque | Contre-mesure                                                                                      |
|----|----------------------------------------------------|--------------------------------------------------------------|---------------|-----------|----------------------|------------------------------------------------------------------------------------------------------|
| 1  | Scan automatisé des ports SSH                      | Utilisation du port SSH par défaut (22)                      | Très élevée   | Critique  | Très élevée           | Modifier le port SSH (ex. 53822), limiter avec pare-feu, activer fail2ban                          |
| 2  | Brute-force SSH                                     | Connexion SSH autorisée en root                              | Élevée        | Critique  | Élevée                | Désactiver login root, activer l’authentification par clé                                           |
| 3  | Exploitation de failles connues                    | Système non mis à jour                                       | Élevée        | Modérée   | Modérée               | Mises à jour régulières (`apt update && apt upgrade`)                                               |
| 4  | Perte de données ou d’audit                        | Absence de sauvegarde et de logs                             | Modérée       | Modérée   | Modérée               | Mise en place de sauvegardes externes et d’un système de journalisation                             |
| 5  | Intrusion réseau non autorisée                     | Aucun pare-feu en place                                      | Très élevée   | Critique  | Très élevée           | Activer et configurer un pare-feu comme UFW                                                         |
| 6  | Usurpation de réponse DNS                          | Absence de vérification d’intégrité DNS                      | Élevée        | Élevée    | Élevée                | Implémenter DNSSEC                                                                                  |
| 7  | Exfiltration ou contournement de filtrage réseau   | DNS Tunneling non détecté                                    | Élevée        | Élevée    | Élevée                | Détection d’anomalies DNS, filtrage DNS strict                                                      |
| 8  | Interception ou usage abusif des emails            | Pas de TLS, relais ouvert, SMTP non sécurisé                 | Élevée        | Élevée    | Élevée                | TLS (Let's Encrypt), bloquer le relais ouvert, configurer SPF/DKIM/DMARC                            |
| 9  | Saturation du service mail (attaque SMTP Flood)    | Absence de limitation de file d’attente ou filtrage          | Moyenne       | Élevée    | Élevée                | Limites de connexions, filtrage anti-spam, analyse des logs                                         |
| 10 | Interception de données Web                        | Utilisation du protocole HTTP                                | Élevée        | Fort      | Critique              | Redirection vers HTTPS, certificat SSL/TLS                                                          |
| 11 | Impossibilité de détecter une compromission        | Pas de logs sur le serveur Web                               | Moyenne       | Modéré    | Modéré                | Activer et stocker les logs d’accès et d’erreur                                                     |
| 12 | Compromission de base de données                   | Mots de passe par défaut                                     | Moyenne       | Élevée    | Élevée                | Modifier les mots de passe par défaut, appliquer une politique de mot de passe                     |
| 13 | Propagation d'une attaque dans le réseau interne   | Pas de DMZ ou de segmentation réseau                         | Moyenne       | Élevée    | Élevée                | Mise en place d’une DMZ, cloisonnement réseau Docker/VPS                                            |
| 14 | Perte de service après plantage                    | Conteneur non configuré pour redémarrer                      | Faible        | Fort      | Élevé                 | Configuration `restart: unless-stopped` ou `always` dans `docker-compose.yml`                      |



## 4) **Contre-mesures**

**VPS**  
Voir risques #1, #2, #3, #4, #5

- Modification du port SSH (autre que 22)  
  Pour réduire les tentatives de scan automatisé et les attaques par force brute.  
  _→ Risque #1_ :ok: 

- Création d’un utilisateur à privilèges restreints  
  Pour éviter l’utilisation d’un compte trop puissant et limiter les dégâts en cas de compromission.  
  _→ Risque #2_ :ok: 

- Mise à jour régulière du système d’exploitation  
  Pour corriger les vulnérabilités connues et renforcer la stabilité du système.  
  _→ Risque #3_ :ok: 

- Désactivation de l’accès SSH pour root  
  Pour interdire toute connexion directe au compte administrateur, réduisant ainsi les risques de prise de contrôle.  
  _→ Risque #2_ :ok: 

- Configuration d’un pare-feu avec UFW  
  Pour restreindre les connexions réseau aux seuls ports nécessaires au bon fonctionnement du service.  
  _→ Risque #5_ :ok: 

- Mise en place de sauvegardes régulières  
  Pour assurer la récupération rapide en cas de perte de données ou d’incident système.  
  _→ Risque #4_ :x: elle est manuelle

- Installation de Fail2ban  
  Pour bloquer automatiquement les adresses IP qui effectuent des tentatives de connexion infructueuses répétées, en particulier sur SSH.  
  _→ Risque #1_ :ok: 

**DNS**  
Voir risques #6, #7

- Activation de DNSSEC  
  Pour garantir l’authenticité des réponses DNS et empêcher l’empoisonnement de cache (DNS spoofing).  
  _→ Risque #6, #7_ :ok: 

- Chaîne de confiance DNS  
  Pour s’assurer que chaque niveau de la hiérarchie DNS peut être vérifié de manière fiable.  
  _→ Risque #6, #7_ :ok: 

- Délégation correcte de zone DNS  
  Pour éviter les redirections malveillantes en s’assurant que les serveurs autorisés sont bien déclarés.  
  _→Risque #6, #7_ :ok: 

**Mail**  
Voir risques #8-11

- TLS forcé pour les communications SMTP  
  Pour chiffrer les échanges de mails entre serveurs et éviter leur interception.  
  _→ Risque #8-10_ :x: 

- Mise en place des mécanismes SPF, DKIM et DMARC  
  Pour empêcher le spoofing (usurpation d’identité de l’expéditeur) et limiter le spam.  
  _→ Risque #8-10_ :ok: 

- Fermeture du relais SMTP ouvert  
  Pour empêcher que le serveur ne soit utilisé comme plateforme d’envoi de spam par des tiers.  
  _→ Risque #8-10_ :ok: 

- Utilisation de SMTPS au lieu de SMTP  
  Pour assurer une sécurisation systématique des échanges en utilisant un port dédié aux connexions chiffrées.  
  _→ Risque #8-10_ :x: 

- Mise en place de limites de connexion, filtrage anti-spam, surveillance des logs  
  Pour éviter la saturation de la file d’attente et limiter les attaques par flood SMTP.  
  _→ Risque #11_ :x: 

**Web (avec PHP et base de données)**  
Voir risques #3, #4, #5, #12, #13, #14, #16, #17

- Implémentation de HTTPS avec certificat Let’s Encrypt  
  Pour chiffrer les communications entre le client et le serveur web.  
  _→ Risque #12_ :ok: 

- Mise à jour régulière des services web (Apache, PHP, etc.)  
  Pour réduire les risques liés à des vulnérabilités connues.  
  _→ Risque #3, #12_ :x: 

- Utilisation d’un utilisateur non privilégié pour la base de données  
  Pour limiter l’impact en cas de compromission de l’application web.  
  _→ Risque #14, #16_ :ok: 

- Activation des logs pour la base de données et le serveur web  
  Pour assurer un suivi des activités, identifier les anomalies et permettre un audit de sécurité.  
  _→ Risque #13_ :ok: 

- Sauvegarde régulière de la base de données  
  Pour garantir la disponibilité et l’intégrité des données en cas d’incident.  
  _→ Risque #4, #14_ :x: 

- Ouverture uniquement des ports nécessaires (HTTP/HTTPS)  
  Pour réduire la surface d’attaque en exposant uniquement les services indispensables.  
  _→ Risque #5, #12_ :ok: 

- Isolation réseau via une DMZ  
  Pour contenir les attaques et éviter la propagation aux systèmes internes.  
  _→ Risque #16_ :ok: 

- Utilisation d’images Docker versionnées (éviter latest)  
  Pour assurer une meilleure traçabilité, éviter les mises à jour imprévues et conserver un environnement stable.  
  _→ Risque #3, #17_ :ok: 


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

### _Réaction d'une attaque_

_Nous n'avons pas encore d'outils de surveillance en temps réel mais quand un incident intervient voici une marche a suivre :_ 
- _Analyse des logs systèmes et applicatifs,_
- _Identification du service affecté et de la cause probable (erreur logicielle, attaque, surcharge…)._

_Ensuite on notifie le problème aux administrateurs du site qui vont communiquer les problèmes aux personnes compétentes dans ce domaine._

_Voici une marche a suivre pour régler temporairement un problème :_

- _Arrêt temporaire du service affecté,_
- _Blocage réseau si attaque (via UFW ou filtrage DNS),_
- _Activation d’une configuration de secours si nécessaire._

_Si le problème est trop important les VPS sont remis à zéro et doivent être reconfigurés._

- _Si un script à été écrit le setup initiale du vps sera très court et dans le cas contraire il faut compter 30 minutes par vps._
- _Puis il faut cloner le repo et démarrer les dockers._
 

--------
Groupe  L1-10 Lamand Gaylor, Gavage Arthur