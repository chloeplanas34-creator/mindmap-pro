# MindMap Pro

**Logiciel web de cartes mentales** (style XMind / Miro), au design sombre violet et bleu. Créez, personnalisez et organisez vos idées sur un canevas infini — tout est sauvegardé automatiquement dans votre navigateur.

🔗 **Site en ligne : https://chloeplanas34-creator.github.io/mindmap-pro/**

## Fonctionnalités

- **Tableau de bord** — cartes récentes avec aperçu, recherche, renommer / dupliquer / supprimer, et 7 modèles prêts à l'emploi (fiche de révision, exposé, projet, journée, entreprise, brainstorming, voyage).
- **Éditeur** — canevas infini, branches et sous-branches illimitées, édition du texte au double-clic, déplacement libre, multi-sélection, connexions qui restent attachées aux idées.
- **Personnalisation** — couleur, taille, 6 formes (arrondi, rectangle, bulle, nuage, hexagone, losange), icônes, notes, gras, couleur et épaisseur des connexions.
- **Navigation** — zoom, déplacement, recentrer, afficher toute la carte, plein écran, grille, raccourcis clavier.
- **Dispositions automatiques** — libre, radiale, arborescente, verticale, horizontale.
- **Sauvegarde** — automatique (localStorage), historique annuler / rétablir, duplication.
- **Export** — PNG, SVG, PDF et impression.
- **Mode présentation** — révélation progressive des branches avec navigation.

## Technique

Une seule page `index.html` autonome en JavaScript (sans framework), rendu via SVG + HTML, hébergée sur GitHub Pages. Seule dépendance externe : [jsPDF](https://github.com/parallax/jsPDF) pour l'export PDF.
