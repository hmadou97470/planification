# TP3 — Estimation, risques et affectations

Remplacez chaque TODO par votre réponse. Gardez les titres et les en-têtes de tableau tels quels : la correction s'appuie dessus.

## TP3.1 Estimer

E = (O + 4M + P) ÷ 6, en jours-personne. Quand P dépasse le double de O, écrivez une hypothèse en une phrase. Sinon, écrivez « — ».

*Exemple résolu (site de mangues de la démonstration) : pour « Panier, commande et stocks », O vaut 7, M vaut 9 et P vaut 17, donc E vaut 10. P dépasse le double de O, d'où l'hypothèse : le calcul des frais de livraison selon le poids est encore flou.*

| id | tache | O | M | P | E | hypothese |
|---|---|---|---|---|---|---|
| T1 | Cahier des charges | 4 | 5 | 6 | 5,0 | — |
| T2 | Maquettes des écrans | 3 | 4 | 5 | 4,0 | — |
| T3 | Modèle des données | 2 | 3 | 4 | 3,0 | — |
| T4 | Écran de commande | 6 | 8 | 10 | 8,0 | — |
| T5 | Intégration du paiement | 3 | 5 | 13 | 6,0 | La documentation technique du prestataire de paiement n'a pas encore été reçue. |
| T6 | Envoi des commandes à l'entrepôt | 3 | 4 | 5 | 4,0 | — |
| T7 | Mails de confirmation et historique | 2 | 3 | 10 | 4,0 | Le format des mails de confirmation n'a pas encore été validé par Thomas. |
| T8 | Recette | 4 | 5 | 12 | 5,8 | Le nombre d'anomalies qui seront découvertes lors de la recette est inconnu. |
| T9 | Installation en production | 1 | 2 | 3 | 2,0 | — |
| T10 | Formation de l'équipe de l'entrepôt | 1 | 2 | 3 | 2,0 | — |
| PROV | provision |  |  |  | 9 |  |


## TP3.2 Risques et provision

| id | risque | probabilite | impact | criticite | parade | responsable |
|---|---|---|---|---|---|---|
| R1 | Retard ou manque de précision de la documentation du prestataire de paiement (T5) | 3 | 3 | 9 | Relancer le prestataire et valider le choix dès L2 avec la documentation technique | Thomas |
| R2 | Découverte d'un nombre élevé d'anomalies bloquantes lors de la recette (T8) | 2 | 3 | 6 | Réaliser des tests intermédiaires avant la recette et conserver une provision visible | Odile Grain |
| R3 | Validation tardive du format des mails de confirmation par le client (T7) | 2 | 2 | 4 | Faire valider les gabarits de mails dès la phase de conception | Thomas |

La provision est la ligne PROV du tableau « Estimation » : un tiers de la somme des P − E, arrondi au jour. On ne gonfle aucune tâche.

Probabilité et impact : 1 faible, 2 moyen, 3 fort.


## TP3.3 Affectations

Dans planning.gan, donnez à chaque tâche une personne du cas et sa part du temps (entre 0 et 100 %). Saisissez aussi la durée de chaque tâche (E ÷ affectation, en jours ouvrés), et ajoutez la tâche « PROV Provision » dans le lot Mise en service.


## Bonus

Si une personne passe de 100 % à 50 % sur une tâche à charge égale, la durée double (car durée = charge ÷ affectation).

TP3.B2 (planning.gan) : Tâche « PROV Provision » ajoutée dans le lot L5 Mise en service avec une durée de 9 jours ouvrés, sans gonfler les estimations des tâches T1 à T10.