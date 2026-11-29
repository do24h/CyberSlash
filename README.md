# CyberSlash — L’histoire de Kaito

CyberSlash est un jeu vidéo réalisé en équipe au **Cégep de Rosemont** avec **Unity 6**. Il suit Kaito dans deux aventures, du jeu de plateformes 2D à l’action 3D.

- **La Vengeance (2D)** — Traverse une ville cyberpunk, saute de plateforme en plateforme, affronte les ennemis et résous les énigmes pour briser la simulation.
- **L’Évasion (3D)** — Traverse le Labyrinthe, la Chapelle et le Port. Les objectifs vont de la collecte de clés au combat contre un boss et à la fuite en bateau.

[Site du jeu](https://cyberslash-lyart.vercel.app/) · [Télécharger la version jouable](https://github.com/WilkinsGBE/jeux3D/releases/tag/v1.0-build) · [Dépôt d’origine de l’équipe](https://github.com/WilkinsGBE/jeux3D)

## La Vengeance — Jeu 2D

Kaito doit progresser dans une ville cyberpunk pour sortir de la simulation. Le mode 2D associe sauts de précision, combats, pièges et énigmes. Le joueur surveille sa santé, récupère des objets et accumule des points au fil des niveaux.

Le menu **Monde 2D** propose trois niveaux. **Résidence** ouvre le parcours, **Les Toits** fait traverser les plateformes de la ville et **L’Église** mène aux énigmes et aux ennemis de la simulation.

Pour jouer à cette partie, lancer la [version publiée par l’équipe](https://github.com/WilkinsGBE/jeux3D/releases/tag/v1.0-build), choisir **Jouer 2D**, saisir un surnom, puis sélectionner un niveau. La scène par défaut de la branche `main` ne donne pas accès à ce menu.

## Aperçus

![Menu principal de CyberSlash avec les modes 2D et 3D](captures/menu.png)

![L’Église, troisième niveau du mode 2D](captures/eglise-2d.png)

![L’Évasion, aperçu du mode 3D](captures/evasion-3d.png)

## Jouer à la version publiée

1. Sur la [page de la release](https://github.com/WilkinsGBE/jeux3D/releases/tag/v1.0-build), télécharger **PROJET-FINAL_3D.zip** (414 Mo).
2. Extraire l’archive au complet.
3. Sous **Windows**, ouvrir `VersionWindows/CyberSlash3D.exe`. Garder l’exécutable et ses dossiers de données ensemble. Sous **macOS**, ouvrir `VersionMac.app`.
4. Dans le menu, choisir **Jouer 2D** ou **Jouer 3D**, puis sélectionner un niveau.

### Commandes

| Action | 2D | 3D |
| --- | --- | --- |
| Se déplacer | WASD ou flèches | WASD |
| Sauter | Espace | Espace |
| Attaquer | J ou clic gauche | Clic gauche |
| Attaque avec dash | — | Clic droit |
| Roulade | — | Maj gauche |
| Interagir | — | E |
| Regarder autour / changer de caméra | — | Souris / V |
| Pause | Échap | Échap |

## Ouvrir le projet dans Unity

### Prérequis

- Git et Unity Hub.
- **Unity 6, version 6000.3.8f1**, indiquée dans [ProjectVersion.txt](CyberSlash3D/ProjectSettings/ProjectVersion.txt). [Télécharger cette version d’Unity](https://unity.com/releases/editor/whats-new/6000.3.8f1).
- Le module de compilation de la plateforme cible proposé par Unity Hub, si nécessaire.
- Plusieurs gigaoctets libres pour les ressources et le cache généré par Unity. Le premier import peut prendre du temps.

### Cloner et lancer une scène

```bash
git clone --branch main --single-branch https://github.com/do24h/CyberSlash.git
cd CyberSlash
```

1. Dans Unity Hub, ajouter le dossier **CyberSlash3D** à la racine du dépôt. Ce dossier contient directement `Assets`, `Packages` et `ProjectSettings`. Le dépôt contient aussi un dossier Unity imbriqué. Pour les étapes ci-dessous, ouvrir le dossier extérieur.
2. Ouvrir le projet avec Unity **6000.3.8f1** et attendre la fin de l’import des ressources et de la résolution des packages.
3. Ouvrir `Assets/Scenes/SampleScene.unity` dans l’éditeur, puis cliquer sur **Play**.
4. Pour ouvrir directement **Le Port**, charger `Assets/doha/ZONEDOHA/Scenes/SampleScenedoha.unity`, puis cliquer sur **Play**.

## Compiler une version autonome

1. Dans Unity, ouvrir **File → Build Profiles**.
2. Sélectionner **Windows** ou **macOS**, installer le module si Unity le demande, puis cliquer sur **Switch Platform** si la cible n’est pas active.
3. Vérifier la **Scene List**. La configuration de `main` active uniquement `Assets/Scenes/SampleScene.unity`. Pour compiler **Le Port seul**, ajouter sa scène et la placer en première position dans la liste active. Unity démarre sur la première scène incluse.
4. Cliquer sur **Build** ou **Build and Run** et sélectionner un dossier de sortie hors de `Assets`, par exemple `Builds/Windows`.
5. Sous Windows, ouvrir le fichier `.exe` depuis le dossier de sortie. Pour partager le build, compresser le dossier complet afin d’inclure les données et bibliothèques Unity. Sous macOS, partager le paquet `.app`.

La [release de l’équipe](https://github.com/WilkinsGBE/jeux3D/releases/tag/v1.0-build) contient le menu des deux modes. La branche `main` de ce dépôt utilise sa propre liste de scènes et ne permet pas, avec les réglages actuels, de reproduire à elle seule le build complet de la release. La [documentation Unity sur les profils de build](https://docs.unity3d.com/6000.0/Documentation/Manual/build-profiles.html) détaille la sélection des scènes et des plateformes.

## Structure et technologies

| Dossier | Contenu |
| --- | --- |
| [CyberSlash3D/Assets](CyberSlash3D/Assets) | Scènes, scripts C#, ressources graphiques et audio du projet |
| [CyberSlash3D/Packages](CyberSlash3D/Packages) | Dépendances Unity, dont URP, Input System, Cinemachine et AI Navigation |
| [CyberSlash3D/ProjectSettings](CyberSlash3D/ProjectSettings) | Version de l’éditeur, réglages du projet et liste des scènes de build |
| [captures](captures) | Captures de la version jouable |

**Équipe** — Wilkins (Le Labyrinthe), John (La Chapelle) et Doha (Le Port). Le [README d’origine](README-equipe.md) et l’historique de l’équipe sont conservés.
