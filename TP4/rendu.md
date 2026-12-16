P4 — Calendrier et capacité

TP4.1 Le calendrier

Jours ouvrés du 07/12/2026 au 26/02/2027, mois par mois :

Exemple résolu (site de mangues de la démonstration) : mai 2027 compte 19 jours ouvrés, soit 21 jours du lundi au vendredi moins l'Ascension et le lundi de Pentecôte.

periode

jours_ouvres

12/2026

14

01/2027

20

02/2027

20

total

54

Jours non travaillés (fériés, fermeture, absences) :

Jours fériés : 25/12/2026 (vendredi), 01/01/2027 (vendredi).

Fermeture GrandArome : du 28/12/2026 au 01/01/2027 (5 jours ouvrés : 28/12, 29/12, 30/12, 31/12/2026 et 01/01/2027 ; le 01/01/2027 est à la fois férié et fermé, pas de double décompte).

Absences individuelles : Développeur 1 du 22/02/2027 au 24/02/2027 (3 jours ouvrés) ; Développeuse 2 du 15/02/2027 au 19/02/2027 (5 jours ouvrés) ; Testeuse du 08/02/2027 au 09/02/2027 (2 jours ouvrés).

Dans planning.gan, saisissez les absences dans les « Jours de congés » de chaque personne.

TP4.2 La capacité

capacite = (jours_ouvres − absences) × affectation, en jours-personne. L'affectation est la part du temps que la personne donne au projet (TP4/donnees.md, « Les personnes »), et non sa part sur une tâche.

ressource

periode

jours_ouvres

absences

affectation

capacite

ANA

12/2026

14

0

0,5

7

ANA

01/2027

20

0

0,5

10

ANA

02/2027

20

0

0,5

10

DEV1

12/2026

14

0

1

14

DEV1

01/2027

20

0

1

20

DEV1

02/2027

20

3

1

17

DEV2

12/2026

14

0

0,8

11,2

DEV2

01/2027

20

0

0,8

16

DEV2

02/2027

20

5

0,8

12

TEST

12/2026

14

0

0,75

10,5

TEST

01/2027

20

0

0,75

15

TEST

02/2027

20

2

0,75

13,5

KARIM

12/2026

14

0

0,5

7

KARIM

01/2027

20

0

0,5

10

KARIM

02/2027

20

0

0,5

10

Ressource dont la capacité est inférieure à la charge du mois : ANA en 12/2026 (capacité 7 j-p contre charge 9 j-p, soit -2 j-p).

Bonus

TP4.B1 (TP4/donnees.md, section « Bonus ») : Absence de Karim Caisse du 25/01/2027 au 05/02/2027 (5 jours ouvrés en 01/2027, 5 jours ouvrés en 02/2027). Capacité KARIM en 01/2027 = (20 − 5) × 0,5 = 7,5 j-p (charge 0 → pas de manque). Capacité KARIM en 02/2027 = (20 − 5) × 0,5 = 7,5 j-p (charge 2 → pas de manque). Aucun nouveau manque de capacité n'apparaît.

TP4.B2 (TP4/donnees.md, section « Bonus 2 ») : Avec le 04/01/2027 non travaillé pour toute l'équipe (jours_ouvres de 01/2027 = 19), capacités en 01/2027 : ANA = 9,5 (charge 0), DEV1 = 19 (charge 7), DEV2 = 15,2 (charge 11,2), TEST = 14,25 (charge 2,25), KARIM = 9,5 (charge 0). Aucun nouveau manque de capacité n'apparaît.