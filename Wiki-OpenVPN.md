#Etape 1 Installer et configurer le serveur OpenVPN

##Il faut installer OpenVON et Easy-RSA :

    - apt-get install openvpn easy-rsa

L'exemple VPN fichier de configuration du serveur doit être extrait à / etc / openvpn afin que nous puissions l’intégrer dans notre configuration. 

##Cela peut être fait avec une seule commande:

    - gunzip -c /usr/share/doc/openvpn/examples/sample-config-files/server.conf.gz > /etc/openvpn/server.conf

###Une fois extrait, ouvert server.conf dans un éditeur de texte.
    - vim /etc/openvpn/server.conf

##Il y a plusieurs changements à faire dans ce fichier :

    * Diffie hellman parameters.
    * Generate your own with:
    * openssl dhparam -out dh1024.pem 1024
    * Substitute 2048 for 1024 if you are using
    * 2048 bit keys.
    * dh dh1024.pem

###Modifier dh1024.pem :

    - dh2048.pem

###Toujours dans server.conf décommentez :

    - push "redirect-passerelle def1 bypass-dhcp"
    - push "208.67.222.222 dhcp-option de DNS"
    - push "208.67.220.220 dhcp-option de DNS"
    - utilisateur nobody
    - groupe nogroup

##Activer le transfert de paquets lors de l’exécution en entrant la commande :

    - echo 1> / proc / sys / net / ipv4 / ip_forward

##Il faut que ca soit permanent donc :
    - vim /etc/sysctl.conf

###Décommentez : 

   - net.ipv4.ip_forward = 1

##Étape 2 - Création d'une autorité de certification et côté serveur Certificate & Key

###Copie des scripts de génération Easy-RSA :
    - cp -r / usr / share / easy-rsa / / etc / openvpn

##Créer le répertoire de stockage des clés :

    - mkdir / etc / openvpn / easy-rsa / keys

Easy-RSA a un fichier de variables que nous pouvons modifier pour créer des certificats exclusifs à notre personne, entreprise, ou quelque entité que nous choisissons. Cette information est copiée sur les certificats et les clés, et vous aidera à identifier les clés plus tard.

    - vim / etc / openvpn / easy-rsa / vars

###Les variables ci - dessous marqué en rouge doivent être modifiés en fonction de vos préférences :

    - export KEY_COUNTRY = " US "
    - export KEY_PROVINCE = " TX "
    - export KEY_CITY = " Dallas "
    - export KEY_ORG = " My Name Company "
    - exportation KEY_EMAIL = " sammy@example.com "
    - exportation KEY_OU = " MYOrganizationalUnit "

Dans le même vars fichier, modifier également cette seule ligne ci - dessous. Pour plus de simplicité, nous allons utiliser le serveur comme nom de clé. Si vous souhaitez utiliser un nom différent, vous devrez également mettre à jour les fichiers de configuration OpenVPN qui font référence server.key et server.crt .

    - export key_name = "server"

##Nous avons besoin de générer les paramètres Diffie-Hellman; cela peut prendre plusieurs minutes :

    - openssl dhparam -out /etc/openvpn/dh2048.pem 2048

##Maintenant, nous allons changer les répertoires de sorte que nous travaillons directement sur l'endroit où nous avons déménagé les scripts Easy-RSA à l'heure à l'étape 2.

     - cd / etc / openvpn / easy-rsa

##Initialisation de la PKI (Public Key Infrastructure). Faites attention à la point (.) Et de l' espace en face de 

    - ./vars commande. Cela signifie le répertoire de travail courant (source).
    - ./vars

La sortie de la commande ci - dessus est illustré ci - dessous. Depuis que nous avons pas généré de quoi que ce soit dans la clé encore répertoire, l'avertissement est rien à se préoccuper.
Maintenant, nous allons effacer le répertoire de travail de toutes les clés possibles anciens ou exemple pour faire place à nos nouvelles.

     - ./clean-all

