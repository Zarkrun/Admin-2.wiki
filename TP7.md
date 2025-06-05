# TP7 : Sécurisation du service mail

Noms des auteurs :  Arthur, Gaylor
Date de réalisation : 24-4-2025

# Introduction

# Environnement de travail et organisation

Documentez brièvement la répartition de vos services sur les différents VPS, et notamment le service mail.  
 
![schéma vps](https://github.com/user-attachments/assets/0531278a-83c5-4576-b43a-4e555e673030)


# 1.  Mise en place du service mail

- Documentez brièvement les étapes principales de la configuration, afin de pouvoir la reproduire en cas de problème.  

Le ``compose.yaml`` à été modifié pour ajouter le volume avec letsencrypt :

![image](https://github.com/user-attachments/assets/db77d3da-72c8-4807-a770-d7686d345a02)

Le fichier mailserver.env à été modifié pour ajouter letsencrypt : 

![image](https://github.com/user-attachments/assets/273591ac-d02f-41c8-b771-730665a15fbc)

La zone du DNS à été modifié 
### fichier de zone
```zone
$ORIGIN l1-10.ephec-ti.be.
$TTL 86400

@    IN    SOA   ns.l1-10.ephec-ti.be. admin.l1-10.ephec-ti.be. (
               2025041601 ; Serial
               14400      ; Refresh
               3600       ; Retry
               1209600    ; Expire
               86400 )    ; Minimum TTL

@         IN    NS    ns.l1-10.ephec-ti.be.
ns        IN    A     54.36.180.176
www       IN    CNAME ns.l1-10.ephec-ti.be.
blog      IN    CNAME ns.l1-10.ephec-ti.be.

mail      IN    A     54.36.180.176
@         IN    MX    10 mail.l1-10.ephec-ti.be.

_dmarc.l1-10.ephec-ti.be. IN TXT "v=DMARC1; p=none; rua=mailto:user1@l1-10.ephec-ti.be; ruf=mailto:user1@l1-10.ephec-ti.be; sp=none; ri=86400"

@	  IN 	TXT "v=spf1 mx ~all"

mail._domainkey IN      TXT     ( 
		"v=DKIM1; h=sha256; k=rsa; "
          	"p=MIIBIjANBgkqhkiG9w0BAQEFAAOCAQ8AMIIBCgKCAQEA7DiF5PteF9SXe31xCWshd4ycl8D9YJSwo7dcqwc3i0/MiSADaiFC1gpMJKvYup3WdDAqr"
		"oHSuNehvuVaIb99L8Vha1cU0hwB/OgY+H7EGWV3fY0CFszOP0ToTCaMxTzZgnyUvvh+OkTjtL5QoHhWIH478HD79rvBPKihiEpvKgzNRRp6JB/Zfirk"
		"yD/QGBvfWFm/ieOkc9QSPtG+8E1aL285FPVsLXW3DxNJ39QWI3qOpMt2btjPh7pRo2beyjOMAzU87oGbeINEYrppqDEn1sUOv7/44jNwmM5jGxPeO15"
		"texUYiHVT/1J91TNkWsHsGRTDMllkduD5xT56sIFDpwIDAQAB" 
	)

_acme-challenge.l1-10.ephec-ti.be. IN TXT "GMavpCuO6-l-vUxDEguoaLoPR_KdBNnFSuzryRvSP74"
```

et j'ai ouvert des ports dans le firewall

- Indiquez les tests effectués pour vérifier le bon fonctionnement du service mail, sous forme d'une procédure de validation. 

Après le setup de Thunderbird, on peut envoyé des emails entre les deux boites ayant le domaine ``l1-10.ephec-ti.be``

![image](https://github.com/user-attachments/assets/35937c2a-a94f-4b40-993b-f7704bf08a2c)
 
Ainsi que depuis une adresse externe

![image](https://github.com/user-attachments/assets/8943fa07-5b1d-493f-a8d4-44cd781b4956)

Mais vers une adresse externe il y a un problème car des sécurité ne sont pas encore mise en place

![image](https://github.com/user-attachments/assets/d60a7ebe-3e8d-4d27-bb27-1f3e66d9c04e)



1. Comment sont gérés les utilisateurs?  Via les utilisateurs Unix, un fichier, une DB? 

Les utilisateurs sont dans un fichier dans le docker
![image](https://github.com/user-attachments/assets/8c21585e-89f5-4bb1-a487-fff4457c5f58)

2. Quel est le format de mailbox utilisé?  

Le format maildir est celui utilisé par le docker mailserver

# 2. Sécurisation du service mail

## 2.1. Analyse du chiffrement TLS

### Réponses aux questions

- Indiquez et analyser les ports ouverts pour le chiffrement du mail

Les ports ouverts sont le 993 pour IMAP et le 465 pour SMTP

- Analysez votre capture WiresharkDémarrez une capture Wireshark sur votre poste client avant d'envoyer un message depuis un compte de votre domaine, puis de le recevoir.  
	- Pour l'envoi, quel est le numéro de port utilisé?  S'agit-il de TLS implicite ou explicite (voir STARTTLS) ?
	- Même question pour la réception.  
Les ports utilisés sont le 993 et 465 => c'est du TLS implicite  

![image](https://github.com/user-attachments/assets/d7ea9470-2f31-4814-8a0c-fd1a2be4f2c3)
![image](https://github.com/user-attachments/assets/b90e3a86-f188-4202-8d3d-217bd90951d2)


### Bonus

## 2.2.  Authentification du domaine 

### 2.2.1. L'alignement des records MX-PTR-A 

![image](https://github.com/user-attachments/assets/458a40ff-d76e-48d3-a603-82b01359259b)
![image](https://github.com/user-attachments/assets/57d16908-4961-473c-87ca-f5425a441bc6)

- Le MX du domaine dirige vers mail.l1-10.ephec-ti.be
- Le PTR de 54.36.180.176 dirige vers mail.l1-10.ephec-ti.be
- Le A de mail.l1-10.ephec-ti.be dirige vers 54.36.180.176

### 2.2.2. SPF

- Documentez et commentez le résultat MXToolbox de cette étape.

![image](https://github.com/user-attachments/assets/cfc4b7aa-6817-48e0-8753-c932a5c1de72)

- Indiquez les résultats de l'envoi d'un mail vers une adresse extérieure.  

Le mail est passé

![image](https://github.com/user-attachments/assets/83847573-8aa8-4ff3-9183-d65f5dc9d48a)
![image](https://github.com/user-attachments/assets/9bd9482a-12e3-4166-a2f2-1fc8b27e6e2a)

### 2.2.3. DKIM

- Documentez brièvement les étapes de mise en place du DKIM. 

Les clés on été générés via la commande ``docker exec -it mailserver setup config dkim`` ensuite le RR a été ajouté à la config du [DNS](###fichier_de_zone) et le docker a été redémarré.

- Validez cette configuration en montrant un en-tête de mail

![image](https://github.com/user-attachments/assets/47014c0f-721e-44ff-ab58-c7f130a87fe0)

- Montrez et commentez le résultat de l'analyse DKIM Validator. 

![image](https://github.com/user-attachments/assets/0bca1dc3-f757-4be0-a800-6f1e94bdee49)
![image](https://github.com/user-attachments/assets/86091c07-26d2-4d3a-b464-ff92cc0c4eb3)

### 2.2.4. DMARC

- Documentez brièvement la mise en place du DMARC et commentez le résultat MXToolbox obtenu. 
 
Le record DMARC a été ajouté dans le fichier de zone 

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

mail      IN    A     54.36.180.176
@         IN    MX    10 mail.l1-10.ephec-ti.be.

web.l1-10.ephec-ti.be.        150     IN      A       54.36.183.127
web.l1-10.ephec-ti.be.        150     IN      A       54.36.180.176
web.l1-10.ephec-ti.be.        150     IN      A       54.36.183.64

_dmarc.l1-10.ephec-ti.be. IN TXT "v=DMARC1; p=none; rua=mailto:user1@l1-10.ephec-ti.be; ruf=mailto:user1@l1-10.ephec-ti.be; sp=none; ri=86400"

@	  IN 	TXT "v=spf1 mx ~all"

mail._domainkey IN      TXT     ( 
		"v=DKIM1; h=sha256; k=rsa; "
          	"p=MIIBIjANBgkqhkiG9w0BAQEFAAOCAQ8AMIIBCgKCAQEA7DiF5PteF9SXe31xCWshd4ycl8D9YJSwo7dcqwc3i0/MiSADaiFC1gpMJKvYup3WdDAqr"
		"oHSuNehvuVaIb99L8Vha1cU0hwB/OgY+H7EGWV3fY0CFszOP0ToTCaMxTzZgnyUvvh+OkTjtL5QoHhWIH478HD79rvBPKihiEpvKgzNRRp6JB/Zfirk"
		"yD/QGBvfWFm/ieOkc9QSPtG+8E1aL285FPVsLXW3DxNJ39QWI3qOpMt2btjPh7pRo2beyjOMAzU87oGbeINEYrppqDEn1sUOv7/44jNwmM5jGxPeO15"
		"texUYiHVT/1J91TNkWsHsGRTDMllkduD5xT56sIFDpwIDAQAB" 
	)

_acme-challenge.l1-10.ephec-ti.be. IN TXT "GMavpCuO6-l-vUxDEguoaLoPR_KdBNnFSuzryRvSP74"
```

Voici le résulat sur MXToolBox.

![image](https://github.com/user-attachments/assets/55323d16-f939-40b5-a216-03427faec61d)



![image](https://github.com/user-attachments/assets/131a324f-3363-442a-93cf-7159cd6a697b)

- Montrez le score SpamAssassin et commentez-le.  Comment l'optimiser?  

Le score de SpamAssassin est de 0.208 ce qui est bas

Niveaux de marquage :

- `SA_TAG 2.0` Ajoute en-têtes X-Spam-* dès ce score
- `SA_TAG2 6.31` Marque comme spam avec en-tête X-Spam-Flag: YES
- `SA_KILL 10.0` Détruit / rejette / supprime (selon config)

Le mail n'est pas tagué en tant que spam, le test remarque que le mail est signé avec DKIM mais que la signature n'est pas complètement valide
```text
SpamAssassin Score: 0.208
Message is NOT marked as spam
Points breakdown: 
 0.0 URIBL_DBL_BLOCKED_OPENDNS ADMINISTRATOR NOTICE: The query to
                            dbl.spamhaus.org was blocked due to usage
                            of an open resolver. See
                            https://www.spamhaus.org/returnc/pub/
                            [URIs: ephec-ti.be]
 0.0 RCVD_IN_VALIDITY_CERTIFIED_BLOCKED RBL: ADMINISTRATOR NOTICE:
                            The query to Validity was blocked.  See
                            https://knowledge.validity.com/hc/en-us/articles/20961730681243
                             for more information.
                         [54.36.180.176 listed in sa-trusted.bondedsender.org]
 0.0 RCVD_IN_ZEN_BLOCKED_OPENDNS RBL: ADMINISTRATOR NOTICE: The query
                             to zen.spamhaus.org was blocked due to
                            usage of an open resolver. See
                            https://www.spamhaus.org/returnc/pub/
                            [54.36.180.176 listed in zen.spamhaus.org]
 0.0 RCVD_IN_VALIDITY_RPBL_BLOCKED RBL: ADMINISTRATOR NOTICE: The
                            query to Validity was blocked.  See
                            https://knowledge.validity.com/hc/en-us/articles/20961730681243
                             for more information.
                            [54.36.180.176 listed in bl.score.senderscore.com]
 0.0 RCVD_IN_DNSWL_BLOCKED  RBL: ADMINISTRATOR NOTICE: The query to
                            DNSWL was blocked.  See
                            http://wiki.apache.org/spamassassin/DnsBlocklists#DnsBlocklists-dnsbl-block
                             for more information.
                            [54.36.180.176 listed in list.dnswl.org]
 0.0 URIBL_ZEN_BLOCKED_OPENDNS ADMINISTRATOR NOTICE: The query to
                            zen.spamhaus.org was blocked due to usage
                            of an open resolver. See
                            https://www.spamhaus.org/returnc/pub/
                            [URIs: ephec-ti.be]
 0.0 SPF_HELO_NONE          SPF: HELO does not publish an SPF Record
 0.1 DKIM_SIGNED            Message has a DKIM or DK signature, not necessarily
                            valid
 0.0 TVD_SPACE_RATIO        No description available.
 0.1 DKIM_INVALID           DKIM or DK signature exists, but is not valid
```

## 2.3. Filtrage du spam

- Documentez brièvement l'activation et la configuration de SpamAssassin.  
La variable d'environnement dans  ``mailserver.env`` a été modifié puis le docker à été relancé

![image](https://github.com/user-attachments/assets/5aa7133c-0d81-43f6-99f0-50093e9ac45b)

- Validez son fonctionnement via la réception d'un email valide

![image](https://github.com/user-attachments/assets/09186a5a-dab7-41e4-a9f0-f1da036a1401)

- Validez son fonctionnement via la réception d'un email suspect

![image](https://github.com/user-attachments/assets/474b1836-af4e-47f9-959c-4c022e14303b)

# 3. Serveur mail secondaire (bonus)
Si vous avez mis en place un serveur mail secondaire, documentez la configuration choisie.  