### TP8 — Bilan

### TP8.1 Prévu et réel

La date prévue est celle de la baseline : les jalons ont les mêmes dates dans la baseline du TP5 et dans celle d'après le comité. L'écart est en jours ouvrés ; un écart positif est un retard.

Exemple résolu (site de mangues de la démonstration) : le jalon « Site ouvert aux clients » est prévu le 24/06/2027 et atteint le 24/06/2027, donc l'écart est 0.

jalon

prevu

reel

ecart

J1 Besoins validés

14/12/2026

14/12/2026

0

J2 Choix du prestataire de paiement validé

22/12/2026

22/12/2026

0

J3 Recette signée

08/02/2027

26/02/2027

+14

J4 Mise en service

01/03/2027

12/03/2027

+9

Une ligne par fait de « Ce qui s'est passé » (TP8/donnees.md), avec son type : estimation, imprévu ou changement de périmètre. prevu et reel sont des durées en jours ouvrés. Le prévu vient de la baseline après comité. Pour les obligations de conformité, prenez C4 : elle n'existait pas dans la première baseline (TP5), donc prevu = 0.

tache

prevu

reel

ecart

type

cause

T5 Intégration du paiement

6

16

+10

imprévu

Retard de deux semaines (10 jours ouvrés) du prestataire sur la livraison du module de paiement.

T4 Écran de commande

10

14

+4

estimation

Sous-estimation de la durée de développement et suivi déclaratif optimiste (« finie à 90 % » au 15/01/2027 alors qu'il restait 3 jours).

T7 Mails de confirmation et historique

5

8

+3

estimation

Sous-estimation de la charge réelle de réalisation des mails de confirmation et de l'historique.

C4 Validation de conformité par Odile

0

10

+10

changement de périmètre

Ajout tardif des obligations de conformité au TP6 (absentes de la première baseline TP5), incluant 10 jours ouvrés de validation externe.

### TP8.2 Les leçons

Trois actions pour le prochain projet. Chacune commence par un verbe, dit qui la fait, et se rattache à un écart de l'étape 1.

Organiser une revue croisée des estimations avec les développeurs avant de valider la baseline (le chef de projet et l'équipe technique) — reliée aux écarts d'estimation sur T4 (+4 j) et T7 (+3 j).

Exiger un suivi hebdomadaire basé sur le « fait » et le « reste à faire » en jours ouvrés plutôt que sur un pourcentage annoncé (le chef de projet) — reliée à l'écart sur T4 (+4 j, annoncée à 90 % au lieu de 79 % réel).

Impliquer la responsable qualité dès la phase de cadrage et fixer des points de contrôle contractuels avec les prestataires externes (le chef de projet et Thomas) — reliée aux écarts sur C4 (+10 j, changement de périmètre) et T5 (+10 j, imprévu prestataire).

Action sur l'estimation (TP3) : Action 1 (revue croisée des estimations avant la baseline) ; action sur le suivi (TP7) : Action 2 (suivi en « fait / reste à faire » plutôt qu'en % déclaratif).

### Bonus

### TP8.B1 : 

Non, le chemin critique ne change pas. En refaisant le réseau du TP5 avec les durées réelles (T4 = 14 j, T5 = 16 j, T7 = 8 j, PROV = 0 j), la durée totale du réseau passe de 54 à 59 jours ouvrés, mais les tâches à marge nulle restent exactement les mêmes : T1 → J1 → T2 → T4 (+2 j) → T5 → T8 → J3 → T9 → T10 → PROV → J4. Les tâches déjà non critiques voient simplement leur marge augmenter (T3 : 2 j, T7 : 10 j au lieu de 3 j, J2 : 18 j au lieu de 14 j, T6 : 36 j au lieu de 22 j) car les principaux retards (T4 et T5) ont eu lieu sur le chemin critique existant.

### TP8.B2 (planning.gan) : 
 
 En comparant les dates de fin réelles à la baseline après comité (TP6), les tâches finies après leur baseline (à mettre en rouge) sont : T4, T5, T7, T8, T9, T10, PROV, C2, C3, C4 (ainsi que les jalons en retard J3, J4, J6). Seules T1, T2, T3, T6, C1 (et les jalons J1, J2, J5) ont terminé à la date prévue.