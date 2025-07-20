> Correspond aux dossiers [`scripts`](https://github.com/Hexoplanete/Projet-Furet/tree/main/scripts) et [`bin`](https://github.com/Hexoplanete/Projet-Furet/tree/main/bin)

Le dossier `scripts` contient les scripts nécessaires à l'installation de l'application et à la création de l’environnement python :
- [`install.sh`](#installsh) : Permet d’installer l’application sur un post utilisateur sans que le projet ne soit cloné
- [`setup.sh`](#setupsh) : Crée l’environnement python et installe les dépendances
> Ces scripts sont conçus pour être exécutés via `sh`

Le dossier `bin` contient ficher scripts permettant de lancer l'application :
- `furet`: sous Linux
- `furet.bat`: sous Windows
> Ces scripts sont conçus pour être exécutés **sans être déplacés**.


## install.sh

Ce script permet d’installer l’application sur un poste utilisateur sans que le projet ne soit cloné.
Il est prévu pour être récupéré via curl puis exécuté directement que ce soit sous Linux dans `sh` ou sous Windows dans `Git Bash`

l’installation se déroule en 4 étapes : 

### 1. Détection de l'OS
Comme les chemins d'accès diffèrent en fonction des OS, la première étape consiste à utilise `uname -o` pour détecter l'os et paramétrer les bons chemins d'accès.
Le résultat est stocké dans la variable `$os`

### 2. Configuration
Vient ensuite une série de questions pour être sur d'utiliser les bons outils et d'aboutir à l'installation voulue :
| Usage                                    | Défaut Linux                                    | Défaut Windows                                                   | Défaut MacOS                                    | Variable shell              |
| ---------------------------------------- | ----------------------------------------------- | ---------------------------------------------------------------- | ----------------------------------------------- | --------------------------- |
| Chemin d'accès de `git`                  | `git`                                           | `git`                                                            | `git`                                           | `$git`                      |
| Chemin d’accès de `python` >=3.11 < 3.13 | `python3`                                       | `python`                                                         | `python3`                                       | `$python`                   |
| Dossier d'installation                   | `$HOME/.local/opt/furet`                        | `$LOCALAPPDATA/Programs/Furet`                                   | `$HOME/Applications/furet`                        | `$path`                     |
| Ajouter entrée sur le bureau (`Yn`)      | `$HOME/.local/share/applications/furet.desktop` | `$APPDATA/Microsoft/Windows/Start Menu/Programs/Furet/Furet.lnk` | Non supporté | `$addEntry` et `$entryPath` |

### 3. Validation
Cet étape est juste une validation par l'utilisateur avant de commencer l’installation.

### 4. Installation
Pour finir, l'installation s'exécute :
1. Clone de la dernière version dans `$path` en utilisant les `tags`
2. Invocation de [`setup.sh`](#setupsh)
3. Ajout de l'entrée sur le bureau si configuré

## setup.sh
Ce script permet de créer l’environnement python:
1. Création et activation du venv python
2. Installation de [uv](https://github.com/astral-sh/uv)
3. Installation des dépendances via `uv`

> Le chemin d'accès de python peut être passé en argument au script.