# Analyse service web
responsable: Lucian Charlot 
# Besoins techniques 
* Site présentant les produits de l'entreprise : [www.woodytoys.be](http://www.woodytoys.be/)
* Site de vente réservé uniquement de vendeur à vendeur : b2b.woodytoys.be
* Un outil ERP Web uniquement accessible sur le réseau interne pour la gestion des clients, commandes, stocks et l'organisation de la production

Donc un server web permettant :

* de gérer plusieurs sites webs
* d'interagir avec une base de données en PHP/MySQL

# Identification et comparaison des solutions possibles
## Descriptif des solutions possibles
* Apache : Le plus populaire, a été crée par la fondation Apache en 1995(1), il propose un serveur HTTP classique et est facile a prendre en main.
* NGINX : Le plus performant, écrit par Igor Sysoev en 2004(2) , il propose un serveur Web en plus d'un reverse proxy(3)
* IIS : Serveur Web proposé par Microsoft en 1995 sous Windows NT 3.51(4)
## Comparatif

Etant donné que Microsoft ISS n'est pas open source et n'est disponible que sous Windows, nous avons décider de faire un comparatif uniquement de Apache et NGINX, qui sont eux en open source, sont disponible sous Windows et prennent en charge une grande variété de langages de programmation tels que UNIX et PHP, Python, Ruby, Perl, etc..

<html>
<body>
<!--StartFragment-->

Solution | Configuration | Utilisation des ressources | Sécurité | Virtual Hosting | Prix | Performance | Documentation
-- | -- | -- | -- | -- | -- | -- | --
Apache | une syntaxe de configuration plus complexe et verbeuse, ce qui peut le rendre plus difficile à configurer et à maintenir | Apache peut consommer plus de ressources système, en particulier lorsqu'il gère un grand nombre de demandes simultanées | Robuste, mais est configuré pour être plus flexible et peut nécessiter une configuration supplémentaire pour renforcer la sécurité |  est souvent considéré comme plus convivial pour les débutants | Gratuit | *Statique : Lent *Dynamique : Rapide | Très complète avec plein d'exemples
NGINX | une syntaxe de configuration plus simple et plus rationalisée, ce qui le rend plus facile à configurer et à dépanner. | NGINX a une empreinte mémoire plus petite et peut gérer plus de connexions simultanées avec moins de ressources. | Robuste, souvent préféré dans les environnements hautement sécurisés en raison de sa surface d'attaque plus petite et de sa configuration par défaut plus sécurisée | considéré comme plus efficace et plus sécurisé pour le virtual hosting en raison de son architecture basée sur les événements et de sa configuration flexible | Gratuit | **Léger et très rapide | Complète

<!--EndFragment-->
*<a href="https://hackr.io/blog/nginx-vs-apache">Benchmark</a><br>
**<a href="https://www.rootusers.com/linux-web-server-performance-benchmark-2016-results/">Benchmark2</a>
</body>
</html>

# Choix et justification de la solution

## Serveur Apache HTTPS
Après analyse, nous avons choisi Apache car même si NGINX est plus puissant**, il est très simple d'implémenter les modules PHP nécessaires. Apache est également populaire en raison de sa facilité de configuration par rapport à NGINX. Il est beaucoup plus facile à installer et à configurer que ce dernier. D'autre part, NGINX propose un proxy inverse intégré (3), mais après discussion, il existe également une solution du côté d'Apache (5). 

# Elements de config 
Pour installer la solution, voici les étapes qu'il faudra suivre :

Vérifier la compatibilité du serveur avec les prérequis d'Apache
* Installer Apache sur la machine
* Configurer les différents fichiers responsable du bon fonctionnement du serveur Web
* Mettre en place HTTPS
* Déployer la configuration dans un container Docker sur la machine
* Configurer le backend en PHP pour la communication avec la DB

# sources
1. <a href="https://fr.wikipedia.org/wiki/Apache_HTTP_Server">Wikipedia, APACHE HTTP Server</a>, [En ligne], version du 9 février 2023.(consulté le 07/03/23)
1. <a href="https://fr.wikipedia.org/wiki/NGINX">Wikipedia, NGINX</a>, [En ligne], version du 30 juin 2021 .(consulté le 07/03/23)
1. <a href="https://www.nginx.com/">Nginx</a>,Nginx [En ligne].(consulté le 07/03/23)
1. <a href="https://fr.wikipedia.org/wiki/Internet_Information_Services">Wikipedia, Microsoft IIS</a>, [En ligne], version du 19 septembre 2022 .(consulté le 07/03/23)
1. <a href = "https://httpd.apache.org/docs/2.4/fr/misc/security_tips.html">Apache, Security Tips</a>, [En ligne]. (consulté le 14/03/23 ).
1. ChatGPT (consulté le 07/03/23)
***
