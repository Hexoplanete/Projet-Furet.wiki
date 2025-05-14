L'interface utilisateur permet à l'utilisateur d’interagir avec les différentes fonctionnalités de l'application, que ce soit l'import de recueil, la visualisation d'arrêtés et la vue de détail d'un arrêté.

L'interface utilise PySide6 pour l'afficher.


## Structure du dossier app

`__init__.py` : contient le main de l'application pour ouvrir l'interface utilisateur.

`utils.py` : contient des fonctions utilitaires pour l'aide à la création de widgets ou pour gérer les formats des dates de l'application.

Dans le dossier app se situent 2 autres dossiers permettant la création de widgets composés et la création de fenêtres de l'interface utilisateur.


## Structure du dossier widgets

`checkableComboBox.py` : contient une classe Widget pour créer un ComboBox, où il est possible de sélectionner différents choix du combobox en cochant la case associée au choix.

`decreeFilterWidget.py` : contient une classe Widget contenant tous les widgets permettant la création de tous les widgets pour tous les différents filtres pour le tableau des arrêtés.

`elidedLabel.py` : contient une classe Widget pour créer un Elided Label, qui est un label qui peut se raccourcir s'il est trop long (pour éviter de forcer l’agrandissement de la fenêtre).

`filePickserWidget.py` : contient une classe Widget pour implémenter un widget de parcourt de fichiers. Ce widget est composé d'un champ éditable pour le chemin du fichier et d'un bouton pour naviguer dans les dossiers afin de sélectionner le fichier voulu.

`objectTableModel.py` : contient plusieurs classes qui sont utilisées par le tableau des arrêtés. Il y a une classe TableColumn pour définir les colonnes du tableau, une classe ObjectTableModel pour créer l'objet Model du tableau (qui utilise la classe TableColumn). Et la classe ObjectFilterProxy utilisée pour appliquer les filtres que l'utilisateur a choisis.

`selectAllComboBox.py` : contient une classe Widget ComboBox pour faire en sorte que, lorsque le combobox est sélectionné, le texte entier du combobox est sélectionné.

`textSeparatorWidget.py` : contient une classe Widget permettant la création d'une barre horizontale avec un texte au centre. Il est utilisé pour faire des séparations en différentes sections avec leur titre.


## Structure du dossier windows

`decreeDetailsWindow.py` : contient une classe Dialog qui implémente la fenêtre pour afficher tous les détails d'un arrêté que l'utilisateur a sélectionné du tableau des arrêtés. L'utilisateur pourra dans cette fenêtre modifier les informations de l'arrêté qui seront enregistrées lors du clic sur le bouton "Sauvegarder et Quitter".

`decreeTableWindow.py` : contient une classe MainWindow qui implémente la fenêtre principale de l'application. Sur la fenêtre principale se situent le tableau des arrêtés, les filtres, le bouton d'import des recueils, le bouton pour accéder aux paramètres et un bouton pour accéder au wiki GitHub.

`importFileWindow.py` : contient une classe Dialog qui implémente la fenêtre pour importer les recueils dans l'application. Lorsque tous les champs sont enregistrés, le bouton pour importer le recueil devient actif.

`settingsWindow.py` : contient une classe Dialog qui implémente la fenêtre des paramètres pour modifier tous les paramètres configurables de l'application.