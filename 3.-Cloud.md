# Analyse Cloud

Analyse de Tom Heyerick ( groupe 7 ) 

##  Fonctionnalités demandées :

* L’entreprise souhaite délocaliser ses services dans le clouds

* Elle souhaite aussi un accès sécurisé aux services clouds

## Besoins techniques :


Pour migrer les services de WoodyToys, il est nécessaire d'utiliser un des nombreux services Cloud qui ont chacun leurs avantages et inconvénients.

Pour assurer une connexion sécurisée aux services, il est important de les séparer dans des zones distinctes. La première zone, appelée DMZ, est la zone publique accessible aux clients et aux employés. Pour garantir la sécurité de la DMZ, un pare-feu sera installé et une adresse IP publique sera attribuée.

La deuxième zone est réservée aux employés et est appelée zone interne. Elle est accessible uniquement aux employés et pour leur permettre de se connecter au réseau interne comme s'ils étaient sur le même réseau, un réseau privé virtuel (VPN) sera mis en place. Ce VPN assurera une connexion sécurisée entre les différents réseaux et permettra aux employés d'accéder aux services de manière sécurisée.

_------ Le paragraphe suivant à été modifié suite aux remarques TLCA ==>_

L'entreprise souhaite avoir 3 sites, le premier est un site vitrine pour l'entreprise, le second est un site de vente en ligne B2B, ils seront tout les 2 déployer sur le web afin que n'importe quel client puisse y accéder de n'importe où. Le dernier est un site de gestion interne (ERP) qui sera accesible uniquement pour les employés présents dans le réseau de l'entreprise. Le B2B et l'ERP seront tout 2 lié à une même DB, le client ne demande qu'un POOC afin de prouver le bon fonctionnement des liaisons WEB <==> DB. 


##  Type d’architecture : 
 
-	PaaS : 

(Plateform-as-a-Service) est un modèle de déploiement de cloud computing qui permet aux développeurs de créer, déployer et gérer des applications sur une plateforme cloud fournie par un tiers. Les fournisseurs prennent en charge les serveurs et le stockage, les systèmes d'exploitation, les outils de développement permettant ainsi aux développeurs de se concentrer sur la création de leurs programmes/applications sans se soucier de la gestion de l'infrastructure. Ce qui dans notre cas permettrais de simplement « uploader » nos docker. 


-	IaaS : 

(Infrastructure-as-a-Service) est un modèle de déploiement de cloud computing qui permet aux utilisateurs d'accéder à distance à une infrastructure virtuelle. Elle permet aux utilisateurs de gérer et surveiller leurs applications et leurs données sans avoir à acheter ni à gérer physiquement du matériel souvent couteux. 
		
_----La suite du document à été modifié suite aux remarques TLCA ==>_

##  Choix de l'hébergeur :

Grace à notre schéma de conteurisation nous pouvons constater que nous allons avoir besoin de plusieurs réseaux ( DMZ, DMZ Interne, Trusted Zone, LAN) ainsi qu'une accès vers le web relié à un Firewall. Une Db doit être aussi impléménté, afin que les données soient persistantes l'idéal serait d'utiliser une service cloud de stockage des données. 

En plus de cela l'hébergeur devra respecter d'autres conditions conditions: 
 
- Au vu des schémas docker préalablement réalisé par notre groupe nous constatons que nous allons devoir héberger une dizaine de container dans des réseaux différents.  

- Le client souhaites mettre à jour son infra, il nous faut donc un hébérgeur à la pointe de la technologie et qui le restera

- Comme tout client le prix est une préoccupation importante, il faut donc un choix qui propose des services de qualités à bas Prix. 

- L'entreprise met un accent sur le développement durable ==> il faut donc un hébergeur avec les même convictions 

