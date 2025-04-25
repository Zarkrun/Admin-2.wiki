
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


Le docker mail ne trouve pas les certificat cerbot.
Les mails ne sont pas envoyé.
![image](https://github.com/user-attachments/assets/464f8053-8cd2-47dd-bf72-b414739c5bae)

Il y a sans doute un problème avec les certificat certbot

## Exemple de premier symptôme

Le mail ne veut pas partir quand on souhaite en envoyé un

Conclusion : le service mail ne fonctionne pas.

# 3. Explication du problème 

Le fichier de config ``compose.yaml`` n'avait pas de volume pour donner l'accès au certificat certbot généré au TP6.

![image](https://github.com/user-attachments/assets/ae068aa8-2a53-4dcc-a280-5c7a86661519)

Explication : Le mail ne peut pas partir car le serveur ne parvient pas à négocier une connexion TLS chiffré. 

# 4. Correction du bug


# 5. Validation

## Procédure

1. Corriger le fichier ``compose.yaml`` avec la ligne ``- ../certificate/letsencrypt/letsencrypt/:/etc/letsencrypt/``.
![image](https://github.com/user-attachments/assets/9c43677a-5110-4d0e-a691-9fae9028de9b)

2. Redémarrer le Docker ``mailserver``.

## Vérification

Le mail est passé.

![image](https://github.com/user-attachments/assets/7cee86f7-ae95-46d7-b7a9-13119604ff2a)
