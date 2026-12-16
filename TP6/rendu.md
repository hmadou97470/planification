# TP6 — Conformité et demande de changement

Remplacez chaque TODO par votre réponse. Gardez les titres et les en-têtes de tableau tels quels : la correction s'appuie dessus.

## TP6.1 La liste de contrôle

| theme | concerne | raison | ajout |
|---|---|---|---|
| données personnelles | oui | L'application gardera le nom, l'adresse et les commandes de nos clients. | C1 Information des clients sur leurs données |
| accessibilité | oui | Je veux une vérification de la lecture des écrans et de la navigation au clavier. | C3 Vérification de l'accessibilité |
| paiement | oui | Le prestataire de paiement traite les paiements : j'exige son attestation avant l'installation en production. | J5 Attestation du prestataire de paiement reçue |
| sécurité | oui | Les clients auront un identifiant et un mot de passe | C2 Revue de sécurité |
| délais de validation externes | oui | Je commence ma validation quand l'information des clients, la revue de sécurité et la vérification de l'accessibilité sont finies ; il me faut 5 jours ouvrés [10 jours ouvrés avec l'imprévu], et rien ne s'installe en production avant ma validation. | C4 Validation d'odile, J6 validation obtenue |

Dans la colonne « ajout », écrivez l'id et le nom de la tâche ou du jalon ajouté. C1 à C3 sont donnés ; vos nouvelles tâches s'appellent C4, C5…, vos nouveaux jalons J5, J6…. Écrivez « — » si le thème ne vous concerne pas.

Dans planning.gan, chaque obligation concernée devient une tâche ou un jalon, avec l'id écrit ci-dessus. La fin de la validation d'Odile est un jalon daté.


## TP6.2 La demande de changement

### Constat

Suite à la relecture du planning par Odile, les obligations de conformité manquaient au planning initial (baseline du TP5) : information des clients sur leurs données personnelles (C1), revue de sécurité des comptes et mots de passe (C2), vérification de l'accessibilité (C3), réception de l'attestation du prestataire de paiement (J5) et délai de validation externe d'Odile (C4, suivi du jalon daté J6) avant toute installation en production (T9). Avec l'imprévu, le délai de validation d'Odile passe de 5 à 10 jours ouvrés.

### Impact

Durées ajoutées (charge ÷ affectation, arrondi au jour supérieur) :

C1 : 2 ÷ 0,5 = 4 jours ouvrés (du 24/12/2026 au 06/01/2027, après T2).

C2 : 2 ÷ 1 = 2 jours ouvrés (du 27/01/2027 au 28/01/2027, après T5).

C3 : 1 ÷ 0,75 = 2 jours ouvrés (du 15/01/2027 au 18/01/2027, après T4).

C4 (validation d'Odile, délai externe sans charge équipe) : 10 jours ouvrés (du 29/01/2027 au 11/02/2027 ; jalon J6 le 12/02/2027). (Sans l'imprévu, à 5 jours ouvrés : du 29/01 au 04/02/2027, J6 le 05/02/2027, soit 0 jour de retard et 9 jours de provision restante.)

Impact délai : T9 (Installation en production) est décalée du 08/02/2027 au 12/02/2027, soit 4 jours ouvrés de retard par rapport à la baseline (T10 finit le 19/02/2027 au lieu du 15/02/2027). Ce retard est absorbé par la provision, qui passe de 9 jours à 5 jours ouvrés restants ; la date de mise en service (J4) reste maintenue au 01/03/2027 (0 jour de retard sur J4).

Impact coût : (2 + 2 + 1) jours-personne × 500 € = 2 500 € (la validation d'Odile est un délai externe : 0 j-p, 0 €).

### Décision demandée

Demande d'arbitrage au comité de pilotage (Thomas, Nadège Moulin, Odile Grain) :

Option 1 (recommandée) : Accepter l'ajout des obligations de conformité (C1 à C4, J5, J6), valider le surcoût de 2 500 € et absorber les 4 jours ouvrés de retard sur la provision (5 jours restants) afin de maintenir la mise en service (J4) au lundi 01/03/2027.

Option 2 : Accepter l'ajout de la conformité et le surcoût de 2 500 €, mais conserver la provision intacte à 9 jours ouvrés et décaler la mise en service (J4) de 4 jours ouvrés, au vendredi 05/03/2027.

## Bonus

TP6.B1 (TP6/donnees.md, section « Bonus ») : TODO(TP6.B1)

TP6.B2 (vue PERT) : TODO(TP6.B2)
