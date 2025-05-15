Base de données stockée en local, mais à déplacer sur le sharepoint à terme. Les informations sont stockées dans des fichiers CSV structurés comme suit:
Le répertoire _database_ est divisé en deux sous-dossiers : _prefectures_ et _config_. 
* _Config_ contient les listes de départements (avec leur id, nom, numéro), liste de campagnes ASPAS, liste de mots clés, nécessaires au fonctionnement de l'application, stockés dans des fichiers CSV distincts.
Il y a également un fichier _lastId.csv_ qui référence le prochain id à attribuer dans le cas où on veut ajouter une ligne à l'un des fichiers.

* _prefectures_ contient toutes les données des arrêtés. Il est organisé en sous-dossiers (un par département). Dans chacun de ces dossiers, on stocke les arrêtés regroupés par mois. Par exemple, le fichier 69_2025_02_RAA.csv contient tous les arrêtés publiés en février 2025 sur la préfecture du Rhône.

Implémentation de plusieurs fonctions dans les fichiers enfants de  _repository_

* setup() : cette fonction est appelée au démarrage de l'application. Elle va charger toutes les informations stockées dans les csv (ou les créer s'ils n'existent pas) dans des variables globales de l'application.

* addArreteToFile(Decree): permet d'ajouter un nouvel arrêté dans un fichier. La fonction retrouve automatiquement le fichier adéquat pour insérer la nouvelle ligne. Et attribue automatiquement un id grâce à updateIdFile.

* updateDecree(id, Decree): ouvre le bon fichier csv et remplace la ligne de l'arrêté en question par la nouvelle valeur. Actualise aussi la liste de tous les arrêtés utilisés par l'application. 

* updateIdFile(attribut) : récupère la prochaine valeur d'id à attribuer pour l'objet de type attribut (c'est-à-dire un Decree, un Topic ou une Campaign), renvoie cette valeur et met à jour le fichier lastId.csv en incrémentant la valeur.

* getFileName(Decree): à partir d'un arrêté, permet de construire le chemin du fichier dans lequel il est stocké.

* addTopic(Topic): permet d'ajouter un sujet (topic) à la liste de mots clés. Met à jour le fichier csv (base de données) et la liste des sujets utilisés par l'application. 

* addCampaign(Campaign): permet d'ajouter une campagne à la liste de mots clés. Met à jour le fichier csv (base de données) et la liste des campagnes utilisées par l'application. 

* addTopicToCampaign(Topic, Campaign): les mots clés sont associés à une ou plusieurs campagnes. Il faut pouvoir mettre à jour la liste des sujets associés à une campagne (notamment lorsqu'un nouveau sujet est ajouté). Cette fonction remplit cette tâche. Elle lit le fichier csv des campagnes, recherche la campagne passée en paramètre, et met à jour le fichier.

* getCampaignFromTopic(Topic): pour trouver les campagnes associées à un mot clé en particulier. La fonction parcourt le fichier csv des campagnes et cherche celles qui matchent avec le topic spécifié.
