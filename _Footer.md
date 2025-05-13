# DOCUMENTATION DÉVELOPPEUR TRAITEMENT

Une fois les liens des fichiers PDF correspondant aux RAA obtenus, une phase de traitement extrait les informations utiles des RAA. Le traitement se déroule en plusieurs étapes :

1. Téléchargement du du RAA

2. Réduction de la résolution du RAA

3. Passage du RAA par un OCR

4. Découpage du RAA en arrêtés

5. Pour chaque arrêté du RAA : 
    * Extraction des thèmes pertinents
    * Si l'arrêté est à conserver (sinon, on passe à l'arrêté suivant) :
        * Extraction des caractéristiques de base
        * Stockage de l'arrêté

## Extraction des caractéristiques de base

Si le PDF de l'arrêté contient au moins un sujet d'intérêt, quelques informations de base le concernant sont extraites :
* Son titre
* Son numéro
* Le type de document

### Conversion du PDF en texte

Une liste est construite grâce au module `fitz`. Chaque élément de cette liste est le texte brut correspondant à une page de l'arrêté.

### Extraction des informations brutes

L'extraction des informations de l'arrêté se base entièrement sur les notes de bas de page trouvables dans la majorité des arrêtés. Le format de la note de bas de page est :

`Organisme concerné - XX-XXXX-XX-XX-XXXXX - Titre du document`

Ce format précis est recherché dans la page par une expression RegEx. Ensuite, grâce à des expressions RegEx, les informations suivantes sont extraites de la note de bas de page :
* **Titre du document** : souvent similaire à "Arrêté relatif à ..."
* **Numéro** : XX-XXXX-XX-XX-XXXXX
* **Type de document** : premier mot du titre, souvent similaire à "Arrêté", "Décision", "Convention", etc.

Remarque : l'extraction des informations est réalisée pour chaque page de l'arrêté, afin de maximiser les chances d'obtenir un bon résultat.

### Raffinement des informations

Le titre extrait en brut peut contenir des caractères parasites. Une substitution via RegEx permet d'éliminer les sauts de ligne et les numéros de page.

Selon les RAA, les types de document peuvent varier (arrêté préfectoral, liste, récépissé, etc.), et un même type de document peut être écrit de diverses manières ("arrêté", "arrete", "AP", etc.). Une analyse du type de document normalise celui-ci à un chiffre (par exemple, 1 pour un arrêté préfectoral).



 