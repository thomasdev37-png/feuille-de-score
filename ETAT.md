# État du projet : Feuille de score

_Mis à jour le 11 décembre 2026. Tenu à jour par Claude à chaque changement du projet, dans le même commit. Ce dépôt est public : rien de privé ici._

## Objectif

Un compteur de points pour jeux de société, installable sur téléphone et utilisable hors ligne. Les évolutions viennent de l'usage.

## Où on en est

La **v2.3** est en ligne sur GitHub Pages et confirmée sur le téléphone (10 déc. 2026). Ce dépôt ne contient que la version construite ; la source (`src/`, `build.py`, tests) n'est pas encore sur GitHub.

## Fait récemment

- 28 nov. : v2.3, gestion de l'historique (sélection, suppression, renommage).
- 28 nov. : v2.2, écran de fin à onglets Podium, Feuille, Stats.
- 28 nov. : v2.1, mode « à chaque tour » pour les jeux sans manches.
- 22 nov. : v2.0, appli installable et hors ligne.

## En cours

Rien côté code. La source complète (`src/app.html`, `build.py`, `assets/`, 6 tests Playwright, `CLAUDE.md`, `DOSSIER-DE-REPRISE.md`) a été fournie le 10 déc. sous forme d'archive, gardée pour l'instant dans les fichiers du projet Claude (`reprise/feuille-de-score-reprise.zip`). Vérifié le 10 déc. : elle reconstruit exactement le `main` actuel (nom de cache `2.3-5696c29d` = version + empreinte de la source). Le build et les tests n'ont pas pu être lancés depuis une session Claude en ligne (exécution de code d'archive bloquée) : comparaison faite fichier par fichier.

## Prochaines étapes

1. Décider où garder la source : dans ce dépôt public, sur une branche à part, ou dans un dépôt privé séparé. Tant que ce n'est pas fait, elle n'existe qu'en local.
2. Mettre à jour le `README.md` (il décrit encore la v2.0) au prochain déploiement.
3. Une fois la source rangée : suivre le déroulé de `CLAUDE.md` (modifier `src/app.html`, augmenter `VERSION`, `build.py`, tous les tests, copier `dist/pwa/` ici, pousser, vérifier le déploiement, republier la page Claude).

## Idées en réserve (proposées par Claude, jamais demandées)

- Rappel d'export ou partage du fichier de sauvegarde, pour ne pas tout perdre si les données du navigateur sont effacées.
- Lancer les tests automatiquement (GitHub Actions) ; aujourd'hui ils se lancent à la main.
- Limites connues jamais signalées : joueur ajouté en cours de partie en mode « à chaque tour », temps non retiré par « Corriger la dernière manche », vestige `S.hidden`. À traiter seulement si ça gêne.
- Modes par jeu (Mölkky, Yam's…) : rien à faire sans demande.

## Ce qui attend une décision

- Où garder la source (voir ci-dessus). Options proposées le 10 déc. : branche `source` de ce dépôt (recommandée par Claude : le site ne change pas), dossier `source/` dans `main` (publié sur le site), nouveau dépôt privé, ou ne rien pousser. Pas encore tranché.
- Continuer ou non à publier aussi la version page Claude.
- Le calcul de la « Plus belle remontée » (retard sur le premier rattrapé) est un choix de Claude, à confirmer à l'usage.
