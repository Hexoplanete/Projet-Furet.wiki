# DOCUMENTATION DÉVELOPPEUR INTERFACE UTILISATEUR

L'interface utilisateur permet à l'utilisateur d'intéragir avec les différentes fonctionnalités de l'application, que ce soit l'import de recueil, la visualisation d'arrêtés et la vue de détail d'un arrêtés.
L'interface utilise PySide6 pour l'afficher.


## Structure du dossier app :

**__init__.py** : contient le main de l'application pour ouvrir l'interface utilisateur.

**utils.py** : contient des fonctions utilitaires pour l'aide à la création de widgets ou pour gérer les formats des dates de l'application.

Dans le dossier app se situe 2 autres dossier permettant la création de widgets composés et la création de fenêtres de l'interface utilisateur.


## Structure du dossier widgets :

**checkableComboBox.py** : contient une classe Widget pour créer un ComboBox, où il possible de sélectionner différents choix du combobox en cochant la case associée au choix.

**decreeFilterWidget.py** : contient une classe Widget contenant tous les widget permettant à la création de tous les widgets pour tous les différents filtres pour le tableau des arrêtés

**elidedLabel.py** : contient une classe Widget pour créer un Elided Label, qui est un label qui peut se raccourcir si il est trop long (pour éviter de forcer l'aggrandissement de la fenêtre).

**filePickerWidget.py** : contient une classe Widget pour implémenter un widget de parcourt de fichiers. Ce widget est composé d'un champ éditable pour le chemin du fichier, et un bouton pour naviguer dans les dossiers pour sélectionner le fichier voulu.

**objectTableModel.py** : contient plusieurs classes qui sont utilisées par le tableau des arrêtés. Il y a une classe TableColumn pour définir les colonnes du tableau, une classe ObjectTableModel pour créer l'objet Model du tableau (utilise la classe TableColumn). Et la classe ObjectFilterProxy utilisé pour appliquer les filtres que l'utilisateur a choisit.

**selectAllComboBox.py** : contient une classe Widget ComboBox pour faire en sorte que lorsque le combobox est sélectionné, le texte entier du combobox est sélectionné.

**textSeparatorWidget.py** : contient une classe Widget permettant la création d'une barre horizontal avec un texte au centre. Il est utilisé pour faire des séparations en différentes sections avec leur titre.


## Structure du dossier windows :

**decreeDetailsWindow.py** : contient une classe Dialog qui implémente la fenêtre pour afficher tous les détails d'un arrêté que l'utilisateur a sélectionné du tableau des arrêtés. L'utilisateur pourra dans cette fenêtre modifier les information de l'arrêté qui seront enregistrées lors du clique sur le bouton "Sauvegarder et Quitter".

**decreeTableWindow.py** : contient une classe MainWindow qui implémente la fenêtre principale de l'application. Sur la fenêtre principale se situe le tableau des arrêtés, les filtres, le bouton d'import des receuils, le bouton pour accéder aux paramètres et un bouton pour accéder au wiki GitHub.

**importFileWindow.py** : contient une classe Dialog qui implémente la fenêtre pour importer les receuils dans l'application. Lorsque tous les champs sont enregistrés, le bouton pour importer le receuil devient active.

**settingsWindow.py** : contient une classe Dialog qui implément la fenêtre des paramètres pour modifier tous les paramètres configurable de l'application.