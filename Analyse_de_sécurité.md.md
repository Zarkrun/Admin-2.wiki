Voici un schéma de notre configuration actuelle : 

"image"

On peut y voire plusieurs biens a protéger : 
- Le VPS
- Le serveur web
- Le serveur mail
- La DB
- Le DNS 


Analyse de sécurité : 
| #  | Menace                                       | Probabilité | Impact                                                   | Estimation du risque | Contre-mesure                                                  |
|----|----------------------------------------------|-------------|-----------------------------------------------------------|----------------------|----------------------------------------------------------------|
| 1  | Crash d'un conteneur    | faible | Fort                                                      | Élevé                | Rajout de "restart: unless_stopped" dans le compose up                                              |
| 2  | Perte de donnée du VPS                            | faible | fort |  Critique              | Backup régulière dans notre github                          |
| 3  | Accès non autorisé depuis le réseau          | Moyenne     | Fort                                                      | Élevé                | Sécurisation des accès administrateur et ségrégation en VLANs |
| 4  | Intrusion physique dans le local serveur     | Moyenne     | Fort                                                      | Élevé                | Accès protégé au local                                         |
| 5  | Déni de service (ne peut provenir que du réseau interne) | Faible      | Faible (service non essentiel au fonctionnement de l’entreprise) | Faible               | Système de détection de DoS                                    |


Utilisation de l'ia : Je lui est demandé comment avoir avoir la mise en forme juste au dessus