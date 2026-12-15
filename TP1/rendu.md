# TP1 — Fiche projet

Votre pari avant de commencer : la mise en service du 01/03/2027 vous semble-t-elle tenable ? Tenable à condition de garder un périmètre strict (module de paiement déjà prêt, pas de refonte du site vitrine), de sécuriser la recette d'Odile et la formation de Karim avant le lancement, et de prévoir une provision visible pour les aléas.

## TP1.1 Objectif et périmètre

### Objectif

Mettre en service l'application web de commande en ligne de GrandArome (avec intégration du paiement, transmission à l'entrepôt et formation de l'équipe) le 01/03/2027.

### Inclus (repris du cas, déjà rempli)

- Commande en ligne : choix des cafés et des quantités, validation
- Paiement en ligne (module du prestataire, intégré par l'équipe)
- Transmission des commandes à l'entrepôt
- Mail de confirmation au client
- Historique des commandes du client
- Formation de l'équipe de l'entrepôt

### Hors périmètre (3 au moins)

- Application mobile à installer (un site web utilisable sur téléphone suffit)
- Programme de fidélité
- Vente aux particuliers
- Suivi du livreur en temps réel
- Modification du site vitrine
- Version en anglais

## TP1.2 Le triangle

Contrainte fixée par Thomas : le **délai** (mise en service le 01/03/2027, non négociable selon son mail), accompagné d'un budget voté par Nadège.
Arbitrage si la date ne tient pas : comme le triangle périmètre / délai / coût est lié, il faut jouer sur le **périmètre** (réduire ou reporter des fonctionnalités/lots) ou demander au comité de pilotage une exception sur le **coût** / le **délai** (renfort ou report).

## TP1.3 Livrable, activité ou jalon

- Maquettes des écrans de commande : livrable
- Interviewer trois cafés clients : activité
- Choix du prestataire de paiement validé par Nadège : jalon
- Guide d'utilisation pour les cafés : livrable
- Former l'équipe de Karim : activité
- Recette signée par Odile : jalon
- Application installée sur le serveur de production : livrable
- Rédiger les textes des écrans : activité

## Bonus

1. Un développeur est absent deux semaines : provision visible / réaffectation interne ou ajustement du périmètre si le chemin critique est touché.
2. La recette trouve plus d'anomalies que prévu : réserve de temps (provision) avant mise en service ou report de fonctionnalités non bloquantes.
3. Le transporteur signe son contrat trois semaines plus tard que prévu : anticipation contractuelle en amont et découplage des tests/livraison si possible (à vérifier selon l'impact réel sur le périmètre).