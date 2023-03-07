# Analyse
## 1. Identification des fonctionnalités depuis le CdC.  
* Accès à une adresse mail pour tous les employés, non dépendantes d'un fournisseur, format « nom.prenom@woodytoys.be ».
* Adresses mail publiques :
    * « contact@woodytoys.be » pour la secrétaire.
    * « b2b@woodytoys.be » pour les commerciaux.
* Les employés doivent êtres en mesure de consulter leurs mails à leurs postes, en déplacement ou à domicile.
## 2. Identification des besoins techniques.
> Sur base du cahier des charges, le client semble avoir besoin d’une infrastructure mail complète et fiable. Elle doit comporter : 
    * Un serveur d’envoi d’Emails, utilisant SMTP.
    * Un serveur de réception et de consultation des Emails, utilisant IMAP ou POP.
> Le nom de domaine global serait @woodytoys.be.
Le serveur mail devra impérativement se trouver en DMZ.
## 3.identification des choix architecturaux.
* Les alternatives possibles pour l’envoi d’Emails (SMTP) sont : 
    1. Postfix : Le MTA (Mail Transfer Agent) Postfix est une alternative à Sendmail. Bien qu'il puisse sembler similaire à Sendmail, il est en réalité plus rapide, plus convivial et plus sécurisé. De nombreux systèmes Unix l'utilisent par défaut. Postfix convient parfaitement aux cas d'utilisation professionnelle courants et offre des fonctionnalités pour lutter contre les spams.
    2. 	
