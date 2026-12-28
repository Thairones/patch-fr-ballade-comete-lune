# Ballade de la Comète et de la Lune, patch français

![Écran titre : Ballade de la Comète et de la Lune](apercu.jpg)

Traduction française non officielle de *Ballade de la Comète et de la Lune : Prologue* (彗月行前传), un jeu d'action et d'énigmes fait avec RPG Maker. L'auteur est 熊的选民 (Xiong Da).

Le jeu se passe un soir de Nouvel An chinois, à la fin des années 90, dans une ville portuaire du nord de la Chine. La version traduite est celle du 7 février 2018.

Tout est traduit directement depuis le chinois : les dialogues, les menus et les images avec du texte. Il faut déjà avoir le jeu, ce dépôt contient seulement le patch.

## Installation

1. Télécharge le jeu original. Le lien est sur [cette page](https://jeux-rpgmaker-fr.vercel.app/#jeux). Décompresse-le avec 7-Zip ou WinRAR, et garde une copie du dossier.
2. Télécharge le zip du patch sur la page [Releases](../../releases/latest) et mets tout son contenu dans le dossier du jeu, à côté de `Game.exe`.
3. Double-clique sur `Installer le patch.bat` et attends la fin.
4. Lance `Game.exe`. Tu n'as rien d'autre à installer, et Windows peut rester en français.

Windows peut afficher un avertissement, car le `.bat` n'est pas signé. Clique sur « Informations complémentaires » puis « Exécuter quand même ». Le script qui fait le travail est `patch-fr/_outil.ps1`, et tu peux le lire dans le Bloc-notes.

## Commandes

| Action | Touche |
|---|---|
| Se déplacer, parler, examiner | flèches |
| Faire défiler les dialogues | Ctrl (maintenu) |
| Menu | Échap |
| Sauvegarde rapide, même en combat | F5 |
| Chargement rapide | F6 |
| Indice | F7 |
| Attaquer | Espace |
| Technique | D |
| Objets raccourcis | A et S |
| Changer d'arme | Z |
| Changer de personnage | Page précédente, Page suivante |
| Fenêtre / plein écran | Alt + Entrée |

## Ce que la version française ajoute

- des indices avec F7 pour les énigmes difficiles. Chaque indice est plus précis que le précédent, et la réponse ne vient qu'à la fin, si tu la demandes.

## Ce qui n'est pas vérifié

Personne n'a encore fini le jeu avec ce patch. Un programme a fait défiler les textes dans le jeu pour repérer ceux qui débordent et les plantages, et l'installation a été testée sur une copie propre du jeu. Il peut quand même rester des erreurs ou des phrases maladroites. Si tu en trouves, ouvre une [Issue](../../issues) avec une capture d'écran.

## Comment ça marche

L'installateur vérifie d'abord que tu as la bonne version du jeu, et il s'arrête sans rien changer si ce n'est pas le cas. Les fichiers chinois qu'il remplace sont gardés dans le dossier « Sauvegarde chinois ». Pour revenir en arrière, copie ce dossier par-dessus le jeu.

Le patch contient les fichiers du jeu où il y avait du texte, en version française : cartes, base de données, scripts et quelques images.

La traduction a été faite avec l'aide de Claude (Anthropic).

## Crédits

*Ballade de la Comète et de la Lune : Prologue* appartient à 熊的选民 (Xiong Da). Ce patch est une œuvre de fan, faite sans la participation de l'auteur. Si l'auteur souhaite son retrait, une Issue suffit.

本补丁为非官方爱好者法语翻译，不包含游戏本体。如作者希望下架，请在 Issue 中告知。
