# Biens à protéger

- Infrastructure : VM Azure, container
- Service web : application, base de données, API
- Données : données stockées dans la base de données, données transmises entre le client et le serveur

# Vulnérabilités et menaces

- Accès non autorisé au service web ou à la VM
- Injections SQL
- Attaques par force brute
- Déni de service (DoS/DDoS)
- Failles de sécurité dans les applications ou les API

# Risques associés

### Accès non autorisé
- Probabilité : Moyenne
- Impact : Fort
- Estimation du risque : Élevé
- Contre-mesure : Authentification forte, pare-feu, logs et surveillance

### Injections SQL
- Probabilité : Moyen
- Impact : Fort
- Estimation du risque : Élevé
- Contre-mesure : Validation des entrées, paramétrage des requêtes SQL, WAF "Web Application Firewall"

### Attaques par force brute
- Probabilité : Moyenne
- Impact : Fort
- Estimation du risque : Important
- Contre-mesure : Limitation du nombre de tentatives, CAPTCHA, verrouillage de compte

### Déni de service (DoS/DDoS)
- Probabilité : Faible
- Impact : Fort
- Estimation du risque : Moyen
- Contre-mesure : Pare-feu, CDN, monitoring et alertes

### Failles de sécurité
- Probabilité : Moyenne
- Impact : Fort
- Estimation du risque : Important
- Contre-mesure : Mises à jour régulières, tests de sécurité, formation du personnel

# Classement des menaces
1. Accès non autorisé
2. Injections SQL
3. Failles de sécurité
4. Attaques par force brute
5. Déni de service (DoS/DDoS)

# Contre-mesures
- Authentification forte
- Pare-feu
- Validation des entrées
- Paramétrage des requêtes SQL
- Web Application Firewall (WAF)
- Limitation du nombre de tentatives de connexion
- CAPTCHA
- Verrouillage de compte
- Content Delivery Network (CDN)
- Monitoring et alertes
- Mises à jour régulières
- Tests de sécurité
- Formation du personnel

# Mise en place des contre-mesures
- Implémentation des contre-mesures dans le prototype
- Configuration et tests des différentes solutions de sécurité

# Risques résiduels
- Possibilité d'attaques ciblées et sophistiquées
- Éventuelles failles de sécurité non détectées

# Maintenance
- Plan de suivi : vérification régulière du bon fonctionnement des contre-mesures
- Monitoring : surveillance continue des logs et alertes
- Stratégies de réaction/mitigation : procédures en cas d'incident de sécurité
- Mises à jour : application régulière des correctifs de sécurité et des nouvelles versions des logiciels
- Formation : sensibilisation et formation continue du personnel aux enjeux de la sécurité informatique
