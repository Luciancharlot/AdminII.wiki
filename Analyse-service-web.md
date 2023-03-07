# Analyse service web
responsable: Lucian Charlot 
## Besoins techniques 
* Site présentant les produits de l'entreprise : [www.woodytoys.be](http://www.woodytoys.be/)
* Site de vente réservé uniquement de vendeur à vendeur : b2b.woodytoys.be
* Un outil ERP Web uniquement accessible sur le réseau interne pour la gestion des clients, commandes, stocks et l'organisation de la production

Donc un logiciel permettant :

* de gérer plusieurs sites webs
* d'interagir avec des APIs
* d'interagir avec une base de données en PHP/MySQL

## Identification et comparaison des solutions possibles
### Descriptif des solutions possibles
* Apache : Le plus populaire, a été crée par la fondation Apache en 1995(1), il propose un serveur HTTP classique et est facile a prendre en main.
* NGINX : Le plus performant, écrit par Igor Sysoev en 2004(2) , il propose un serveur Web en plus d'un reverse proxy(3)
* IIS : Serveur Web proposé par Microsoft en 1995 sous Windows NT 3.51(4)
### Comparatif

Etant donné que Microsoft ISS n'est pas open source et n'est disponible que sous Windows, nous avons décider de faire un comparatif uniquement de Apache et NGINX, qui sont eux en open source et sont disponible sous Windows et UNIX.

<html>
<body>
<!--StartFragment-->

Solution | Configuration | Utilisation des ressources | Sécurité | Prix | Performance | Documentation
-- | -- | -- | -- | -- | -- | --
Apache | une syntaxe de configuration plus complexe et verbeuse, ce qui peut le rendre plus difficile à configurer et à maintenir | Apache peut consommer plus de ressources système, en particulier lorsqu'il gère un grand nombre de demandes simultanées | Robuste | Gratuit | Statique : Lent Dynamique : Rapide | Très complète avec plein d'exemples
NGINX | une syntaxe de configuration plus simple et plus rationalisée, ce qui le rend plus facile à configurer et à dépanner. | NGINX a une empreinte mémoire plus petite et peut gérer plus de connexions simultanées avec moins de ressources. | robuste, souvent préféré dans les environnements hautement sécurisés en raison de sa surface d'attaque plus petite et de sa configuration par défaut plus sécurisée | Gratuit | Léger et très rapide | Complète

<!--EndFragment-->
</body>
</html>

## sources
1. Wikipedia, APACHE HTTP Server, [En ligne], https://fr.wikipedia.org/wiki/Apache_HTTP_Server.
1. Wikipedia, NGINX, [En ligne], https://fr.wikipedia.org/wiki/NGINX.
1. Nginx , [En ligne], https://www.nginx.com/.
1. Wikipedia, Microsoft IIS, [En ligne], https://fr.wikipedia.org/wiki/Internet_Information_Services.
***
