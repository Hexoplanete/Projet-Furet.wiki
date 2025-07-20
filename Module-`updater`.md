> Correspond au dossier [`src/furet/updater`](https://github.com/Hexoplanete/Projet-Furet/tree/main/src/furet/updater)

Ce module comporte un fichier:
- [`__init__.py`](#__init__py)


## `__init__.py`

### Récupérer la version actuelle (`currentVersion`)
Permet d'obtenir le tag sur lequel est base l'application.
Renvoie `None` si dans une branche ou pas sur un tag

### Récupérer la dernière version (`latestVersion`)
Permet la dernière version disponible sur git

### Mettre à jour (`updateToVersion(version)`)
Met à jour l'application vers la version spécifiée.