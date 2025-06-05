# TP3 : Sécurisation des VPS

Noms des auteurs :  Gaylor
Date de réalisation : 24/02/2025
## 
## 1. Mise en oeuvre de la procédure de sécurisation proposée par OVH

Dans la TODO list ci-dessous, merci d'indiquer ce qui est réalisé et de documenter les commandes que vous avez utilisées (NOTE : Attention à ne pas mettre d'informations sensibles tel que des mots de passe si votre Wiki est accessible publiquement!.  

Indiquez également soigneusement, pour chaque point, comment vous avez **validé** son implémentation. 

- [ ] Mettre à jour le système d'exploitation

J'ai utilisé la commande ```sudo apt update``` suivi de ```sudo apt upgrade```.
- [ ] Modifier le port d'écoute SSH par défaut.  

Je suis aller dans le fichier de config ssh ```sudo nano /etc/ssh/sshd_config```, j'ai changé le commentaire " #Port 22 " par " Port [chiffre entre 49152 et 65535] " pour sauvegarder mon changement sudo systemctl ```restart sshd```
- [ ] Créer un utilisateur avec des droits restreints.

Je crée un utilisateur ```sudo adduser username```, je lui donne un mot de passe après je le met dans le groupe docker ```usermod -aG docker username```

- [ ] Désactiver l'accès SSH de l'utilisateur ```root```

J'édite mon fichier de config ```sudo nano /etc/ssh/sshd_config```, je change la ligne ```PermitRootLogin yes``` par ```PermitRootLogin no``` et pour enregistrer les changements ```sudo systemctl restart sshd```
- [ ] Configurer le pare-feu : Indiquez les règles choisies (et mettez les à jour au fur et à mesure du semestre)


- [ ] Installer Fail2ban et le configurer pour éviter les attaques brute-force sur SSH.  Indiquez les règles choisies (et mettez les à jour au fur et à mesure du semestre)

J'installe Fail2ban ```sudo apt install fail2ban```, je copie la configuration ```sudo cp /etc/fail2ban/jail.conf /etc/fail2ban/jail.local```, je l'édite ```sudo nano /etc/fail2ban/jail.local``` pour remplacer le port ssh par mon port que j'avais défini et pour finir je restart mon service ```sudo systemctl restart fail2ban``` 
## 2. Mise en place de l'authentification SSH par clé

Indiquez si cette étape est mise en place, et documentez vos commandes.  
## 3.  Prise en main du VPS

J'ai crée une image puis j'ai lancé un container depuis celle-ci sur le port 80 en le nommant mon-site ```docker run -d -p 80:80 --name mon-site nginx-custom```, j'ai pu avoir l'adresse de mon VPS grâce a ```ipaddr``` et je vois bien ma page sur un navigateur
