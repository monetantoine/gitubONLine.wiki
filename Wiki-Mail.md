##Mises-en pratique :

- Notre non de domaine : wt10.ephec-ti.be
- Notre enregistrement mail sur le Dns : mail.wt10.ephec-ti.be
- Notre image de base : Ubuntu
- Notre container :

    * docker run -itd --name=Mail -p 25:25 -p 143:143 -p 465:465 -p 587:587 -p 993:993 -p 4190:4190 \
    * -v /home/github/Mail/Logs:/var/log \
    * -v /home/github/Mail/MySQL:/var/lib/mysql \
    * -v /home/github/Mail/Mail:/var/mail \
    * -v /home/github/Mail/MailServer:/etc/pki/tls/mailserver \
    * -v /home/github/Mail/postfix:/etc/postfix \
    * -v /home/github/Mail/www:/var/www \
    * -v /home/github/Mail/apache2:/etc/apache2 \
    * -v /home/github/Mail/ssl:/etc/ssl \
    * -v /home/github/Mail/dovecot:/etc/dovecot \
 * ubuntu:latest

##Installation des differents paquets :

###On commence par vérifier que tout est bien à jour :

    - apt-get update
    - apt-get upgrade

##Ensuite on installe le serveur web et le serveur mysql :

    - apt-get install apache2 php5 mysql-server

##Pour nous faciliter l’administration de base de données on va installer phpmyadmin : 
    - apt-get install phpmyadmin

##Et finalement l'installation de postfix, avec la couche mysql (les utilisateurs virtuels seront en base de données) et sasl2 pour l'authentification :

    - apt-get install postfix postfix-mysql libsasl2-modules sasl2-bin

##Tests 

    - Pour tester si la recherche de domaine fonctionne bien : (1 = oui)
          
           - postmap -q wt10.ephec-ti.be mysql:/etc/postfix/mysql-virtual-mailbox-domains.cf

    - Pour vérifier si la boite mail existe : (reponse 1 = oui)
     
           - postmap -q nour-eddine@wt10.ephec-ti.be mysql:/etc/postfix/mysql-virtual-mailbox-maps.cf

    - Pour vérifier si les abuses existent bien : inverse alias en réponse 

           - postmap -q abuse@wt10.ephec-ti.be mysql:/etc/postfix/mysql-virtual-alias-maps.cf

    - Pour vérifier si l’envois de mail marche 
        
##A.La commande d’envois 

    - echo "Test mail from postfix" | mail -s "Test Postfix" nour-eddine@wt10.ephec-ti.be

##B.Ou le récupérer 

    - vim /var/mail/root

##- Voir si notre enregistrement mail au niveau du Dns est bon :

    - http://mxtoolbox.com/SuperTool.aspx?action=smtp%3awt10.ephec-ti.be&run=toolpage