Cette dernière commande construit l'autorité de certification (CA) en invoquant une commande OpenSSL interactive. La sortie vous invite à confirmer les variables de nom distinctif qui ont été entrés plus tôt dans la variable dossier de l'Easy-RSA (nom du pays, l'organisation, etc.).

   - ./build-ca

##Générer un certificat et une clé pour le serveur

Je travaille encore à partir de / etc / openvpn / easy-rsa , maintenant entrer la commande pour construire la clé du serveur. Lorsque vous voyez le serveur en rouge est l' exportation key_name variable que nous mettons dans Easy-RSA de vars déposer plus tôt dans l' étape 2.

    - ./build-key-server serveur

###Sortie similaire est généré comme lorsque nous avons couru ./build-ca , et vous pouvez appuyer à nouveau sur ENTER pour confirmer chaque ligne du nom distinctif. Cependant, cette fois , il y a deux invites supplémentaires:

S'il vous plaît entrer les attributs «extra» suivants
à envoyer avec votre demande de certificat
Un mot de passe de défi []:
Un nom de la société en option []:
Les deux doivent être laissées en blanc, donc appuyez simplement sur ENTER pour passer à travers chacun.
Deux requêtes supplémentaires à la fin exigent un (positif y ) Réponse:
Signer le certificat? [Y / n]
1 sur 1 demandes de certificats certifiés, commettre? [Y / n]

###La dernière invite ci-dessus doit compléter avec:
Écrivez base de données avec 1 nouvelles entrées
Base de données mise à jour
Déplacer les certificats et les clés du serveur
OpenVPN attend à CA, le certificat et la clé dans le serveur / etc / openvpn . Copions - les dans l'emplacement approprié.

    - cp /etc/openvpn/easy-rsa/keys/{server.crt,server.key,ca.crt} / etc / openvpn

Vous pouvez vérifier la copie a réussi avec:

   - ls / etc / openvpn

Vous devriez voir le certificat et les fichiers de clés pour le serveur.

À ce stade, le serveur OpenVPN est prêt à aller. Lancer et vérifier l'état :

    - Service start openvpn
    - Service status openvpn

Ca doit retourner 
VPN <server> is running

##Étape 3 - Générer des certificats et des clés pour les clients

##Comme nous l'avons fait avec la clé du serveur, maintenant , nous construisons un pour notre client1 exemple. Vous devez encore travailler sur / etc / openvpn / easy-rsa .

    - ./build-key client1

Le fichier de configuration exemple de client doit être copié dans le répertoire clé Easy-RSA aussi. Nous allons l' utiliser comme un modèle qui sera téléchargé sur les périphériques clients pour l' édition. Dans le processus de copie, nous changeons le nom du fichier d'exemple de client.conf à client.ovpn parce que la .ovpn extension de fichier est ce que les clients attendent à utiliser.

- cp /usr/share/doc/openvpn/examples/sample-config-files/client.conf /etc/openvpn/easy-rsa/keys/client.ovpn

Transfert de certificats et des clés à des périphériques clients

Rappelons des étapes ci - dessus que nous avons créé les certificats clients et des clés, et qu'ils sont stockés sur le serveur OpenVPN dans le openvpn / easy-rsa / etc / / touches répertoire.

Pour chaque client, nous devons transférer les fichiers certificat client, clés, et du modèle de profil dans un dossier sur notre ordinateur local ou un autre périphérique client.

Dans cet exemple, notre client1 dispositif nécessite son certificat et la clé, situé sur le serveur:

    - / etc / openvpn / easy-rsa / touches / client1 .crt
    - / etc / openvpn / easy-rsa / touches / client1 .key

Les ca.crt et client.ovpn fichiers sont les mêmes pour tous les clients. Télécharger ces deux fichiers ainsi; noter que le ca.crt fichier se trouve dans un répertoire différent de celui des autres.
    
    - /etc/openvpn/easy-rsa/keys/client.ovpn
    - /etc/openvpn/ca.crt

Alors que les applications exactes utilisées pour réaliser ce transfert dépendra de votre choix et le système d'exploitation de l'appareil, vous voulez que l'application à utiliser SFTP (SSH fichier de protocole de transfert) ou SCP (Secure Copy) sur le backend. Cela transporter les fichiers d'authentification VPN de votre client via une connexion cryptée.

Voici un exemple de commande SCP utilisant notre client1 exemple. Il place le fichier client1.key dans le 

Téléchargements répertoire sur l'ordinateur local.

    - scp root @ votre-server-ip : / etc / openvpn / easy-rsa / touches / client1 .key Téléchargements /

##Étape 4 - Création d'un profil OpenVPN Unified pour les périphériques clients

Dans ce tutoriel, nous allons nommer la connexion VPN de manière Digital Ocean DigitalOcean.ovpn sera le nom du fichier référencé à partir de ce point. Une fois nommé, il faut alors ouvrir DigitalOcean.ovpn dans un éditeur de texte; vous pouvez utiliser selon l' éditeur que vous préférez.
La première zone d'attention sera pour l'adresse IP de votre Droplet. Près de la partie supérieure du fichier, changer my-server-1 pour refléter IP de votre VPN.

    - The hostname/IP and port of the server.
    - You can have multiple remote entries
    - To load balance between the servers.
    - remote my-server-1 1194

Ensuite, trouver la zone indiquée ci - dessous et uncomment utilisateur nobody et le groupe nogroup , tout comme nous l' avons fait dans server.conf à l' étape 1. Note: Ceci ne concerne pas Windows de sorte que vous pouvez sauter. Il devrait ressembler à ceci lorsque vous avez terminé:

    - # Downgrade privileges after initialization (non-Windows only)
    - user nobody
    - group nogroup

La zone donnée ci - dessous a besoin des trois lignes indiquées à être commentés afin que nous puissions plutôt inclure le certificat et la clé directement dans le DigitalOcean.ovpn fichier. Il devrait ressembler à ceci lorsque vous avez terminé:

    - SSL / TLS parms.
    - . . .
    - ca ca.crt
    - cert client.crt
    - client.key tche #

Pour fusionner les fichiers individuels dans le seul profil unifié, le contenu de la ca.crt , client1 .crt, et CLIENT1 .key fichiers sont collés directement dans le .ovpn profil en utilisant une syntaxe XML comme base. Le XML à la fin du fichier doit prendre cette forme:

    - <ca>
    - (insert ca.crt ici)
    - </ Ca>
    - <Cert>
    - (insérer client1 .CRT ici)
    - </ Cert>
    - <Key>
    - (insérer client1 .KEY ici)
    - </ Key>
##Étape 5 - Installation du profil client

###Windows :

Télécharger OpenVPN

Après avoir installé OpenVPN, copier le unifiée DigitalOcean.ovpn profil:

    - C: \ Program Files \ OpenVPN \ config

Lorsque vous lancez OpenVPN, il verra automatiquement le profil et le rend disponible.
OpenVPN doit être exécuté en tant qu'administrateur à chaque fois qu'il est utilisé, même par des comptes administratifs. Pour ce faire , sans avoir à faire un clic droit et sélectionnez Exécuter en tant qu'administrateur à chaque fois que vous utilisez le VPN, vous pouvez présélectionner cela , mais cela doit être fait à partir d' un compte administratif. Cela signifie également que les utilisateurs standard devront entrer le mot de passe de l'administrateur pour utiliser OpenVPN. D'autre part, les utilisateurs standard ne peuvent pas se connecter correctement au serveur sauf si OpenVPN sur le client dispose de droits d' administrateur, de sorte que les privilèges élevés sont nécessaires.
Pour définir l'application OpenVPN toujours exécuter en tant qu'administrateur, cliquez-droit sur son icône de raccourci et aller à Propriétés . Au bas de la compatibilité onglet, cliquez sur le bouton pour modifier les paramètres pour tous les utilisateurs . Dans la nouvelle fenêtre, cochez la case Exécuter ce programme en tant qu'administrateur .

La liaison : 

Chaque fois que vous lancez l'interface graphique OpenVPN, Windows vous demandera si vous souhaitez autoriser le programme à apporter des modifications à votre ordinateur. Cliquez sur Oui . Lancement de l'application client OpenVPN ne met l'applet dans la barre d' état système de sorte que le VPN peut être connecté et déconnecté au besoin; il ne fait pas réellement la connexion VPN.
Une fois OpenVPN est lancé, initier une connexion en allant dans l'applet de plateau de système et un clic droit sur l'applet icône OpenVPN. Cela ouvre le menu contextuel. Sélectionnez Digital Ocean en haut du menu (qui est notre DigitalOcean.ovpn profil) et choisissez Connect .
Une fenêtre d'état s'ouvre montrant la sortie du journal tandis que la connexion est établie, et un message apparaîtra une fois que le client est connecté.
Se déconnecter du VPN de la même façon: Allez dans l'applet de barre d' état système, cliquez droit sur l'applet icône OpenVPN, sélectionnez le profil du client , puis cliquez sur Déconnecter .
