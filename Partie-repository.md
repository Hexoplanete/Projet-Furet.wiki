Base de données stockée en local, mais à déplacer sur le sharepoint à terme. Les informations sont stockées dans des fichiers CSV structurés comme suit:
Le répertoire _database_ est divisé en deux sous-dossiers : _prefectures_ et _config_. 
* _Config_ contient les listes de départements (avec leur id, nom, numéro), liste de campagnes ASPAS, liste de mots clés, nécessaires au fonctionnement de l'application, stockés dans des fichiers CSV distincts.
Il y a également un fichier _lastId.csv_ qui référence le prochain id à attribuer dans le cas où on veut ajouter une ligne à l'un des fichiers.

* _prefectures_ contient toutes les données des arrêtés. Il est organisé en sous-dossiers (un par département). Dans chacun de ces dossiers, on stocke les arrêtés regroupés par mois. Par exemple, le fichier 69_2025_02_RAA.csv contient tous les arrêtés publiés en février 2025 sur la préfecture du Rhône.

Implémentation de plusieurs fonctions dans les fichiers enfants de  _repository_

__ init __.py :
* setup() : cette fonction est appelée au démarrage de l'application. Elle va charger toutes les informations stockées dans les csv (ou les créer s'ils n'existent pas) dans des variables globales de l'application.


decrees.py:

* saveDecreesToFile(fileName) : cette fonction réécrit le fichier csv des arrêtés, donné en paramètre. Il y enregistre la liste de tous les arrêtés stockée dans l'application en tant que variable globale.

* addDecree(Decree): permet d'ajouter un nouvel arrêté dans l'application. La fonction attribue automatiquement un id grâce à updateIdFile et retrouve automatiquement le fichier adéquat pour le sauvegarder. Les modifications sont enregistrées dans la base de données.

* updateDecree(id, Decree): Actualise aussi la liste de tous les arrêtés utilisés par l'application, puis appelle la fonction saveDecreeToFile pour persister les modifications.

* updateIdFile(attribut) : récupère la prochaine valeur d'id à attribuer pour l'objet de type attribut (c'est-à-dire un Decree, un Topic ou une Campaign), renvoie cette valeur et met à jour le fichier lastId.csv en incrémentant la valeur.

* getFileName(Decree): à partir d'un arrêté, permet de construire le chemin du fichier dans lequel il est stocké.

topics.py :

* saveTopicsToFile(): cette fonction réécrit le fichier csv des mots clés. Il y enregistre la liste de tous les arrêtés stockée dans l'application en tant que variable globale.

* addTopic(Topic): permet d'ajouter un sujet (topic) à la liste de mots clés. Met à jour la liste des sujets utilisés par l'application et enregistre les modifications dans la base de données. 

* updateTopic(id, Topic): parcourt la liste des sujets de l'application pour retrouver le sujet passé en paramètre. Le sujet de la liste correspondant est mis à jour. Enfin, les modifications sont enregistrées dans la base de données.

campaign.py:

* addCampaign(Campaign): permet d'ajouter une campagne à la liste utilisée par l'application. Met à jour le fichier csv associé (base de données). 

* updateCampaign(id, Campaign): parcourt la liste des campagnes de l'application pour retrouver celle passée en paramètre. La campagne de la liste correspondante est mise à jour. Enfin, les modifications sont enregistrées dans la base de données.

* getCampaignFromTopic(Topic): pour trouver les campagnes associées à un mot clé en particulier. La fonction parcourt le fichier csv des campagnes et cherche celles qui matchent avec le topic spécifié.
