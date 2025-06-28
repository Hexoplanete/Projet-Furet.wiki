> Correspond au dossier [`src/furet/app`](https://github.com/Hexoplanete/Projet-Furet/tree/main/src/furet/app)

L'interface utilisateur permet à l'utilisateur d’interagir avec les différentes fonctionnalités de l'application, que ce soit l'import de recueil, la visualisation d'arrêtés et la vue de détail d'un arrêté.

L'interface utilise `Qt 6` via `PySide6` pour l'afficher.


## Structure du dossier app
- [`widgets`](#structure-du-dossier-widgets): contient les widgets utilisés par l'application
  - [`imports`](#dossier-imports): contient des widgets permettant [l'import de recueils](Import-de-recueils)
  - [`launcher`](#dossier-launcher): contient des widgets utilisé lors du lancement de l'application
  - [`models`](#dossier-models  ): contient des widgets permettant d'éditer des classes [modèles](Module-`models`)
  - [`settings`](#dossier-settings): contient des widgets permettant d'éditer des classes [configurations](Module-`settings`)
  - [`*.py`](#py): contient un widget générique (non spécifique à l'application)
- [`windows`](#structure-du-dossier-windows): contient les fenêtres de l'application
- `__init__.py`: contient le `main` de l'application pour ouvrir l'interface utilisateur
- `utils.py`: contient des fonctions utilitaires pour l'aide à la création de tableau d'arrêtés

Dans le dossier app se situent 2 autres dossiers permettant la création de widgets composés et la création de fenêtres de l'interface utilisateur.


## Structure du dossier `widgets`

### Fichiers `*.py`
- `decreeFilterWidget`: Widget **non générique** (donc à déplacer à l’avenir) permettant de filter des arrêtés
- `elidedLabel.py`: Widgets permettant d'afficher des labels ou liens de largeur variable
- `fileDialog.py`: Classe statique permettant d'ouvrir un filepicker
- `formWidget.py`: Widget permettant d'afficher un formulaire
- `iconWidget.py`: Widget permettant d'afficher une icône
- `multiComboBox.py`: Widget permettant de choisir une ou plusieurs options dans une liste
- `objectTableWidget.py`: Widget permettant d’afficher une liste d’objet dans un tableau
- `optionalDateEdit.py`: Widget permettant de choisir une date nulle ou non
- `sectionHeaderWidget.py`: Widget permettant de séparer les sections d'un formulaire
- `singleComboBox.py`: Widget permettant de choisir une option dans une liste
- `singlePathEdit.py`: Widget permettant de sélection un chemin de fichier 
- `urlEdit.py`: Widget permettant de modifier un URL et de l'ouvrir

### Dossier `imports`
- `finishedImportsWidget.py`: Widget contenant une liste de fichiers à importer
- `inProgressImportsWidget.py`: Widget contenant une liste d'imports en cour
- `pendingImportsWidget.py`: Widget contenant une liste d'import terminées

### Dossier `launcher`
- `updaterWidget.py`: Widget permettant de mettre à jour l'application

### Dossier `models`
- `aspasInfoEdit.py`: Widget permettant d'afficher et de modifier les données spécifiques à l'ASPAS
- `decreeEdit.py`: Widget permettant d'afficher et de modifier un arrêté
- `raaEdit.py`: Widget permettant d'afficher et de modifier un recule

### Dossier `settings`
- `appConfigEdit.py`: Widget permettant d'afficher et de modifier la configuration de l'interface
- `processingConfigEdit.py`: Widget permettant d'afficher et de modifier la configuration du stockage
- `repositoryConfigEdit.py`: Widget permettant d'afficher et de modifier la configuration du traitement

## Structure du dossier `windows`
- `aboutWindow.py`: Fenêtre permettant d'afficher les informations du logiciel
- `campaignsEditWindow.py`: Fenêtre permettant de modifier les campagnes et les sujets
- `decreeDetailsWindow.py`: Fenêtre permettant d'afficher et de modifier un arrêté
- `decreeTableWindow.py`: Fenêtre permettant de rechercher les arrêtés
- `raaDetailsWindow.py`: Fenêtre permettant d'afficher et de modifier un recueil
- `launcherWindow.py`: Fenêtre gérant le **chargement de l'application**. C'est elle qui va initialiser les autres modules à tour de rôle
- `raaImportWindow.py`: Fenêtre permettant d'import des recueils
- `settingsWindow.py`: Fenêtre permettant de modifier la configuration de l'application
- `windowManager.py`: **Module** permettant de gérer l'affichage des fenêtres (position, duplication)