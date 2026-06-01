# TP16
# Lab 16 – Interception du trafic HTTPS sur Android avec Burp Suite et Objection

## Présentation

L'objectif de ce laboratoire est d'apprendre à intercepter et analyser les communications HTTPS d'une application Android. Dans un environnement réel, de nombreuses applications mettent en œuvre un mécanisme de sécurité appelé **SSL Pinning**, qui empêche l'interception du trafic par des outils intermédiaires tels que Burp Suite.

Dans ce lab, nous utiliserons **Objection** et **Frida** afin de contourner cette protection et observer les échanges réseau de l'application directement depuis Burp Suite.

À la fin de ce laboratoire, les requêtes émises par l'application devraient être visibles dans l'historique HTTP de Burp Suite, permettant ainsi leur analyse détaillée.

> **Remarque :** Toutes les manipulations présentées ont été réalisées dans un environnement de test contrôlé à des fins pédagogiques.

---

## Environnement de travail

| Élément           | Détail                                          |
| ----------------- | ----------------------------------------------- |
| Système hôte      | Windows                                         |
| Émulateur Android | Android 11                                      |
| Application cible | InsecureBankv2                                  |
| Package Android   | com.android.insecurebankv2                      |
| Proxy             | Burp Suite Community Edition                    |
| Port Proxy        | 8080                                            |
| Adresse IP hôte   | 192.168.11.130                                  |
| Outils utilisés   | ADB, Frida, frida-server, Objection, Burp Suite |

---

## Application cible

Pour ce laboratoire, nous utilisons **InsecureBankv2**, une application Android volontairement vulnérable conçue pour l'apprentissage de la sécurité mobile.

Cette application permet de reproduire des scénarios réalistes d'analyse réseau et de tests de sécurité sans risque pour des systèmes réels.

Informations de l'application :

```text
Nom : InsecureBankv2
Package : com.android.insecurebankv2
```

---

# Étape 1 – Configuration du proxy sur l'émulateur Android

La première étape consiste à configurer l'émulateur Android afin que l'ensemble de son trafic réseau transite par Burp Suite.

Dans les paramètres du réseau Wi-Fi Android :

```text
Proxy      : Manual
Hostname   : 192.168.11.130
Port       : 8080
IP Settings: DHCP
```

Grâce à cette configuration, toutes les requêtes émises par l'application seront redirigées vers le proxy avant d'être envoyées au serveur distant.

<img width="376" height="819" alt="Configuration proxy Android" src="https://github.com/user-attachments/assets/da62ee1c-fa9d-4c9d-ba18-47e0e065d220" />

---

# Étape 2 – Configuration du listener Burp Suite

Pour recevoir le trafic provenant de l'émulateur Android, Burp Suite doit écouter sur toutes les interfaces réseau.

Dans Burp Suite :

```text
Proxy
 └── Proxy Settings
      └── Proxy Listeners
```

Configuration :

```text
Bind to port    : 8080
Bind to address : All interfaces
```

L'option **All interfaces** est essentielle car elle autorise les connexions provenant d'autres machines ou émulateurs présents sur le réseau.

<img width="977" height="664" alt="Configuration Burp Suite listener" src="https://github.com/user-attachments/assets/f2ad3efb-863b-4fef-bf3b-2971013f40ec" />

---

# Étape 3 – Téléchargement du certificat CA de Burp Suite

Afin d'intercepter les communications HTTPS, Android doit faire confiance à l'autorité de certification utilisée par Burp Suite.

Depuis le navigateur de l'émulateur Android, accéder à l'adresse suivante :

```text
http://burp
```

Si la page d'accueil de Burp s'affiche correctement, cela confirme que l'émulateur communique avec le proxy.

Télécharger ensuite le certificat :

```text
CA Certificate
```

Le fichier **cacert.der** sera alors enregistré sur l'appareil.

<img width="395" height="822" alt="Téléchargement certificat CA Burp" src="https://github.com/user-attachments/assets/88325a5a-46f5-47e9-a806-a494f03a622b" />

