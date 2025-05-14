Ce fichier permet au autres parties de stocker de manière durable des paramètres de configuration.

Ils sont sauvegardées dans le `` sous Windows ou `~/.config/Hexoplanete/FURET.ini` sous Linux.

## Ajout d'un paramètre

Tout paramètre doit être déclaré en utilisant `settings.setDefaultvalue(key, defaultValue [, type])` **avant** d'être utilisé.
Cette fonction prends trois paramètres:
- `key` : le nom du paramètre (e.g. `app.scale`)
- `defaultValue` : la valeur initiale de paramètre (e.g. `1`)
- `type` (optionnel) : le type du paramètre. Il est déterminé automatiquement à partir de `defaultValue` non spécifié (e.g. `float`)

## Récupération d'un paramètre

La valeur d'un paramètre est récupérée avec la fonction `settings.value(key)`, où `key` est le nom utilisé au dessus.

> Cette fonction return une valeur du même type que celui [sélectionné lors de l'initialisation](#ajout-dun-paramètre)

## Modification d'un paramètre

La valeur d'un paramètre est modifié avec la fonction `settings.setValue(key, value)`, où `key` est le nom utilisé au dessus et `value` sa nouvelle valeur.
 