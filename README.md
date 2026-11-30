# CATASTERRE — pilotage Agile d'une transformation DevOps

Projet 8 du Master Expert DevOps (OpenClassrooms) : « Managez et encadrez
les équipes d'un projet DevOps ».

**Statut : les quatre livrables sont terminés (novembre 2026) ; soutenance
en décembre 2026.**

## Contexte

CATASTERRE est une **entreprise fictive** (cas d'école d'OpenClassrooms).
Son application web fournit des images satellites traitées pour évaluer
les risques d'un bien immobilier (inondations, séismes, périmètres
nucléaires) ; elle est utilisée par des notaires et des agences
immobilières. Lancée il y a moins d'un an, elle est lente et instable, le
support est trop lent et les équipes de développement et d'exploitation
travaillent en silos.

Dans ce scénario, je joue l'**Expert DevOps** (Scrum Master et référent
DevOps) chargé de cadrer et de piloter la transformation DevOps, avec une
équipe de trois personnes (développement, infrastructure, qualité) et un
renfort externe, sous l'autorité du CTO, Product Owner du projet.

## Livrables

| N° | Livrable | Format | Fichier |
|---|---|---|---|
| 1 | Tableau de bord de veille technologique | XLSX | [veille/](veille/Bouchet_Yohan_1_Veille_technologique_112026.xlsx) |
| 2 | Sprint Backlog (lien public) | PDF du lien | [sprint-backlog/](sprint-backlog/Bouchet_Yohan_2_Sprint_Backlog_112026.pdf) |
| 3 | Proposition commerciale (charges et coûts par sprint) | XLSX | [proposition/](proposition/Bouchet_Yohan_3_Proposition_commerciale_112026.xlsx) |
| 4 | Support du comité projet (20 diapositives) | PDF | [comite/](comite/Bouchet_Yohan_4_Support_comite_projet_112026.pdf) |

Sprint Backlog public (GitHub Projects) :
<https://github.com/users/yohanbouchet/projects/1>

## En bref

| | |
|---|---|
| Périmètre | 19 tickets d'origine → 38 éléments en 7 epics, dont 33 planifiés (143 points) |
| Planning | 5 sprints de 2 semaines, du 23/11/2026 au 12/02/2027, pause et gel des mises en production pendant les fêtes |
| Budget | 75 376 € ; provision d'un sprint (16 349 €) débloquée par le comité |
| Point bloquant | automatisation des tests (phase 2) : sprint ajusté, dette visible, plan de formation, renfort expert |
| Veille | 6 thèmes reliés au backlog, 30 outils comparés, 24 sources vérifiées |

## Méthode

- **Scrum**, complété par des pratiques **Lean** : Kanban avec limite du
  travail en cours, kaizen, jidoka.
- **Priorités MoSCoW**, puis ordre imposé par les dépendances entre
  tâches ; tâches DevOps « habilitantes » ajoutées aux tickets métier.
- **Estimation par analogie** en points (référence : ticket 12 = 3
  points), spikes quand la cause est inconnue ; 1 point ≈ 2/3 de
  jour-homme.
- **Coûts** sur le temps affecté au projet, avec des taux sourcés :
  médianes de l'APEC (2025) par métier, baromètre Malt pour le renfort.
- **Sources publiques et datées** : APEC, Malt, RGESN (écoconception),
  DORA, PMI, documentations officielles des outils.

## Limites

- Cas d'étude : l'avancement du sprint 1 présenté au comité (30/11/2026)
  est **simulé**, et annoncé comme tel ; aucun résultat n'est inventé
  au-delà de cette date.
- Les charges sociales, l'hébergement de la préproduction et les licences
  sont des hypothèses écrites dans la proposition commerciale.
- Les outils proposés par la veille restent à valider par l'équipe, par
  une mesure sur les données de CATASTERRE.

## Mention de l'IA

Rédigé par l'IA, relu et approuvé par l'auteur. Les choix (priorités,
estimations, budget, risques, formations) sont ceux de l'auteur.
