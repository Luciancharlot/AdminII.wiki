Analyse de Tom Heyerick ( groupe 7 ) 

# Fonctionnalités demandées :

* L’entreprise souhaite délocaliser ses services dans le clouds

* Elle souhaite aussi un accès sécurisé aux services clouds

# Besoins techniques :


Pour migrer les services de WoodyToys, il est nécessaire d'utiliser un des nombreux services Cloud qui ont chacun leurs avantages et inconvénients.

Pour assurer une connexion sécurisée aux services, il est important de les séparer dans des zones distinctes. La première zone, appelée DMZ, est la zone publique accessible aux clients et aux employés. Pour garantir la sécurité de la DMZ, un pare-feu sera installé et une adresse IP publique sera attribuée.

La deuxième zone est réservée aux employés et est appelée zone interne. Elle est accessible uniquement aux employés et pour leur permettre de se connecter au réseau interne comme s'ils étaient sur le même réseau, un réseau privé virtuel (VPN) sera mis en place. Ce VPN assurera une connexion sécurisée entre les différents réseaux et permettra aux employés d'accéder aux services de manière sécurisée.

L'entreprise souhaite avoir 3 sites, le premier est un site vitrine pour l'entreprise, le second est un site de vente en ligne B2B, ils seront tout les 2 déployer sur le web afin que n'importe quel client puisse y accéder de n'importe où. Le dernier est un site de gestion interne (ERP) qui sera accesible uniquement pour les employés présents dans le réseau de l'entreprise. Le B2B et l'ERP seront tout 2 lié à une même DB, le client ne demande qu'un POOC afin de prouver le bon fonctionnement des liaisons WEB <==> DB. 


# Type d’architecture : 
 
-	PaaS : 

(Plateform-as-a-Service) est un modèle de déploiement de cloud computing qui permet aux développeurs de créer, déployer et gérer des applications sur une plateforme cloud fournie par un tiers. Les fournisseurs prennent en charge les serveurs et le stockage, les systèmes d'exploitation, les outils de développement permettant ainsi aux développeurs de se concentrer sur la création de leurs programmes/applications sans se soucier de la gestion de l'infrastructure. Ce qui dans notre cas permettrais de simplement « uploader » nos docker. 


-	IaaS : 

(Infrastructure-as-a-Service) est un modèle de déploiement de cloud computing qui permet aux utilisateurs d'accéder à distance à une infrastructure virtuelle. Elle permet aux utilisateurs de gérer et surveiller leurs applications et leurs données sans avoir à acheter ni à gérer physiquement du matériel souvent couteux. 
		


# Choix de l'hébergeur :+1: 


L'hébergeur devra respecter certaines conditions: 
 
- Au vu des schémas docker préalablement réalisé par notre groupe nous constatons que nous allons devoir héberger une dizaine de container dans des réseaux différents.  

- Le client souhaites mettre à jour son infra, il nous faut donc un hébérgeur à la pointe de la technologie et qui le restera ( une grosse boite avec de gros moyen ).

- Comme tout client le prix est une préoccupation importante, il faut donc un choix qui propose des services de qualités à bas Prix. 

- L'entreprise met un accent sur le développement durable ==> il faut donc un hébergeur avec les même convictions 


Il existe de nombreux hébergeurs disponibles, j’en ai retenu certains : 

 - AWS 
 - OvhCloud
 - Hostinger
 - Azure 
 - Firebase  

Mon choix se pose sur Azure car son offre avec GitHub Student est vraiment intéressante mais surtout pour son immense communauté et documentation qui à mon avis nous sera de grande utilité.
De plus Azure se lance dans des démarches de réduction d’émissions Carbon et assure fonctionner d’ici 2025 avec 100% d’énergie renouvelables. 

# Source : 

- https://www.ovhcloud.com/fr/public-cloud/cloud-computing/iaas-paas-saas/#:~:text=Il%20facilite%20l'utilisation%20de,(Software%20as%20a%20Service).
- https://azure.microsoft.com/fr-fr/pricing/purchase-options/pay-as-you-go/
- https://www.logiciels.pro/logiciel-saas/microsoft-azure/#:~:text=Microsoft%20Azure%20est%20en%20moyenne,sont%20donc%20globalement%20tr%C3%A8s%20satisfaits.

