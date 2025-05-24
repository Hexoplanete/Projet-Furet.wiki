Bienvenue sur le wiki dévolteur de l'application Fouille Universelle de Recueils pour Entreposage et Traitement.

## Installation

### Initialisation du projet


<details open>
  <summary>Windows</summary>

Clonez le projet, créez un environnement virtuel et installez le [`pyproject.toml`](https://github.com/Hexoplanete/Projet-Furet/tree/main/pyproject.toml) dedans :

```bash
git clone https://github.com/Hexoplanete/Projet-Furet.git
cd Projet-Furet
python3 -m venv .venv
.venv\Scripts\activate.bat
pip install uv
uv sync
```

</details>

<details>
  <summary>Linux</summary>

Clonez le projet, créez un environnement virtuel et installez le [`pyproject.toml`](https://github.com/Hexoplanete/Projet-Furet/tree/main/pyproject.toml) dedans :

```bash
git clone https://github.com/Hexoplanete/Projet-Furet.git
cd Projet-Furet
python3 -m venv .venv
source .venv/bin/activate
pip install uv
uv sync
```
</details>

### Lancement de l'application

<details open>
  <summary>Windows</summary>

Exécutez la commande suivante : 

```bash
python -m furet
```
> La commande `furet` est aussi disponible mais ne semble marcher que sous `Linux`.
</details>

<details>
  <summary>Linux</summary>

Exécutez l'un des deux commandes suivantes :

```bash
furet
python -m furet
```
</details>

## Structure du code

Le code source du projet se trouve dans le dossier [`src/furet`](https://github.com/Hexoplanete/Projet-Furet/tree/main/src/furet) le point d'entré dans le fichier [`__main__.py`](https://github.com/Hexoplanete/Projet-Furet/tree/main/src/furet/__main__.py)

Vous trouverez dans les pages suivants le fonctionnement des différentes parties de l'application, chacune dans son dossier ou fichier dédié :

- [Partie `app`](Partie-app)
- [Partie `repository`](Partie-repository)
- [Partie `processing`](Partie-processing)
- [Partie `crawler`](Partie-crawler)
- [Partie `types`](Partie-types)
- [Partie `settings`](Partie-settings)