Il existe de nombreux hébergeur mais aussi des vps (qui ne m'interresse pas car je trouve plus simple de travailler avec des hébérgeurs)

 Voici les hébergeurs retenu : 
 
 - [1] Hostinger : L'offre proposée ici est intérésante mais n'est pas gratuite : 3€/mois.

 - [2] AWS : Il existe beaucoup d'offres chez aws( EC2: 750 heures de calculs, Amazon S3: 5go de stockage, Amazon Lightsail: Tout ce dont 
             vous avez besoin pour lancer votre projet ) Ici LightSail nous interesse le plus 

 - [3] OvhCloud : OVH ne donne pas accès à d'offres interresantes/gratuites qui irait pour notre projet. 

 
 - [4] Azure : 100$ de crédit avec Students pack et l'accès à un pack de services gratuit ( vm, sql db, db blob...) 

| Hébergeur | Prix     | DB     | Type         | Service |
| --------  | -------- |-------- |--------------|---------|
| Hostinger | 3€/mois  |  /      | Iaas         | + |
| AWS       | Gratuit  |Amazon RDS   | IaaS et CaaS |++|
| OvhCloud  | 3,5€/mois| /       | IaaS         |+|
| Azure     | Gratuit  |SQL Database    | IaaS et CaaS |++|


[4] Etant donné que Hostinger et OVHCloud ne sont pas gratuit je les élimine directement. Il me reste à choisir entre Azure et AWS qui sont très similaire de part leurs pricing, service, documentation. Mon choix se pose sur Azure car je suis déja un peut familiarisé avec cet environnement. Son offre avec GitHub Student est vraiment intéressante mais surtout pour son immense communauté et documentation qui à mon avis, nous sera de grande utilité. Azure propose également un service gratuit de stockage de données ( Azure SQL Database ) qui sera necessaire pour le projet. Il existe Azure Application Gateway ou Azure Front Door pour gérer l'accès aux applications web. Azure Firewall. Ou bien Azure Container Instance avec VNet qui permet de séparer les réseaux. tout ces services nous seront clairement utile. 

[6] De plus Azure se lance dans des démarches de réduction d’émissions Carbon et assure fonctionner d’ici 2025 avec 100% d’énergie renouvelables. 

##  Sources : 
- [1] Version du 8/3/2023 Auteur: inconnu <a href="https://www.hostinger.fr/?ppc_campaign=google_search_brand&bidkw=hostinger&gclid=Cj0KCQjwtsCgBhDEARIsAE7RYh3FAOur7MdnhrT4npYSyuksBV1hyjib2sIho_f4pEO9w3fB5SCh5m0aAqKjEALw_wcB"> La Plateforme d'Hébergement faite pour vous - Hostinger </a> consulté le 8/3/2023

- [2]  Version du 8/3/2023 Auteur: inconnu <a href="https://aws.amazon.com/fr/free/?all-free-tier.sort-by=item.additionalFields.SortRank&all-free-tier.sort-order=asc&awsf.Free%20Tier%20Types=*all&awsf.Free%20Tier%20Categories=*all"> Offres et services gratuits | Solution de cloud | Amazon Web Services </a> consulté le 8/3/2023

- [3] Version du 8/3/2023 Auteur: inconnu <a href="https://www.ovhcloud.com/fr/public-cloud/cloud-computing/iaas-paas-saas/#:~:text=Il%20facilite%20l'utilisation%20de,(Software%20as%20a%20Service)"> OVH devient OVHcloud.com : Leader européen du Cloud </a> consulté le 8/3/2023

- [4] Version du 8/3/2023 Auteur: inconnu <a href="https://azure.microsoft.com/fr-fr/pricing/purchase-options/pay-as-you-go.
"> Paiement à l’utilisation – Acheter directement | Microsoft Azure </a> consulté le 8/3/2023

- [5] Version du 8/3/2023 Auteur: inconnu <a href="https://www.logiciels.pro/logiciel-saas/microsoft-azure/#:~:text=Microsoft%20Azure%20est%20en%20moyenne,sont%20donc%20globalement%20tr%C3%A8s%20satisfaits">  Avis/évaluations sur AZURE   </a> consulté le 8/3/2023

- [6] Version du 8/3/2023 Auteur: inconnu <a href="https://azure.microsoft.com/fr-fr/explore/global-infrastructure/sustainability/#carbon-benefits"> Aspect éco d'Azure </a> consulté le 8/3/2023



