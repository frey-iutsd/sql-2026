# BDD SQL — BUT3 FA GEA 2026-2027

*IUT de Saint-Denis — cours de Jonas Frey*

Tous les documents du cours sont ici. Pour télécharger un fichier : cliquez dessus, puis sur le bouton de téléchargement (« Download raw file », icône ⤓ en haut à droite).

## Notes de cours

- **[notes/notes-S1-S4.pdf](notes/notes-S1-S4.pdf)** : résumé de tout ce qui a été vu (séances 1 à 4). C'est le document à utiliser pour réviser l'examen.

## Bases de données

- **[sql2/chinook.db](sql2/chinook.db)** : la base des démonstrations (musique). Son schéma (tables et liens) : https://www.sqlitetutorial.net/sqlite-sample-database/
- **[sql2/bdd/](sql2/bdd/)** : les bases individuelles. Prenez le fichier qui porte **votre numéro étudiant** (par exemple `12401234.db`). Si on vous a attribué une lettre (A, B…), prenez le fichier de cette lettre.

## Logiciel

- **SQLiteStudio 3.4.21** (la version des salles de l'IUT) : https://github.com/pawelsalawa/letos/releases/tag/3.4.21 — Windows : `…windows-x64-installer.exe`, Mac : `…macos-x64-installer.dmg`.
- **Sans rien installer (Mac compris)** : https://sqliteonline.com/ — menu **File → Open DB**, puis choisissez votre fichier `.db`.

## Séances et devoirs

| Séance | Date | Contenu | Documents |
|---|---|---|---|
| 1 | 9 sept. | `SELECT`, `WHERE`, `LIKE`, `AND`/`OR`/`IN` | TD1 (sur Teams) |
| 2 | 21 sept. | `DISTINCT`, `ORDER BY`, colonnes calculées, clés, `JOIN` | [diaporama](sql2/), Devoir 2 (sur Teams) |
| 3 | 19 oct. | `COUNT`/`SUM`/`AVG`…, `GROUP BY`, `HAVING` | [diaporama](sql3/seance3-slides.pdf), [Devoir 3](sql3/devoir3.pdf), [démonstration](sql3/demo-seance3.sql) |
| 4 | 3 nov. | `CREATE TABLE`, `INSERT`, `UPDATE`, `DELETE`, jointures sur trois tables | [Devoir 4](sql4/devoir4.pdf) |
| Examen | **reporté** (date sur Teams) | écrit, sur papier, sans ordinateur | [examen blanc](examen-blanc/examen-blanc.pdf), [corrigé](examen-blanc/examen-blanc-corrige.pdf) |

## Optimisation linéaire

| Séance | Date | Contenu | Documents |
|---|---|---|---|
| 1 | mar. 17 nov. | modéliser, méthode graphique, interpréter (Desmos) | [fiche](opti1/fiche-seance1.pdf), [diaporama](opti1/seance1-slides.pdf) |
| 2 | ven. 20 nov. | le Solveur d'Excel, rapport de sensibilité (prix fictifs) | [fiche](opti2/fiche-seance2.pdf), [classeur](opti2/opti2.xlsx), **devoir noté : [votre fichier](opti2/devoir/)** (celui qui porte votre numéro étudiant) |
| 3 | mar. 1er déc. | minimiser un coût, nombres entiers, messages du Solveur | [fiche](opti3/fiche-seance3.pdf), [classeur](opti3/opti3.xlsx), **examen blanc (non noté) : [votre fichier](opti3/examen-blanc/)** (celui qui porte votre numéro étudiant) |

Outils : **Desmos** (séance 1, en ligne, rien à installer) : https://www.desmos.com/calculator. À partir de la séance 2 : le **Solveur d'Excel** (Excel installé sur l'ordinateur ; il n'existe pas dans Excel en ligne), ou à défaut **LibreOffice Calc** (gratuit : https://fr.libreoffice.org, menu Outils → Solveur).

## Rendre un devoir

Un fichier texte `Prénom-NOM-SQL-DevoirN.txt` : une ligne `-- exercice N` avant chaque réponse, les requêtes telles quelles, les réponses qui ne sont pas des requêtes précédées de `--`. Déposez-le dans le devoir correspondant sur Teams, puis cliquez sur **Remettre**.