---

# Étape 4 – Installation du certificat sur Android

Une fois le certificat téléchargé, il doit être installé afin qu'Android accepte les certificats générés par Burp Suite.

Chemin d'installation :

```text
Settings
 └── Security
      └── Encryption & Credentials
           └── Install a Certificate
                └── CA Certificate
```

Après validation, Android affiche le message :

```text
CA Certificate Installed
```

Cette étape permet au système d'accepter les certificats TLS présentés par Burp Suite lors de l'interception du trafic HTTPS.

<img width="393" height="810" alt="Installation certificat CA Android" src="https://github.com/user-attachments/assets/3b7de3c9-1f92-4615-8b66-99ca2b814e42" />

---

# Étape 5 – Attachement de l'application avec Objection

Une fois le proxy et le certificat configurés, nous pouvons lancer Objection afin de nous attacher dynamiquement à l'application.

Exécuter la commande suivante :

```bash
objection -g com.android.insecurebankv2 explore
```

Si l'opération réussit, le terminal affiche un message similaire :

```text
com.android.insecurebankv2 (run) on (Android: 11) [usb]
```

Cette confirmation indique qu'Objection est correctement attaché au processus de l'application.

---

# Étape 6 – Désactivation du SSL Pinning

Le SSL Pinning empêche l'application de faire confiance aux certificats générés par Burp Suite.

Pour contourner cette protection, saisir la commande suivante dans la console Objection :

```bash
android sslpinning disable
```

Objection injecte alors plusieurs hooks permettant de neutraliser les vérifications de certificats.

Exemple de sortie :

```text
(agent) Custom TrustManager ready, overriding SSLContext.init()

(agent) Found com.android.org.conscrypt.TrustManagerImpl,
overriding TrustManagerImpl.verifyChain()

(agent) Found com.android.org.conscrypt.TrustManagerImpl,
overriding TrustManagerImpl.checkTrustedRecursive()

(agent) Registering job ...
Name: android-sslpinning-disable
```

Ces messages confirment que les mécanismes de validation SSL ont été interceptés avec succès.

L'application acceptera désormais les certificats présentés par Burp Suite, ce qui permettra l'interception complète du trafic HTTPS.

<img width="1405" height="492" alt="Objection SSL Pinning disable" src="https://github.com/user-attachments/assets/d4aef933-a684-41bf-9c94-9574e311d2af" />

---

# Étape 7 – Vérification de l'interception dans Burp Suite

La dernière étape consiste à vérifier que le trafic réseau est correctement intercepté.

Utiliser normalement l'application :

* Connexion utilisateur ;
* Navigation dans les menus ;
* Consultation des fonctionnalités disponibles.

Dans Burp Suite :

```text
Proxy
 └── HTTP History
```

Les requêtes HTTP et HTTPS de l'application doivent apparaître progressivement.

Exemple de requête observée :

```text
http://192.168.11.130:8888/login
```

La présence de ces requêtes confirme que :

* Le proxy est correctement configuré ;
* Le certificat Burp est reconnu ;
* Le SSL Pinning a été contourné ;
* Burp Suite intercepte désormais le trafic de l'application.

<img width="1852" height="558" alt="Trafic intercepté dans Burp Suite" src="https://github.com/user-attachments/assets/ddc9353b-890e-4d6e-b9e7-a9fa2bdfcf36" />

---

# Conclusion

Ce laboratoire a permis de mettre en œuvre une procédure complète d'interception du trafic HTTPS d'une application Android.

Les principales étapes réalisées sont :

* Configuration du proxy Android ;
* Configuration de Burp Suite ;
* Installation du certificat CA ;
* Attachement dynamique de l'application avec Objection ;
* Désactivation du SSL Pinning ;
* Interception et analyse du trafic HTTPS.

Cette méthodologie est largement utilisée lors des audits de sécurité mobile afin d'étudier le comportement des applications Android, identifier d'éventuelles vulnérabilités et analyser les données échangées avec les serveurs distants.
