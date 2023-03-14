# Réseau (v2)
![image](https://user-images.githubusercontent.com/120590260/225023981-dc97ca50-8fae-4898-8062-d806a4bb74fc.png)
## Texte explicatif
Dans ce schéma réseau de l'entreprise Woodytoys, nous avons premièrement 2 pares-feux, un s'occupant du trafic entrant venant d'internet et l'autre s'occupant de la partie locale de l'entreprise. Ensuite, nous avons une première **zone DMZ** regroupant le serveur MAIL, WEB et le DNS externe, cette zone intermédiaire ayant pour but de sécuriser le réseau interne de Woodytoys tout en étant exposé à internet. Par après nous pouvons observer une **Trusted zone**, servant à réunir les serveurs et applications critiques de l'entreprise, réunissant ici le serveur intranet, le Soa interne et son résolveur.
De l'autre côté du second pare-feu, nous retrouvons le réseau d'entreprise divisé en sous réseaux. Il est composé du réseau de **Direction**, celui d'**Administration**, et celui d'**Entrepôt** (réunissant l'atelier et le hangar). En parallèle, une seconde **zone DMZ interne** abrite la base de donnée de l'entreprise, cette ressource nécessitant de la sécurité supplémentaire.
***
# Conteneurisation (v2)
![image](https://user-images.githubusercontent.com/120590260/225023935-adac9879-4281-4f53-afcd-a15258242804.png)
## Texte explicatif
