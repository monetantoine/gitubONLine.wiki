##Fichier de config :
 
    - /etc/samba/smb.conf

##Fichier d partage : 

    - /home/PartageDeFichier

##Un reseau sur notre vps :

   - Docker network create –subnet=10.0.0.0/16 Coucou 

##Pour rentrer dans le réseau :

###Container :

               * Docker run     –itd \
               * –name=Samba \
               * --net Coucou \
	       * -v /home/github/Partage/smb:/etc/samba \
	       * -v /home/github/Partage/PartageDeFichier:/home/PartageDeFichier
               * -v/home/github/Partage/RepertoirePersonnelNoureddine:/home/Noureddine \
              * ubuntu:latest

Le –net va nous permettre de mettre le container dans le réseau que nous avons créée ainsi ce sera le seul container dans ce réseau ayant toujours la même adresse ip (10.0.0.1). Ce qui nous évitera de devoir faire attention à l’ordre nous démarrerons nos serveurs en tant normale (les ips sont attribuées en fonction de l’ordre dans lequel ils sont démaré).

##Creation des utilisateurs unix : 
                           
                             - adduser comptable 
                             - psw *****
                             
A refaire autant de fois que vous avez d’utilisateurs. 

##Fichier de configuratin de Samba : 

    - Fichier de config /etc/samba/smb.conf

###[global]

workgroup = WORKGROUP
; Nom du groupe de travail
 
netbios name = windowspc
; Le paramètre netbios name permet de spécifier le nom netbios de la machine.

server string = %h server (Samba, Ubuntu)
; type de serveur et sous qu’elle image 

###Ceci va permettre de mettre un imprimante dans le réseau(voir en plus configuration de cups et à placer dans l fichier smb.conf) : 

 * Load printers = yes
 * Printing = cups
 * Printing name = cups
 * Write list = Nour-Eddine


##Création d’une section spécifique autorisant le partage Windows :

    * [public] path=/etc/samba/Nour-Eddine #chemin du repertoire 
    * comment= C'est le dossier de travail de Nour-Eddine //description de partage 
    * read only = yes //droit de lecture a tous 
    * write only = Nour-Eddine, Antoine, Dimitri //Mais ceux la peuvent ecrire 
    * security= share //securité sur le dossier car pas acces a tout le monde 
    * valid users = Nour-Eddine, Antoine, Dimitri, VVandens, groupCompta //ceux qui ont acces a ce fichier 
