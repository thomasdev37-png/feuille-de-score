# Objectifs : Feuille de score

_Créé le 11 décembre 2026 à partir du dossier de reprise (10 déc.) et des échanges du projet Claude. À lire avant chaque tâche. Ce dépôt est public : rien de privé ici._

## But

Remplacer la feuille de score papier pendant une partie de jeu de société. Un seul téléphone (Android, Chrome) sert de feuille pour toute la table : joueurs dans l'ordre de la table, points à chaque manche ou à chaque coup (jeux sans manches comme le Qwirkle), chrono, puis classement, stats et historique. De 1 à 12 joueurs. Doit marcher hors ligne et s'installer avec sa propre icône. Coût : 0 €.

Ce que le propriétaire a demandé, en ses mots : « pratique et pas long à mettre en place », « retirer tout ce qui est inutile et prend de la place pour rien », « ultra pratique et complet, quali ».

## Priorités

1. Ranger la source quelque part de sûr (décision en attente, voir `ETAT.md`). Sans ça, aucune évolution sûre.
2. Ensuite, les évolutions viennent de l'usage : on livre ce qui est demandé, pas de fonction ajoutée sans demande.

## Règles

- **Ne jamais perdre l'historique des joueurs** : ne pas changer la clé `feuille-de-score-v1`, `v: 1`, ni le sens d'un champ existant ; tout nouveau champ est facultatif et complété dans `fixGame()`.
- **Un seul fichier source `src/app.html`**, sans framework, sans dépendance, sans service distant. `build.py` produit la version installable et la version page Claude.
- **Toute modification** : augmenter `VERSION`, lancer `build.py` puis tous les tests, et ne jamais toucher `dist/` ou ce dépôt à la main. Détails dans `CLAUDE.md` de la source.
- **Dépôt public** (obligatoire pour GitHub Pages gratuit) : il ne contient que l'appli construite. Jamais d'export JSON ni de prénoms de joueurs.
- **Garder les fichiers `LICENSE-*.txt` des polices** (SIL OFL 1.1).
- **Demandes du propriétaire à respecter** : fin de partie jamais automatique, chrono par joueur activé par défaut, aucun jeu proposé, pas de texte d'aide qui prend de la place, pas de contenu en double.
- Textes en français, en tutoyant.

## Direction artistique

Identité « feuille Seyès », pour une lecture d'un coup d'œil sur un téléphone posé sur la table et un aspect qui ne fait pas « appli générique » :

- papier blanc réglé, stylo bleu `#2440b3`, cercle rouge de prof `#d43f49` ;
- police manuscrite Playpen Sans pour les noms et les chiffres, Atkinson Hyperlegible Next pour l'interface (polices locales dans l'appli installée) ;
- joueurs en pions, 8 couleurs vérifiées pour les daltonismes en clair et en sombre (les joueurs 9 à 12 reprennent ces couleurs en pion creux) :
  - clair : `#2a78d6 #eb6834 #1baf7a #eda100 #e87ba4 #008300 #6250d6 #e34948`
  - sombre : `#3987e5 #d95926 #199e70 #c98500 #d55181 #0ca30c #9085e9 #e66767`
- ne pas modifier cette palette sans la revérifier ; couleurs en variables CSS uniquement ;
- si un jour on ajoute des modes par jeu : noms et présentation sobres, sans logo ni visuel d'éditeur.
