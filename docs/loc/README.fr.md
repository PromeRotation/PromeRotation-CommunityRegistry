# Traduire l’interface de PromeRotation

[简体中文](../../Loc/README.md#简体中文) · [English](../../Loc/README.md#english) · [日本語](README.ja.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [한국어](README.ko.md)

Ce dossier contient les textes de l’interface de PromeRotation. Vous pouvez proposer une correction ou ajouter une langue en ouvrant une pull request.

## Choisir le fichier à traduire

| Fichier | Rôle |
| --- | --- |
| `zh-CN.json` | Texte de référence en chinois simplifié. L’équipe de maintenance le synchronise avec le code de PromeRotation lors des nouvelles versions. Ne le modifiez pas dans une contribution de traduction. |
| `en.json` | Traduction anglaise intégrée à PromeRotation et actualisable en ligne. Les corrections sont les bienvenues. |
| `<lang>.json` | Traductions communautaires. Vous pouvez ajouter un fichier ou corriger une traduction existante. |

Nommez le fichier avec une balise de langue BCP-47. Utilisez par exemple `fr.json`, `de.json`, `ko.json`, `zh-TW.json` ou `ja.json` (et non `jp.json`). Réservez `custom.json` aux essais locaux.

Une fois intégrée à `main`, la traduction est maintenue dans ce dépôt. Même si la langue ne figure pas encore dans la liste intégrée à PromeRotation, vous pouvez déjà l’utiliser en jeu grâce à l’aperçu local décrit ci-dessous.

## Structure et textes de remplacement

- Reprenez les deux niveaux du JSON source, sous la forme `{ "page": { "clé": "traduction" } }`. Traduisez uniquement les valeurs. Les noms des pages et les clés doivent être identiques à ceux de `zh-CN.json`.
- Enregistrez en UTF-8 sans BOM, avec des fins de ligne LF et une indentation de deux espaces. Chaque clé doit être unique au sein de son objet.
- Si une clé manque sur une page, PromeRotation la cherche dans la page commune `通用`. Si aucune traduction n’est disponible, le texte chinois intégré s’affiche. Les contributions partielles sont acceptées. Omettez les entrées qui restent à traduire au lieu de leur attribuer une chaîne vide.

## Rédiger les traductions

1. Conservez les paramètres de formatage .NET tels que `{0}`, `{1}`, `{0:D2}`, `{0:F3}`, `{0:0.#}` ou `{0:HH:mm:ss.fff}`. Vous pouvez les déplacer dans la phrase, mais leurs indices et leurs formats doivent rester identiques. Pour afficher des accolades littérales, écrivez `{{` et `}}`.
2. Préférez des libellés courts pour les boutons, onglets, barres latérales et listes déroulantes ImGui. Vérifiez en particulier la largeur disponible sur les écrans d’authentification et de réglages, ainsi que dans les titres des fenêtres superposées.
3. Reprenez les termes du client FFXIV dans la langue cible. Gardez les sigles et identifiants techniques tels que `ACR`, `QT`, `PTL`, `Pr`, `Dalamud`, `ImGui`, `DirectX 11`, `C#`, `JobId` et `DataId`.
4. N’ajoutez ni URL, ni lien promotionnel, ni coordonnées absents du texte source. PromeRotation insère notamment les liens d’invitation officiels à la place de `{0}` au moment de l’affichage.

## Tester en jeu

1. Ouvrez le dossier de configuration de PromeRotation. Il se trouve généralement dans `%APPDATA%\XIVLauncher\pluginConfigs\PromeRotation\` pour le client international, ou dans `%APPDATA%\XIVLauncherCN\pluginConfigs\PromeRotation\` pour le client chinois.
2. Ouvrez le sous-dossier `Loc` ou créez-le si nécessaire. Copiez-y votre traduction sous le nom `custom.json`. Le fichier d’aperçu se trouve ainsi dans `Loc/custom.json`, sans écraser `en.json`.
3. Sur l’écran d’authentification ou dans les réglages généraux, ouvrez la liste des langues et choisissez `Custom (Local)`. Cette option apparaît uniquement si le fichier est présent.
4. Après chaque modification, enregistrez le fichier et cliquez à nouveau sur `Custom (Local)`. La traduction est rechargée sans redémarrer le jeu ni le plugin. Les entrées manquantes s’affichent en chinois simplifié.

## Proposer une contribution

1. Créez un fork du dépôt et une branche de travail. Ajoutez ou modifiez `Loc/<lang>.json`, par exemple `Loc/fr.json`. N’incluez pas votre copie locale `custom.json`.
2. Si vous disposez de Node.js 18 ou d’une version ultérieure, vous pouvez lancer `node .github/scripts/validate-loc.mjs` à la racine du dépôt.
3. Ouvrez une pull request vers la branche `main` de ce dépôt.

Pour les changements dans `Loc/**`, l’action GitHub **Validate Localization** vérifie le nom du fichier, son encodage, sa taille, la syntaxe JSON, les doublons, la structure à deux niveaux et les modifications du modèle chinois. Elle contrôle aussi la présence des clés dans le modèle, les valeurs vides, les indices et formats des paramètres, les nouvelles URL et les caractères de contrôle non autorisés. Le résumé indique le taux de couverture de chaque langue.

Cette vérification s’effectue en lecture seule. Elle ne fusionne ni ne ferme les pull requests. L’équipe de maintenance relit chaque contribution avant son intégration.
