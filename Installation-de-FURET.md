<details open>
  <summary>Windows</summary>

## Prérequis
- git: https://github.com/git-for-windows/git/releases/download/v2.50.0.windows.1/Git-2.50.0-64-bit.exe
- Python >=3.9 <3.13: https://www.python.org/ftp/python/3.12.10/python-3.12.10-amd64.exe
 
### Prérequis pour le traitement de pdf
> Ces logiciels suivants sont nécessaires **uniquement** si vous souhaitez [importer des recueils](Import-de-recueils) dans l'application.

- Magick : https://imagemagick.org/archive/binaries/ImageMagick-7.1.1-47-Q16-HDRI-x64-dll.exe
- GhostScript : https://github.com/ArtifexSoftware/ghostpdl-downloads/releases/download/gs10051/gs10051w64.exe
- Tesseract : https://github.com/tesseract-ocr/tesseract/releases/download/5.5.0/tesseract-ocr-w64-setup-5.5.0.20241111.exe

## Installation

Exécutez la commande suivante dans `Git Bash` et répondez aux questions du script.
```bash
bash -c "$(curl https://raw.githubusercontent.com/Hexoplanete/Projet-Furet/refs/heads/main/scripts/install.bash)"
```

## Lancement

- Depuis le menu démarrer en recherchant `Furet`.
- Depuis un terminal en exécutant `%LocalAppData%/Programs/Furet/bin/furet.bat`.

</details>

<details>
  <summary>Linux</summary>

## Prérequis
```bash
apt install git python3.12
```

> Si votre distribution ne propose pas de version de python compatible, installez python 3.12 avec [pyenv](https://github.com/pyenv/pyenv) et spécifiez le chemin d'accès lors de l'installation.

### Prérequis pour le traitement de pdf
> Ces logiciels suivants sont nécessaires **uniquement** si vous souhaitez [importer des recueils](Import-de-recueils) dans l'application.

```bash
apt install imagemagick ghostscript tesseract-ocr-fra
```

## Installation

Exécutez la commande suivante et répondez aux questions du script :
```bash
bash -c "$(curl https://raw.githubusercontent.com/Hexoplanete/Projet-Furet/refs/heads/main/scripts/install.bash)"
```

## Lancement

- Depuis un lanceur d'application en recherchant `Furet`.
- Depuis un terminal en exécutant `~/.local/opt/furet/bin/furet`.

</details>

<br/>

# Installation pour le développement

<details>
  <summary>Windows</summary>

## Prérequis
- git: https://github.com/git-for-windows/git/releases/download/v2.50.0.windows.1/Git-2.50.0-64-bit.exe
- Python >=3.9 <3.13: https://www.python.org/ftp/python/3.12.10/python-3.12.10-amd64.exe
 
### Prérequis pour le traitement de pdf
- Magick : https://imagemagick.org/archive/binaries/ImageMagick-7.1.1-47-Q16-HDRI-x64-dll.exe
- GhostScript : https://github.com/ArtifexSoftware/ghostpdl-downloads/releases/download/gs10051/gs10051w64.exe
- Tesseract : https://github.com/tesseract-ocr/tesseract/releases/download/5.5.0/tesseract-ocr-w64-setup-5.5.0.20241111.exe

## Installation

Clonez le projet et exécutez `scripts/setup.bash` depuis `Git Bash` :
```bash
git clone https://github.com/Hexoplanete/Projet-Furet.git
cd Projet-Furet
scripts/setup.bash
```

## Lancement

Exécutez la commande suivante depuis l'environnement virtuel python : 
```bash
python -m furet
```
> La commande `furet` est aussi disponible mais ne semble marcher que sous Linux.

</details>

<details>
  <summary>Linux</summary>

## Prérequis
```bash
apt install git python3.12
```

> Si votre distribution ne propose pas de version de python compatible, installez python 3.12 avec [pyenv](https://github.com/pyenv/pyenv) et spécifiez le chemin d'accès lors de l’exécution de `setup.bash`:
> ```bash
> scripts/setup.bash path/to/python
> ```

### Prérequis pour le traitement de pdf
```bash
apt install imagemagick ghostscript tesseract-ocr-fra
```

## Installation

Clonez le projet et exécutez `scripts/setup.bash` depuis `bash` :
```bash
git clone https://github.com/Hexoplanete/Projet-Furet.git
cd Projet-Furet
scripts/setup.bash
```

## Lancement

Exécutez l'une des deux commandes suivantes depuis l'environnement virtuel python :
```bash
furet
python -m furet
```

</details>