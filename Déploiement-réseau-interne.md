# Organisation actuelle du réseau  
Actuellement, notre réseau n'étant pas encore déployé sur Azure, l'ensemble de ses serveurs et utilisateurs sont configurés dans le réseau 192.168.100.0/24. Un fichier YML "docker-compose" s'occupe d'attribuer les IPs à chacun et de démarrer l'ensemble des serveurs et services. L'ensemble du réseau est fonctionnel et réponds au différents "Digs", "Pings", "links", ou encore envoi / réception d'Emails.
# Détails de l'infrastructure
![image](https://user-images.githubusercontent.com/120590260/226596850-ad9f0c45-4736-4b56-bf03-4682b53361c4.png)
## Database
![image](https://user-images.githubusercontent.com/120590260/226596917-ba961fa0-667b-47c5-9721-176e7a1d2a80.png)
![image](https://user-images.githubusercontent.com/120590260/226599729-9d29cc11-52dc-43f9-b64a-e0c9bc4f0926.png)

La base de donnée est une DB MySql, ayant l'adresse 192.168.100.2 et comportant un tableau avec 3 utilisateurs, affichable via une requête http.
## Mail
![image](https://user-images.githubusercontent.com/120590260/226597809-58339e4a-9a93-4b8a-af26-f9847c7406f6.png)  
Le serveur Mail est un serveur fonctionnant avec Dovecot et Postfix. Son adresse est 192.168.100.3. L'utilisation via Mutt n'a pas encore été configurée mais le serveur est fonctionnel via connexion Telnet.
## Web
![image](https://user-images.githubusercontent.com/120590260/226598599-e265c394-5a3e-4267-ae8d-93448978880b.png)  
Le serveur Web est configuré avec l'adresse 192.168.100.4. Il est également indiqué comme "dépendant" de la DB, et ses ports d'écoute sont 8080:80.
## Soa
![image](https://user-images.githubusercontent.com/120590260/226599557-00f80966-e220-495c-bf86-f41bb3eeaaa9.png)  
Le Soa quant à lui est atteignable à l'adresse 192.168.100.5. 
## Résolveur
![image](https://user-images.githubusercontent.com/120590260/226600914-5cd0a6fe-152d-441b-9c9c-9e57ac8d7513.png)  




