
# 1. Bug report

### Titre
Les certificats ne sont pas pris en compte

### Description du bug

Le docker mail ne trouve pas les certificat cerbot. (probable)
Les mails ne sont pas envoyé

### Système concerné

- Infrastructure : VPS Debian 12
- Environnement : Docker + mailserver
- Domaine concerné : l1-10.ephec-ti.be
- Thunderbird : sur ma machine personnelle
- Action : mail envoyé
- Fichier de configuration : compose.yaml et conteneur Docker mailserver.

### Étapes pour reproduire

Envoyé un mail.

### Début d’analyse

Le problème viens probablement d'une erreur dans le processus d'authentification.

Elle contiendra les éléments suivants : 

# 2. Analyse du problème


Le docker mail ne trouve pas les certificat certbot.
Les mails ne sont pas envoyé.
![image](https://github.com/user-attachments/assets/464f8053-8cd2-47dd-bf72-b414739c5bae)

Il y a sans doute un problème avec les certificats certbot

## Premier symptôme

Le mail ne veut pas partir quand on souhaite en envoyé un.

## Second symptôme

Log du docker mailserver :

![image](https://github.com/user-attachments/assets/a1962815-596f-460e-9669-a4a798b77e6b)

On peut voir on début une erreur `2025-05-18 18:46:40+00:00 ERROR start-mailserver.sh: Cannot find a valid DOMAIN for '/etc/letsencrypt/live/<DOMAIN>/', tried: '', 'mail.l1-10.ephec-ti.be', 'l1-10.ephec-ti.be'` qui indique une absence ou l'impossibilité d'accéder au dossier `letsencrypt`.

Il est aussi possible de voir que le serveur tente de chercher via d'autre domaine tel que `mail.l1-10.ephec-ti.be` et `l1-10.ephec-ti.be` mais sans succès. 

![image](https://github.com/user-attachments/assets/b0db4231-495f-4cf3-ae8d-b908762fd5f2)

Finalement on peut observé que le serveur considère le système `letsencrypt` mal configuré et s'arrête et redémarre.

![image](https://github.com/user-attachments/assets/2de7c56f-b506-40f7-812a-bbebb4c3d0ba)


Conclusion : le service mail ne fonctionne pas dût a une erreur lors de l'accès au dossier `letsencrypt` et cela a pour conséquence direct l'échec de l'établissement de la connexion TLS.

# 3. Explication du problème 

Le fichier de config ``compose.yaml`` n'avait pas de volume pour donner l'accès au certificat certbot généré au TP6.

![image](https://github.com/user-attachments/assets/ae068aa8-2a53-4dcc-a280-5c7a86661519)

Explication : Le mail ne peut pas partir car le serveur ne parvient pas à négocier une connexion TLS chiffré. 

# 4. Correction du bug

1. Corriger le fichier ``compose.yaml`` avec la ligne ``- ../certificate/letsencrypt/letsencrypt/:/etc/letsencrypt/``.
![image](https://github.com/user-attachments/assets/9c43677a-5110-4d0e-a691-9fae9028de9b)

2. Redémarrer le Docker ``mailserver``.

# 5. Validation

## Vérification

Le mail est passé.

![image](https://github.com/user-attachments/assets/7cee86f7-ae95-46d7-b7a9-13119604ff2a)

Aucune erreur trouvé dans les logs et le serveur démarre correctement.

![image](https://github.com/user-attachments/assets/d59f7aff-ddfb-401f-8878-b7d916063fad)

