# Analyse
Réalisée par Louis Delaunois
## 1.Identification des fonctionnalités depuis le CdC.  
* Accès à une adresse mail pour tous les employés, non dépendantes d'un fournisseur, format « nom.prenom@woodytoys.be ».
* Adresses mail publiques :
    * « contact@woodytoys.be » pour la secrétaire.
    * « b2b@woodytoys.be » pour les commerciaux.
* Les employés doivent êtres en mesure de consulter leurs mails à leurs postes, en déplacement ou à domicile.
## 2.Identification des besoins techniques.
Sur base du cahier des charges, le client semble avoir besoin d’une infrastructure mail complète et fiable. 
Elle doit comporter : 
 * Un serveur d’envoi d’Emails, utilisant SMTP.
 * Un serveur de réception et de consultation des Emails, utilisant IMAP ou POP.

Le nom de domaine global serait @woodytoys.be.

Le serveur mail devra impérativement se trouver en DMZ.
## 3.Identification des choix architecturaux.
* Les alternatives possibles pour l’envoi d’Emails (SMTP) sont : 
    1. Postfix : Le MTA Postfix est une alternative à Sendmail. Bien qu'il puisse sembler similaire à Sendmail, il est en réalité plus rapide, plus convivial et plus sécurisé. De nombreux systèmes Unix l'utilisent par défaut. Postfix convient parfaitement aux cas d'utilisation professionnelle courants et offre des fonctionnalités pour lutter contre les spams.
    2. Sendmail : Il s'agit d'un service de MTA open source traditionnel capable de gérer différents types de transfert de courriers électroniques. Bien qu'il soit flexible et facile à configurer, ce service est de plus en plus rare et souffre de problèmes de lenteur et de maintenance complexe.
    3. Exim : Ce MTA offre une grande flexibilité de configuration et dispose de fonctionnalités uniques qui ne sont pas présentes sur d'autres MTA. Cependant, son modèle de fonctionnement implique qu'un seul programme gère toutes les fonctionnalités, ce qui peut être considéré comme peu sécurisé en raison du manque de séparation, mais cela permet une configuration flexible.
* Les alternatives possibles pour la réception d'Emails sont : 
    1. Dovecot avec POP : télécharge les Emails en local.
    2. Dovecot avec IMAP : stocke les Emails après ouverture et synchronise en permanence.
## 4.Choix des solutions.
### POSTFIX
Le choix de Postfix s'impose comme une évidence, au vu de sa grande compatibilité avec les différents Os et de son nombre d'adds-on pouvant se révéler utiles par la suite. Il est aussi intéressant de souligner que c'est le seul MTA avec lequel nous avons déjà été familiarisé.
### DOVECOT avec IMAP
Suivant le même raisonnement que pour le MTA, nous avons choisi Dovecot pour la réception et le stockage des Emails. Premièrement, car il est fait pour fonctionner avec Postfix. Ensuite, car c'est le serveur IMAP/POP3 avec lequel nous avons été familiarisé par le passé. Avec le protocole IMAP, ce choix promet fiabilité, sécurité, et également un système d'auto-troubleshooting.
## 5.Sources.
* WIKIPEDIA,Dovecot,https://fr.wikipedia.org/w/index.php?title=Dovecot&oldid=179241892, (consulté le 07/03/23)
* WIKIPEDIA,Postfix,https://fr.wikipedia.org/w/index.php?title=Postfix&oldid=193067295, (consulté le 07/03/23)
* MAILTRAP,sendmail postfix exim,https://mailtrap.io/blog/postfix-sendmail-exim/#:~:text=Sendmail%20is%20a%20poor%20competitor,handles%20queuing%20better%20and%20faster, (consulté le 07/03/23)
* ChatGPT, (consulté le 07/03/23), consulté pour approfondir les informations relatives aux différents protocoles et leurs fonctionnement. Question type : "Quels sont les avantages de ###", "Quelles sont les alternatives à ###". Réponses suffisantes mais pas assez argumentées, nécessité donc de se tourner vers les autres forums/sites.


