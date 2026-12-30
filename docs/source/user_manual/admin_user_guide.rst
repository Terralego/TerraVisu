========================
Outil d'administration 
========================

L'outil d'administration est accessible via l’URL du visualiseur, suivie de ``/admin``.

Par exemple :

::

   https://visu.mon-instance.fr/admin


L'outil d'administration
========================

Cette documentation décrit les procédures pour l'activation et la gestion des différentes fonctionnalités de la plateforme TerraVisu.

L'outil d'administration de TerraVisu permet en quelques clics de gérer des utilisateurs, d’importer différentes sources de données géographiques, de créer et personnaliser ses cartes.

**Résumé des fonctionnalités :**

* Gérer les sources de données géographiques 
* Configurer des fonds de cartes
* Créer des visualisation privées 
* Créer des visualisation publiques 
* Créer des analyses privées 
* Créer des analyses publiques 
* Créer des scénarios interactifs
* Organiser les visualisations et analyses présentes dans l'application

Authentification
=================

Procédure d’authentification
----------------------------

Le chemin d’accès à l'outil d'administration d’une application TerraVisu est toujours constitué de l’URL du visualiseur suivis de ``/admin``.

Une fois en possession des identifiants, vous pouvez les renseigner dans la page d’authentification.

.. image :: ../_static/images/admin/admin_authentification.png

Page d'accès 
------------

Une fois connecté, vous arrivez sur le tableau de bord de l'outil d'administration de TerraVisu.

Cette page d'accueil offre une vue d'ensemble des éléments configurés dans l'application et permet d'accéder rapidement aux différentes fonctionnalités d'administration.

.. image:: ../_static/images/admin/admin_accueil.png

Menu de navigation
~~~~~~~~~~~~~~~~~~

Le menu de navigation, situé à gauche de l'écran, est organisé en trois grandes catégories :

* :guilabel:`Visualiseur` : permet de gérer les sources de données, les couches cartographiques et les vues du visualiseur.
* :guilabel:`Bibliothèques` : permet de gérer les ressources utilisées pour la configuration des cartes, notamment les icônes et les fonds de carte.
* :guilabel:`Utilisateurs` : permet de gérer les utilisateurs de l'application et les groupes d'utilisateurs.

Tableau de bord
~~~~~~~~~~~~~~~

Le tableau de bord centralise plusieurs informations permettant de suivre la configuration de l'application et l'état des données.

Il présente notamment :

* Des **indicateurs de synthèse** sur le nombre de sources de données, de couches, de vues, d'icônes, de fonds de carte, d'utilisateurs et de groupes d'utilisateurs.
* Des **raccourcis de création** permettant d'ajouter directement de nouveaux éléments à l'aide du bouton :guilabel:`+`.
* Un aperçu des **dernières couches modifiées**, permettant de retrouver rapidement les éléments sur lesquels vous avez travaillé.
* Un aperçu des **dernières sources de données modifiées**, accompagné de leur date de modification.
* Une **synthèse des statuts d'importation des sources de données**, permettant de visualiser leur répartition par statut : succès, erreur, alerte ou en attente.

Le tableau de bord constitue ainsi un point d'entrée pour
l'administration, la configuration et le suivi de votre application TerraVisu.

Module de gestion des utilisateurs
==================================

Liste des utilisateurs
----------------------

Pour afficher l’ensemble des utilisateurs cliquez sur :guilabel:`Liste des utilisateurs`. 
Vous arrivez sur une page présentant la liste de tous les utilisateurs existants.

Le module :guilabel:`Utilisateurs` de TerraVisu permet de gérer les permissions d'accès des utilisateurs et des groupes d’utilisateurs aux différents éléments du visualiseur cartographique.

.. image :: ../_static/images/admin/admin_utilisateurs.png

Vous avez la possibilité d’exporter la liste des utilisateurs au format ``CSV`` en cliquant sur le bouton :guilabel:`EXPORTER`.

Créer un nouvel utilisateur
---------------------------

Seuls les **super-utilisateurs** sont autorisés à créer de nouveaux utilisateurs. 

Pour ajouter un nouvel utilisateur cliquez sur le bouton :guilabel:`CRÉER`.
Les informations à renseigner sont à minima le ``nom``, le ``prénom``, l’``adresse mail``, le ``mot de passe``.

Si vous activez l’option :guilabel:`Super-utilisateur` l’utilisateur pourra à son tour créer de nouveaux utilisateurs.

Si vous activez l’option :guilabel:`Actif` l’utilisateur pourra se connecter dès que son compte sera créé, sinon, il devra attendre que celui ci devienne actif.

Si vous activez l’option :guilabel:`Gestionnaire des signalements` l’utilisateur recevra un mail mensuel avec le récapitulatif des signalements réalisés.

Si vous activez l’option :guilabel:`Gestionnaire des déclarations` l’utilisateur recevra un mail mensuel avec le récapitulatif des déclarations réalisées.

Vous pouvez intégrer l’utilisateur à un ou plusieurs groupes. 

Il est possible de rajouter des informations supplémentaires comme la ``fonction``, l’``organisme de rattachement`` ou encore l’``adresse``. 

Si l'utilisateur perd son mot de passe, il est possible d'en définir un nouveau.

.. image :: ../_static/images/admin/admin_utilisateurs_ajout.png

Liste des groupes d'utilisateurs
--------------------------------

Les groupes d’utilisateurs permettent de gérer des permissions à différents niveaux de l’application.

**Les permissions sont les suivantes :**

* L’administration de fonds de carte
* La gestion des sources de données 
* La gestion des couches cartographiques
* La gestion des groupes d’utilisateurs 
* La gestion des utilisateurs 

Pour afficher l’ensemble des groupes cliquez sur :guilabel:`Liste des groupes d’utilisateurs`. 
Vous arrivez sur une page présentant la liste de tous les groupes existants.

Créer un nouveau groupe d'utilisateurs
--------------------------------------

Pour ajouter un nouveau groupe cliquez sur le bouton :guilabel:`CRÉER`.

Les informations à renseigner lors de la création d’un nouveau groupe sont à minima le ``nom``, les ``utilisateurs affectés``, les ``permissions``.


.. image :: ../_static/images/admin/admin_groupe_ajout.png


Module Visualiseur
=====================

Le module :guilabel:`Visualiseur` de TerraVisu permet de gérer les données de l’application et le paramétrage de leur(s) représentation(s).

Il comporte quatre entrées :

* Les icônes
* Les sources de données
* Les couches
* Les vues

Liste des icônes
-----------------

TerraVisu permet d'utiliser des pictogrammes personnalisés pour représenter les objets d'une couche sur la carte.

La gestion des icônes est centralisée à l'échelle de l'instance : une icône importée peut ainsi être réutilisée dans plusieurs couches, sans avoir à être importée individuellement pour chacune d'elles.

Les icônes sont administrées depuis l'entrée :guilabel:`Liste des icônes`, accessible dans la section :guilabel:`VISUALISEUR` de la page d'accueil du back-office.

.. figure:: ../_static/images/admin/admin_icone.png
   :alt: Liste des icônes disponibles dans TerraVisu

Ajouter une icône personnalisée
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Il est possible d'afficher ses propres pictogrammes sur une couche. Ils pourront servir d'icônes ou de motifs sur la carte créée.

Pour ajouter une icône personnalisée, il suffit de cliquer sur le bouton :guilabel:`CRÉER`, d'importer son image (png) et de la nommer dans le champ ``Nom``. 

Liste des sources de données
----------------------------

Afin de configurer une visualisation, l’utilisateur doit créer les différentes sources de données en adéquation avec le projet si elles n’existent pas déjà. 

Pour afficher l’ensemble des sources de données cliquez sur :guilabel:`Liste des sources de données`. 

Vous arrivez sur une page présentant la liste de toutes les sources de données déclarées.

.. image :: ../_static/images/admin/admin_sources.png

.. tip::
 - Pour retrouver plus facilement une source de données dans la liste, vous avez la possibilité d’utiliser la barre de recherche ou d’ajouter un filtre pour filtrer par type de données, type de géométrie, statut ou rapport d'importation.
 - Toutes les colonnes de la liste des sources de données sont triables dans l'ordre ascendant / descendant :

  * Nom
  * Type de données
  * Type de géométrie
  * Couches associées
  * Statut
  * Dernière mise à jour

Créer une source de données
---------------------------

Pour ajouter une nouvelle source, cliquez sur le bouton :guilabel:`CRÉER`.

Les types de sources de données supportés actuellement par l’application sont :

* les fichiers **géographiques** (GeoPackage, GeoJSON, Shapefile)
* les requêtes **PostGIS** 
* les fichiers **CSV** contenant des coordonnées géographiques 
* les flux **WMTS et XYZ**

.. note::
    Une fois la source de données enregistrée, il n’est pas possible de modifier son type.

Les types de géométries supportés par l’application sont les suivants :

* ``Point``
* ``Linestring``
* ``Polygon``
* ``MultiPoint``
* ``MultiLinestring``
* ``MultiPolygon``
* ``GeometryCollection``

Lors de la déclaration de la source, il est possible d’ajouter un ou plusieurs groupes d’utilisateurs, De cette façon, seuls les utilisateurs faisant partie des groupes affectés à la source seront en mesure de visualiser les données.

.. note::
    * Le nom d’une source de données doit être unique, si ce n’est pas le cas l’enregistrement échouera.
    * Toutes les données intégrées à l’application doivent a minima posséder un champ d’identifiant unique et une géométrie.


Import de fichiers 
~~~~~~~~~~~~~~~~~~~

Une source de données peut être créée par l’import d’un fichier **géo** (GeoPackage, GeoJSON, Shapefile) ou **CSV** en déposant le fichier dans l'interface. 

Fichier géo
^^^^^^^^^^^^

Les informations à renseigner à minima, lors de la création d’une nouvelle source géo sont le ``nom``, le ``type de données``, le ``type de la géométrie`` et l’``identifiant unique``.

.. image :: ../_static/images/admin/admin_source_creation_geojson.png

.. note::
   - La taille maximale autorisée pour un fichier géographique est de 100 Mo.
   - Les fichiers GeoJSON doivent avoir le SRID 4326
   - Les fichiers **Shapefile** doivent être fournis sous la forme d’une archive zippée contenant l’ensemble des fichiers (``.shp``, ``.prj``, ``.shx``, ``.dbf``, etc).

CSV
^^^^

Pour intégrer un fichier **CSV**, il faut que celui-ci comporte des coordonnées géographiques, dans une ou deux colonnes. 

Les informations à renseigner à minima lors de la création d’une nouvelle source CSV sont le ``nom``, le ou les ``champs de coordonnées``, le ``système de coordonnées``, le ``champ de l’identifiant unique``, le ``séparateur de champ``, le ``séparateur de texte``, le ``séparateur décimal pour les coordonnées`` et le ``nombre de lignes à ignorer``.

.. image :: ../_static/images/admin/admin_source_creation_csv.png

L’ option :guilabel:`Entête à la première ligne` activée permet de conserver les entêtes de colonnes qui se trouvent à la première ligne du fichier **CSV**. 

Si l’option :guilabel:`Ignorer les colonnes à null` est activée, toutes les colonnes vides ne seront pas conservées.

Télécharger le fichier source
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

Pour les sources de données créées à partir d'un fichier (GeoJSON, Shapefile, GeoPackage ou CSV), il est possible de télécharger le fichier actuellement associé à la source.

Depuis l'onglet :guilabel:`DÉFINITION` de la source de données, cliquez sur l'icône de téléchargement située à droite du nom du fichier actuel.

Cette fonctionnalité permet notamment de récupérer le fichier pour le consulter, le modifier ou le réutiliser en dehors de TerraVisu.

.. image :: ../_static/images/admin/admin_source_telechargement.png

Import via une requête PostGIS
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Les informations à renseigner à minima lors de la création d’une nouvelle source **PostGIS** sont le ``nom``, le ``type de géométrie``, les ``paramètres de connexion à la base de données`` (hôte, port, nom bdd, nom utilisateur, mot de passe utilisateur), ``requête SQL``, ``champ de géométrie``, ``champ de l’identifiant unique``.

.. note::
    Attention à ne pas terminer la requête par un point virgule.

.. tip::
    Il est possible de définir la fréquence de mise à jour automatique de la source (toutes les heures, quotidiennement…). La requête peut ainsi être exécutée régulièrement afin de mettre à jour les données avec le contenu de la base.

.. image :: ../_static/images/admin/admin_source_creation_postgis.png

.. note::
    Si une source de données dont la fréquence de mise à jour a été paramétrée sur ``Quotidienne``, le déclenchement de la synchronisation ne se fera pas exactement 24h après. 

    L’heure d’exécution se fera 24h+25mn (redémarrage de l’outil qui regarde toutes les 25 mn s’il y a des changements) + date de fin de la dernière mise à jour. 

    Il peut donc y avoir un delta de 24h et 25mn au minimum entre chaque mise à jour de source de données. 

    Ce delta peut se rajouter d'autant plus s'il y a des mise à jour manuelles.

.. list-table:: Géométries invalides
   :header-rows: 1

   * - Géométries invalides
   * - Seules des géométries valides peuvent être importées dans l’application TerraVisu. 
   * - Avec PostGis, il est possible de corriger des géométries invalides avec les fonctions suivantes :
         * `ST_MakeValid(geom)`
         * `ST_Buffer(geom, 0)`
         * `ST_SimplifyPreserveTopology(geom, tolerance)`

.. _sources-wmts-xyz:

Import via un flux WMTS ou XYZ
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Une source de données peut être créée à partir d'un flux cartographique raster diffusé sous forme de tuiles.

TerraVisu prend en charge deux types de flux :

* **WMTS (Web Map Tile Service)** : service standardisé de diffusion de tuiles cartographiques.
* **XYZ** : service de diffusion de tuiles identifiées par leur niveau de zoom et leurs coordonnées.

L'URL renseignée doit permettre d'accéder directement aux
tuiles et comporter les variables suivantes :

* ``{z}`` : niveau de zoom ;
* ``{x}`` : colonne de la tuile ;
* ``{y}`` : ligne de la tuile.

Exemple d'URL XYZ :

.. code-block:: text

   https://tile.openstreetmap.org/{z}/{x}/{y}.png

Exemple d'URL WMTS :

.. code-block:: text

   https://data.geopf.fr/wmts?SERVICE=WMTS&VERSION=1.0.0&REQUEST=GetTile&LAYER=ORTHOIMAGERY.ORTHOPHOTOS&STYLE=normal&FORMAT=image/jpeg&TILEMATRIXSET=PM&TILEMATRIX={z}&TILECOL={x}&TILEROW={y}

Pour les services WMTS, l'URL doit correspondre à une requête
de type ``GetTile`` et non à une requête ``GetCapabilities``.

Contrairement aux sources de données créées à partir de fichiers
ou de requêtes PostGIS, ces flux cartographiques ne nécessitent
pas d'actualisation de la source dans TerraVisu.

.. warning::

   Les flux WMS (Web Map Service) ne sont pas pris en charge
   par TerraVisu.

   Si une donnée est uniquement diffusée via un service WMS,
   il est nécessaire de disposer d'un service de diffusion
   équivalent en WMTS ou XYZ pour pouvoir l'intégrer.

.. image :: ../_static/images/admin/admin_source_creation_wmts.png

Enregistrer une source de données
---------------------------------

Au moment de l’enregistrement de la source, les champs attributaires sont automatiquement déterminés et renseignés et quatres onglets sont créés :

* :guilabel:`DÉFINITION` contient les informations principales de la source
* :guilabel:`DONNÉES` contient la liste de tous les champs attributaires 
* :guilabel:`RAPPORT D’IMPORTATION` permet de remonter des informations concernant l'importation des données suite à l'actualisation
* :guilabel:`INFORMATIONS GÉNÉRALES` affiche plusieurs informations utiles sur la source de données

Actualisation de la source de données
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Une fois créée, la source de données doit être actualisée afin d'importer les données dans la base PostGIS du projet.

Statuts d'actualisation
^^^^^^^^^^^^^^^^^^^^^^^

Il existe cinq types de statuts relatifs à l'actualisation des sources :

* ``A synchroniser`` : le statut de la source nouvellement créé, cela signifie que la source a besoin d’être actualisée pour être utilisée. Cliquez d’abord sur la source pour éditer son statut, puis sur :guilabel:`ACTUALISER LES DONNÉES`. Une fois revenu à la liste des source, vous pourrez constater que le statut est devenu ``En cours`` ou ``Terminé``.  
* ``En cours`` : la source de données est en cours d'actualisation. 
* ``En attente`` : les sources mises en attente et traitées dans l'ordre de demande d'actualisation. 
* ``Terminé`` : la source de données a bien été créé et vient d’être actualisée. 
* ``Inutile`` : ce statut ne concerne que les sources **WMTS** car celles ci n'ont pas besoin d'être raffraichies.

.. image :: ../_static/images/admin/admin_source_listesource_status.png

.. note::
    - Lors de la mise à jour d'une source, dans la page d'édition, le bouton :guilabel:`ACTUALISER LES DONNÉES` est grisé pour éviter de relancer la synchronisation plusieurs fois. 
    - Il est néanmoins possible de forcer la réactualisation d'une source de données en cliquant sur le bouton grisé. 

Onglet DÉFINITION
~~~~~~~~~~~~~~~~~~

Cet onglet comporte les mêmes informations que celles renseignées lors de la création de la source de données.

Onglet DONNÉES
~~~~~~~~~~~~~~~~~~

Cet onglet présente plusieurs intérêts :

- Renommer le nom du champ (sera utilisé dans les couches)
- Changer le type de champ (integer, float, string, etc.)
- Afficher un extrait des valeurs du champ

Onglet RAPPORT D'IMPORTATION
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Au survol sur la vignette du statut d'une source, une infobulle apparait avec les informations du rapport d'importation.

.. image:: ../_static/images/admin/admin_source_statut_encours.png
    :width: 49 %
.. image:: ../_static/images/admin/admin_source_statut_termine.png
    :width: 49 %

Il suffit de cliquer sur la vignette du statut pour être redirigé vers l'onglet :guilabel:`RAPPORT D’IMPORTATION`.

Lors de l'actualisation d'une source de données, il est également possible de suivre la progression de l'importation.

Une barre de progression indique le nombre d'entités indexées par rapport au nombre total d'entités à indexer, ainsi que le pourcentage d'avancement de l'importation.

.. image:: ../_static/images/admin/admin_source_import_progression.png

Il existe trois types de statuts relatifs au rapport d'importation des sources :

* ``Succès`` : les données ont toutes correctement été importées au moment de l'actualisation
* ``Erreur`` : aucune donnée n'a pu être importée au moment de l'actualisation (exemple : aucune donnée)
* ``Alerte`` : importation partielle des données car l'actualisation a rencontré une erreur (exemple : géométries invalides, mauvais typage de colonne)

Le rapport d'importation comporte plusieurs informations utiles comme :

* ``Statut``
* ``Commencée à``
* ``Finie à``
* ``Rapport global``
* ``Nombre total de lignes traitées``

  * ``Erreurs``
  * ``Nombre de lignes ajoutées``
  * ``Nombre de lignes modifiées``
  * ``Nombre de lignes supprimées``

.. image :: ../_static/images/admin/admin_source_rapportimportation_alert.png

Onglet INFORMATIONS GÉNÉRALES
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
Cet onglet donne des informations utiles sur :

- La date de création de la source de donnée (*automatique*)
- La date de modification de la source de données (*automatique*)
- La description (à renseigner dans l'onglet :guilabel:`DÉFINITION`)
- Les crédits (à renseigner dans l'onglet :guilabel:`DÉFINITION`)
- L'auteur de la source de données (*automatique à partir du nom de l'utilisateur à l'origine de la source*)

.. image :: ../_static/images/admin/admin_source_infosgenerales.png

Modifier une source de données
------------------------------

L’onglet :guilabel:`DONNÉES` contient l’ensemble des champs attributaires de la source. 

L’outil détecte automatiquement les types de chaque champ mais il peut arriver qu’il soit mal reconnu. Dans ce cas là, il est possible de le modifier dans la liste du type de chaque champ.

Les types gérés par l’application sont les suivants :

* ``String``
* ``Integer``
* ``Float``
* ``Boolean``
* ``Undefined``
* ``Date``

.. note::
    Lorsqu’un champ est de type ``Undefined``, cela signifie que l’outil n’a pas réussit à l’identifier. A ce moment là il faut lui assigner le bon type dans la liste déroulante.

Un extrait des valeurs pour chaque champ est fournit afin d’avoir un aperçu des données.

Le libellé de chaque champ est modifiable de façon à le rendre plus lisible qu’une variable brut. Celui-ci sera utilisé lors de la `configuration des couches <https://terravisu.readthedocs.io/en/latest/user_manual/admin_user_guide.html#creer-une-couche>`_.

.. image :: ../_static/images/admin/admin_source_modification.png

Dupliquer une source de données
-------------------------------

Cela peut être particulièrement intéressant pour les sources **PostGIS** qui possèdent les mêmes paramètres de connexion à la base de données. 

Si la duplication est réalisée sur une source **GeoPackage**/**GeoJSON**/**Shapefile**/**CSV**, il est nécessaire de réimporter le fichier de données.

Pour dupliquer une source de données cliquez sur le bouton :guilabel:`+` depuis la liste des sources.

.. note::
    Assurez vous de renommer la source car le nom d'une source de données doit être unique.

Supprimer une source de données
-------------------------------

Pouvoir supprimer une source de données nécessite de s’assurer qu’elle n’est pas utilisée par aucune couche. Si ce n’est pas le cas, la suppression ne pourra pas être effectuée.

Pour supprimer une source, vous avez deux façons de procéder :

* depuis la liste, cliquez sur la couche et en bas de la page cliquez sur le bouton :guilabel:`SUPPRIMER`.
* dans la liste, cochez la source et cliquez sur le bouton :guilabel:`SUPPRIMER`.

.. note::
    Toute suppression est définitive.

Liste des couches
-----------------

Une fois les sources de données déclarées, l’utilisateur peut créer les couches qui en découlent. 

Pour afficher l’ensemble des couches cliquez sur :guilabel:`Liste des couches`. 

.. image :: ../_static/images/admin/admin_couche_liste.png

.. tip::
  - Pour retrouver plus facilement une couche dans la liste, vous avez la possibilité d’utiliser la barre de recherche ou d’ajouter un filtre pour filtrer par source de données, vue, affichée par défaut(oui/non), table attributaire affichée(oui/non), fenêtre au survol(oui/non), mini-fiche (oui/non).
  - Toutes les colonnes de la liste des sources de données sont triables dans l'ordre ascendant / descendant :

    * Nom
    * Vue
    * Source des données
    * Affichée par défaut

Créer une couche
----------------

La configuration des couches permet de personnaliser de manière très approfondie les possibilités d’interaction au sein d’une couche :

* La fonction de recherche
* La description associée
* La représentation cartographique
* La légende associée aux styles cartographiques affichés
* L’affichage de popups associés aux données
* L’affichage de fiches informatives associés aux données
* La gestion d’outils de filtrage des données
* La gestion de la table attributaire
* La gestion d’un outil de synthèse
* L'affichage de contenus provenant d'applications externes
      
Pour créer une nouvelle couche, cliquez sur le bouton :guilabel:`CRÉER`.

Une page s’ouvre avec différents onglets à renseigner.

Onglet DÉFINITION
~~~~~~~~~~~~~~~~~~~

Les informations à renseigner à minima lors de la définition de la couche sont le ``nom`` et la ``source de données``.

A la différence des sources qui doivent avoir des noms uniques, il est possible d’avoir plusieurs couches avec le même nom.

Il faut ensuite sélectionner une source de données dans la liste. Chaque couche est associée à une source de données.
Il est possible d'en filtrer le contenu en ajoutant une condition de sélection des données à partir de la liste des champs disponibles fournie (voir ci-dessous).

Le :guilabel:`Champ principal` permet d’activer la fonction de recherche dans le visualiseur qui retournera les résultats en fonction de ce champ. 

Si l’option :guilabel:`Affichée par défaut` est activée, la couche sera activée dès l'ouverture de la vue à laquelle elle est associée dans le visualiseur cartographique.

Enfin, la partie :guilabel:`Description` permet d'ajouter du contenu informatif (textes, images, etc) sur cette couche. Ce texte peut être mis à disposition de l'utilisateur dans les vues classiques et de storytelling.

A ce stade, il est possible d’enregistrer la couche telle quelle et de l’afficher dans le visualiseur cartographique. Une représentation par défaut est appliquée à la couche, ce qui permet de la visualiser.

.. image :: ../_static/images/admin/admin_couche_definition.png

Filtrage de source
^^^^^^^^^^^^^^^^^^^

L’intérêt principal du filtrage de source est qu’il permet de créer de multiple couches à partir de la même source de données. 

Le langage de filtrage, :guilabel:`Pivot QL`, est très proche du `SQL <https://fr.wikipedia.org/wiki/Structured_Query_Language>`_ et une aide 🛈 permet d’obtenir des exemples avec des cas de figures parlants. 

Pour aider à l’écriture de la requête de filtrage, il peut être intéressant de consulter la liste des champs disponibles afin de ne pas faire d’erreur de nommage. 

.. image :: ../_static/images/admin/admin_couche_definition_filtrage1.png

Pour finir, si la requête est syntaxiquement incorrecte ou qu’un nom de champ est mal orthographié alors un  message d’erreur vient avertir l’utilisateur.

Le nombre d’éléments retournés par le filtre est une aide précieuse pour savoir si la requête est bonne.

.. image :: ../_static/images/admin/admin_couche_definition_filtrage2.png

Le filtre appliqué à la source de données dans la couche est immédiatement répercuté dans la fenêtre de filtre côté interface du visualiseur cartographique. 

Métadonnées
^^^^^^^^^^^^^^

Il est possible de renseigner un texte descriptif lié à une couche.  
Ce texte sera affiché dans les outils de la couche (icône ``i``).  

Il peut servir à préciser la méthodologie utilisée, la provenance des données, leur millésime, le fournisseur, le créateur, etc.  

L’éditeur de texte enrichi permet :  

- de mettre en forme du texte (gras, italique, souligné, barré) ;
- de créer des listes à puces ou numérotées ;
- d’insérer un lien hypertexte.  

Pour ajouter un média (image, vidéo), il est nécessaire de basculer sur l’éditeur **HTML**.

.. image :: ../_static/images/admin/admin_couche_definition_metadonnees.png

.. note::
   Ne pas oublier d'activer l'option "Activer la description dans l'arbre des couches"


Onglet STYLE
~~~~~~~~~~~~~

La conception du style permet de donner du sens à une carte en transmettant une information qui doit être la plus efficace et compréhensible possible.

Parmi les nombreux styles que l’on peut réaliser, voici les plus courants :

* Des **styles simples** sans analyse : polygones, lignes, points.

* Des **analyses paramétrées** permettant de représenter une variable en particulier :

  * Cartes choroplèthes (analyse discrète)
  * Carte thématiques (catégorisation)
  * Points avec cercles proportionnels (analyse continue)
  * Point avec iconographie (catégorisation)
  * Affichage de texte
  
* Des **analyses bivariées** permettant de représenter deux variables en même temps en faisant varier deux caractéristiques du style de la même représentation géographique.

* Des représentations mettant en jeux plusieurs couches (polygone + centroide par exemple) du type couche principale + couche de décoration.

* Des représentations différentes en fonction du niveau de zoom.

Il existe deux modes possibles pour la conception du style : le mode avec assistant de style et le mode sans. Par défaut, le mode avec assistant est activé.

Dans ce manuel d’utilisation, nous nous concentrons principalement sur le mode avec assistant car celui ci s’adresse à un profil d’utilisateur non développeur.

Style simple
^^^^^^^^^^^^^

L’application identifie automatiquement le type de représentation possible en fonction de la géométrie de la source de données utilisée. Ainsi, au moment de la conception, un style simple par défaut est proposé à l’utilisateur.
Il est possible de modifier les couleurs par défaut en cliquant sur le carré coloré. Un sélecteur de couleur apparaît et vous permet d’en choisir une dans la palette chromatique ou de renseigner le code couleur en ``HTML`` ou ``RGBA``.

Pour renseigner une valeur numérique (exemple le ``Diamètre`` pour une représentation ``Cercle``), il suffit de cliquer sur la zone concernée et d’inscrire une valeur.

.. image :: ../_static/images/admin/admin_couche_style.png

Les curseur de la plage de visibilité permettent de définir des niveaux de zoom d’apparition/disparition d’un style sur la carte (exemple : on affiche des zones du zoom 0 jusqu’au zoom 13 et à partir du zoom 13 on affiche des icônes).

Pour utiliser une icône existante dans un style simple, sélectionnez la représentation ``Icône`` et choisissez l'image que vous avez enregistré dans `la liste des icônes <https://terravisu.readthedocs.io/en/latest/user_manual/admin_user_guide.html#liste-des-icones>`_.


Style avec icône
^^^^^^^^^^^^^^^^^

Utiliser une icône dans une couche
""""""""""""""""""""""""""""""""""""

Le choix des icônes utilisées pour représenter les objets d'une couche s'effectue désormais depuis l'onglet :guilabel:`STYLE de la couche`.

Il est possible d'utiliser :

* une icône issue de la bibliothèque Temaki 
* une icône personnalisée importée au niveau de l'instance

Utiliser une icône personnalisée
**********************************

Pour utiliser une icône personnalisée dans le style d'une couche, ouvrez le menu déroulant :guilabel:`Valeur du bloc`` :guilabel:`ICÔNE`, puis sélectionnez l'icône souhaitée parmi celles préalablement importées au niveau de l'instance.

.. figure:: ../_static/images/admin/admin_couche_style_icone2.png
   :alt: Sélection d'une icône personnalisée dans le style d'une couche

Utiliser une icône Temaki
**********************************

TerraVisu intègre également la bibliothèque libre d'icônes **Temaki**, qui propose de nombreux pictogrammes adaptés notamment à la représentation d'équipements, de services, de transports ou de points d'intérêt.

Pour utiliser une icône Temaki, cliquez sur le sélecteur d'icône du bloc :guilabel:`ICÔNE` afin d'ouvrir la bibliothèque.

Sélectionnez ensuite le pictogramme souhaité dans la bibliothèque.

.. figure:: ../_static/images/admin/admin_couche_style_icone1.png
   :alt: Sélection d'une icône Temaki dans le style d'une couche

Pour retirer une icône Temaki déjà sélectionnée, cliquez sur :guilabel:`SUPPRIMER`.

.. figure:: ../_static/images/admin/admin_couche_style_icone3.png
   :alt: Sélection d'une icône Temaki dans le style d'une couche


L'ensemble des pictogrammes proposés par Temaki peut être consulté sur `le site officiel de Temaki <https://rapideditor.github.io/temaki/docs/>`_.

.. note::

  La bibliothèque d'icônes disponible dans TerraVisu pourra être enrichie avec de nouvelles sources de pictogrammes dans les prochaines versions.

Catégoriser les objets avec des icônes
""""""""""""""""""""""""""""""""""""""""

Les icônes peuvent également être utilisées dans les règles de catégorisation d'une couche.

Il est ainsi possible d'associer des pictogrammes différents aux objets selon la valeur d'un de leurs attributs. Une même couche peut, par exemple, afficher une icône différente pour chaque catégorie d'équipement ou de point d'intérêt.

Cette fonctionnalité permet de combiner la catégorisation des données avec les icônes disponibles dans la bibliothèque ou importées au niveau de l'instance.

.. figure:: ../_static/images/admin/admin_couche_style_icone4.png
   :alt: Catégorisation avec des icônes

Style avec motif
^^^^^^^^^^^^^^^^^

Il est possible d’utiliser des motifs au lieu des couleurs pour remplir un polygone.

    1. Création d’un motif
       La première étape est d'ajouter le motif en tant qu'icône dans `la liste des icônes <https://terravisu.readthedocs.io/en/latest/user_manual/admin_user_guide.html#liste-des-icones>`_.
       Pour cela, il est nécessaire d’importer une image servant de base au motif (le motif est idéalement blanc et de taille 28 x 28 pixels). L’import d’image se fait via le bouton :guilabel:`UPLOAD`. 
       Il est ensuite possible de colorer l’image précédemment importée dans l’application. Le bouton :guilabel:`COMPOSE` permet ce choix de couleur à appliquer sur le motif.
 
    2. Utilisation d’un motif
       Actuellement les motifs ne sont pas gérés par l’assistant de style.
       Il est nécessaire de désactiver l’assistant pour utiliser les motifs via du code ``Mapbox``.

      Exemple :

.. code-block:: json

        {
          "type": "fill",
          "paint": {
            "fill-pattern": "hachures-bleu"
          },
          "maxzoom": 24,
          "minzoom": 0
        }


Style avec une analyse
^^^^^^^^^^^^^^^^^^^^^^^

* Choix du **type de représentation**

  * Polygone
  * Ligne
  * Extrusion (3D)
  * Cercle
  * Icône
  * Texte
  * Diagrammes circulaires

* Choix du de la **caractéristique à faire varier**

  * Couleur fond
  * Couleur contour
  * Diamètre
  * Épaisseur
  * Couleur texte
  * Taille texte
  * etc.
  
* Choix de la **variable à représenter**

* Choix du **type d’analyse**

  * Si la variable est un nombre (type Float/Integer)
  
    * Discrétisation (méthodes Jenks, Quantiles, Intervalles égaux)
    * Interpolation
    * Catégorisation
    * Diagrammes circulaires
    
  * Si la variable est un texte (type String)
  
    * Catégorisation

Afin de ne pas égarer l’utilisateur dans les nombreux choix du **type de représentation**, ce dernier sera restreint en fonction du type géométrique de la source de données utilisée par la couche. Par exemple, à une source de type ``Polygon`` sera proposé uniquement les types de représentation ``Polygone``, ``Ligne``, ``Extrusion``.

Le choix de la **caractéristique** à faire varier découlera automatiquement du type de représentation choisi précédemment. Par exemple, pour une **représentation** ``Polygone``, les caractéristiques à faire varier seront ``Couleur du polygone`` et ``Couleur du contour``. 

Il est à noter que **toutes les caractéristiques ne sont pas variables** car n’apportant pas d’intérêt : par exemple l’épaisseur du contour de la représentation Cercle n’est pas variable, uniquement fixe.

Le choix de la **variable à représenter** se fait à l’aide d’une liste déroulante. La variable se présente ainsi : le label (éditable), le nom de la variable, le type. Le **type de la variable choisie** (``String``, ``Integer``, ``Float``..) **conditionne les possibilités du type d’analyse**.

Le choix du type d’analyse constitue la dernière étape. Le **type d’analyse Interpolation** n’est disponible que pour faire varier les caractéristiques ``Diamètre`` ou``Épaisseur``, c’est à dire une taille.

Lors de la conception d’un style avec une analyse, il est possible d’activer l’option :guilabel:`Générer la légende associée` pour que la légende soit exactement conforme au style représenté.

.. image :: ../_static/images/admin/admin_couche_style_assistant.png

Analyser la distribution des données
""""""""""""""""""""""""""""""""""""

Lors de la création d'un style basé sur la **discrétisation d'un champ numérique**, TerraVisu fournit plusieurs informations statistiques permettant de mieux comprendre la répartition des valeurs et d'adapter le découpage en classes.

Cette visualisation, inspirée de `Magrit <https://magrit.cnrs.fr/>`_, permet notamment d'identifier rapidement une distribution déséquilibrée, la présence de valeurs extrêmes ou une forte concentration des données sur certaines plages de valeurs.

.. image :: ../_static/images/admin/admin_couche_style_distributiondonnees.png

Plusieurs informations sont disponibles pour analyser les données :

* **Résumé statistique** : présente les principaux indicateurs du champ sélectionné : nombre de valeurs, minimum, maximum, moyenne, médiane et écart-type.
* **Distribution des données** : représente graphiquement la répartition des valeurs du champ. Les lignes correspondant à la moyenne, à la médiane et à l'écart-type sont affichées par défaut afin de faciliter l'interprétation de la distribution.
* **Distribution par classe** : représente la répartition des données selon la méthode de discrétisation et le nombre de classes sélectionnés. Les bornes de chaque classe ainsi que le nombre d'entités qu'elle contient sont affichés afin de visualiser immédiatement le résultat de la discrétisation.

Ces représentations sont automatiquement mises à jour en fonction des paramètres choisis, notamment :

* la **méthode de discrétisation** (Jenks, quantiles, intervalles égaux, etc.) ;
* le **nombre de classes** ;
* la **palette de couleurs** (séquentielle, divergente ou personnalisée).

Réutiliser une palette de couleurs
*************************************

Il est également possible de **copier la configuration des couleurs d'une palette et de ses classes**, puis de l'importer dans la discrétisation d'une autre couche.

Cette fonctionnalité permet de réutiliser facilement une même représentation colorimétrique et d'harmoniser les styles entre plusieurs couches.

Exemples de styles Mapbox avancés
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

**Catégorisation**


* Fallback value (valeur par défaut)

.. code-block:: json

    {
     "type": "fill",
     "paint": {
      "fill-color": [
        "case",
        [
          "has",
          "nb_log_ind_pour_mille"
        ],
        [
          "step",
          [
            "get",
            "nb_log_ind_pour_mille"
          ],
          "#fde725",
          0.1,
          "#5dc963",
          1.1,
          "#21908d",
          3.1,
          "#3b528b",
          7.1,
          "#440154",
          15.1,
          "#CCC"
        ],
        "#CCC"
      ],
      "fill-outline-color": "#a7c2e8"
    },
    "maxzoom": 24,
    "minzoom": 0
    }

* Variation simple (icones en fonction d'un champ) + étiquettes en fonction d'un champ 

.. code-block:: json

    {
      "type": "symbol",
      "paint": {
        "text-color": "hsl(352, 100%, 15%)"
      },
      "layout": {
        "icon-size": 1,
        "text-font": [
          "Arial Unicode MS Bold"
        ],
        "text-size": 8,
        "icon-image": [
          "match",
          [
            "get",
            "cep_nature"
          ],
          "ESU",
          "point-vert",
          "ESO",
          "point-noir",
          "EMI",
          "point-marron",
          ""
        ],
        "text-field": "{cep_nom}",
        "text-radial-offset": 2,
        "text-variable-anchor": [
          "top",
          "bottom",
          "left",
          "right"
        ]
      },
      "maxzoom": 24,
      "minzoom": 0
    }

* Variation simple (couleur des points en fonction d'un champ) + clusters colorés en fonction du nombre de points

.. code-block:: json

    {
      "type": "circle",
      "paint": {
        "circle-color": [
          "case",
          [
            "has",
            "secteuractivite"
          ],
          [
            "match",
            [
              "get",
              "secteuractivite"
            ],
            "Alimentaire",
            "hsla(210, 50%, 40%, 0.8)",
            "Automobiles, motos",
            "hsla(0, 0%, 80%, 0.8)",
            "Hôtels, cafés, restaurants",
            "hsla(180, 50%, 60%, 0.8)",
            "Culture, loisirs",
            "hsla(180, 50%, 40%, 0.8)",
            "Divers",
            "hsla(0, 20%, 50%, 0.8)",
            "Équipement de la maison",
            "hsla(60, 50%, 60%, 0.8)",
            "Équipement de la personne",
            "hsla(300, 33%, 30%, 0.8)",
            "Grand magasin",
            "#c7843d",
            "Hygiène, santé, beauté",
            "hsla(300, 33%, 70%, 0.8)",
            "Services à la personne",
            "hsla(0, 100%, 90%, 0.8)",
            "Services à vitrine",
            "hsla(30, 100%, 60%, 0.8)",
            "#CCC"
          ],
          "#CCC"
        ],
        "circle-radius": 7,
        "circle-stroke-color": "hsl(0, 0%, 95%)",
        "circle-stroke-width": 1
      },
      "cluster": {
        "font": {
          "color": "#ffffff"
        },
        "sizes": [
          5,
          10,
          15,
          20,
          22,
          25
        ],
        "steps": [
          2,
          5,
          10,
          50,
          80
        ],
        "border": 4,
        "colors": [
          "#b8e295",
          "#8dcf82",
          "#64bc6e",
          "#3ba859",
          "#1c8a47",
          "#006837"
        ],
        "radius": 50
      },
      "maxzoom": 24,
      "minzoom": 0
    }

* Variation double : couleur des lignes en fonction d'un champ + taille des lignes en fonction en fonction d'un champ

.. code-block:: json

    {
      "type": "line",
      "paint": {
        "line-color": [
          "match",
          [
            "get",
            "class_adm"
          ],
          "Autoroute",
          "#bb1e2a",
          "Départementale",
          "#487b00",
          "Nationale",
          "#487bb6",
          "#000000"
        ],
        "line-width": [
          "match",
          [
            "get",
            "class_adm"
          ],
          "Autoroute",
          3,
          "Départementale",
          2,
          "Nationale",
          1,
          0
        ]
      },
      "maxzoom": 24,
      "minzoom": 9
    }

* Variation simple (couleur du polygone en fonction d'un champ) + ordre d'affichage des géométries en fonction d'un champ

.. code-block:: json

    {
      "type": "fill",
      "paint": {
        "fill-color": [
          "match",
          [
            "get",
            "buffer"
          ],
          "1000",
          "#e47e1c",
          "250",
          "#e41a1c",
          "#000000"
        ],
        "fill-outline-color": "transparent"
      },
      "layout": {
        "fill-sort-key": [
          "case",
          [
            "==",
            [
              "get",
              "buffer"
            ],
            "1000"
          ],
          0,
          [
            "==",
            [
              "get",
              "buffer"
            ],
            "250"
          ],
          1,
          0
        ]
      },
      "maxzoom": 24,
      "minzoom": 0
    }

**Filtres**


* Filtre simple (une condition)

.. code-block:: json

    {
      "type": "fill",
      "paint": {
        "fill-color": "hsl(140, 92%, 24%)",
        "fill-outline-color": "hsl(0, 0%, 100%)"
      },
      "filter": [    
        "==",
        "nouvelle_culture",
        "Oui"
      ],
      "maxzoom": 24,
      "minzoom": 0
    }

* Filtre "et" (les conditions se cumulent)

.. code-block:: json

    {
      "type": "fill",
      "paint": {
        "fill-color": "hsl(140, 92%, 24%)",
        "fill-outline-color": "hsl(0, 0%, 100%)"
      },
      "filter": [
        "all",
        [
          "==",
          "nouvelle_culture",
          "Oui"
        ],
        [
          ">=",
          "evol_2021_surf",
          "0"
        ]
      ],
      "maxzoom": 24,
      "minzoom": 0
    }

Ajouter un style secondaire
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

Une couche peut utiliser plusieurs styles. Le style principal utilise les données de la source utilisée par la couche, en revanche, le style secondaire peut faire appel à une source de données différente. 

Le style secondaire doit être vu comme un élément de décoration sur la carte. De cette manière, aucune interaction ne sera possible avec les données du style secondaire (info-bulle, mini-fiche, filtre, etc.)

**Exemple concret** : Dans le cas d’une carte des communes, il pourra être intéressant de rajouter les étiquettes des noms au centre des communes. Pour se faire, on aura besoin de créer un style secondaire faisant appel à la source de données des centroides des communes pour pouvoir ajouter les étiquettes.

.. image :: ../_static/images/admin/admin_couche_style_secondaire.png

Style sans assistant
^^^^^^^^^^^^^^^^^^^^^

Il est possible d’aller plus loin dans la conception d’un style en désactivant le mode assistant. Ce mode s’adresse à des utilisateurs développeurs car il faut rédiger le code en ``JSON``, en suivant la spécification `Mapbox <https://docs.mapbox.com/mapbox-gl-js/style-spec/>`_.

.. image :: ../_static/images/admin/admin_couche_style_sansassistant.png


Onglet LÉGENDES
~~~~~~~~~~~~~~~~

La légende est un des éléments essentiels de la carte. Elle doit être claire, facilement compréhensible et doit s’adapter aux éléments affichés sur la carte. 

Voici les typologies de légende :

* Légende avec carrés pour représenter des polygones
* Légende avec cercles pour représenter des points
* Légende avec lignes pour représenter les lignes
* Légende avec icônes pour représenter les pictogrammes ou motifs

On peut faire varier :

* La couleur de fond pour les carrés et le cercles
* La couleur de la ligne pour les carrés, les cercles et les lignes
* La taille pour les carrés et les cercles
* L’épaisseur de ligne pour les carrés, les cercles et les lignes

.. image :: ../_static/images/admin/admin_couche_legende.png

Si elle est générée depuis l’onglet :guilabel:`STYLE`, alors elle se met en lien automatiquement avec le style de la couche et prend en compte la typologie de géométrie affichée.

Il n’est pas possible de modifier une légende qui a été générée. Seuls le titre et le pied de légende sont éditables.

Si la légende générée ne vous convient pas, il faut désactiver l’option :guilabel:`Générer la légende associée` dans l’onglet :guilabel:`STYLE` pour la caractéristique concernée (exemple ``Couleur du polygone``). De cette façon, vous pourrez créer manuellement la légende souhaitée.

.. image :: ../_static/images/admin/admin_couche_legendegeneree.png

Onglet FENÊTRE AU SURVOL
~~~~~~~~~~~~~~~~~~~~~~~~~

La fenêtre au survol ou info-bulle est un message contextuel apparaissant en surimpression au survol de la souris sur les éléments de la couche. Le contenu du message s’adapte dynamiquement en fonction de l’objet survolé. 
Celle-ci n’est pas active par défaut.

.. image :: ../_static/images/admin/admin_couche_pophover.png

Une fois activée, la configuration de la fenêtre est facilitée grâce à un assistant qui permet d’ajouter les éléments de contenus et de définir une plage de zoom.

Si le champ principal a été définit dans l’onglet :guilabel:`DÉFINITION`, alors ce dernier sera aussi utilisé comme titre de l’info-bulle.

En cas de valeur nulle sur un champ, il est possible de définir une valeur par défaut. De même, l’outil permet de rajouter du texte en préfixe et suffixe de la valeur du champ choisi. 

.. image :: ../_static/images/admin/admin_couche_pophover_nonexpert.png

Lorsque le label d’un champ est renommé à un endroit de l’application, il est renommé partout ailleurs.

Le :guilabel:`Mode expert` permet d’aller plus loin dans le paramétrage de l’info-bulle en codant le contenu en `Nunjucks <https://mozilla.github.io/nunjucks/fr/templating.html>`_. 

Le code est généré à partir de ce qui existe dans le mode avec assistant, en revanche l’inverse n’est pas vrai. C’est à dire que le mode avec assistant n’est pas synchronisé avec le :guilabel:`Mode expert`.

Ce mode avancé s’adresse à des utilisateurs développeurs. Il peut être intéressant de l’utiliser pour définir des conditions ``if`` ou ``elseif``.

.. image :: ../_static/images/admin/admin_couche_pophover_expert.png

Onglet MINI-FICHE
~~~~~~~~~~~~~~~~~~

La mini-fiche est une fiche structurée présentant des informations associées à un objet de la couche. Celle-ci s’ouvre au clic sur l’objet en question. 

Mode simple
^^^^^^^^^^^^^^

La mini-fiche n’est pas active par défaut. 

.. image :: ../_static/images/admin/admin_couche_minifiche.png

La mini-fiche fonctionne sur le même principe que celui de la fenêtre au survol. Si le champ principal a été définit dans l’onglet :guilabel:`DÉFINITION`, alors ce dernier sera aussi utilisé comme titre de la mini-fiche.

Il est possible de sélectionner une couleur de surbrillance pour les objets cliqués sur la carte au moment de l’affichage de la mini-fiche.

En cas de valeur nulle sur un champ, il est possible de définir une valeur par défaut. 

De même, l’outil permet de rajouter du texte en préfixe et suffixe de la valeur du champ choisi.

A la différence de l’info-bulle, l’utilisateur peut ajouter des titres de section pour structurer les parties de la fiche.

.. image :: ../_static/images/admin/admin_couche_minifiche_nonexpert.png

Lorsque le label d’un champ est renommé à un endroit de l’application, il est renommé partout ailleurs.

Mode expert
^^^^^^^^^^^^^^

Le :guilabel:`Mode expert` permet d’aller plus loin dans le paramétrage de la fiche en codant le contenu en `Nunjucks <https://mozilla.github.io/nunjucks/fr/templating.html>`_. 

Le code est généré à partir de ce qui existe dans le mode avec assistant, en revanche l’inverse n’est pas vrai. C’est à dire que le mode avec assistant n’est pas synchronisé avec le :guilabel:`Mode expert`.

Ce mode avancé s’adresse à des utilisateurs développeurs. Il peut être intéressant de l’utiliser pour ajouter du texte coloré, des liens hypertexte ou des images.

.. image :: ../_static/images/admin/admin_couche_minifiche_expert.png

Comparaison d'entités
^^^^^^^^^^^^^^^^^^^^^^^

Il est possible de créer une URL permettant de comparer plusieurs entités.  

Modèle d’URL :  

``https://fiches.sud-foncier-eco.fr/comparer?eae={{ids}}``  

Dans ce modèle, l’URL de comparaison est générée automatiquement et affichée dans le tableau lorsque plusieurs éléments sont sélectionnés.  
Le paramètre ``{{ids}}`` doit être remplacé par la liste des identifiants des entités sélectionnées.

.. image :: ../_static/images/admin/admin_couche_minifiche_comparaison.png

Onglet FILTRE
~~~~~~~~~~~~~~

L’outil de filtre permet de restreindre les éléments sur la carte en fonction des valeurs de champs sélectionnées. 

L’outil de filtre n’est pas actif par défaut. 

.. image :: ../_static/images/admin/admin_couche_filtre.png

Pour ajouter un filtre sur la couche cliquez sur :guilabel:`AJOUTER`. 

Plusieurs types de filtrage sont disponibles en fonction des types de champs :

* Une seule valeur (texte)
* Plusieurs valeurs (texte)
* Une étendue de valeurs (numérique ou date)

Au niveau de l’affichage, il est possible de choisir:

* Aucune valeur
* Toutes les valeurs disponibles pour le champ
* Une liste de valeurs

.. image :: ../_static/images/admin/admin_couche_filtreactive.png

Il est possible de remonter/descendre les filtres dans l’ordre souhaité.

Onglet TABLE
~~~~~~~~~~~~~

La table attributaire permet d’avoir une vision tabulaire des données de la couche. Elle n’est pas activée par défaut.

.. image :: ../_static/images/admin/admin_couche_table.png

Une fois la table activée, l’utilisateur peut configurer l’affichage des champs et autoriser leur export au format ``xlsx``.

Il est possible de remonter/descendre les champs dans l’ordre souhaité.

.. image :: ../_static/images/admin/admin_couche_tableactivee.png

Onglet WIDGET
~~~~~~~~~~~~~

Les widgets permettent de représenter visuellement et dynamiquement les données d’une couche sous différentes formes :

- chiffres clés 
- graphiques en barres 
- graphiques en barres empilées 
- graphiques en donut

Une même couche peut contenir plusieurs widgets.
Chaque widget peut lui-même contenir plusieurs éléments de visualisation
(numérique ou graphiques).

Par exemple, une couche peut proposer :

- un widget « Population » contenant :
  
  - un chiffre clé représentant la population totale 
  - un graphique en barres représentant la population par commune 

- un widget « Habitat » contenant :
  
  - un chiffre clé représentant le nombre total de logements 
  - un graphique en donut représentant la répartition des types de logements

Le libellé et l’icône de chaque widget sont personnalisables.

.. image:: ../_static/images/admin/admin_couche_widget.png

Il est possible de choisir si les résultats des widgets se réactualisent
dynamiquement selon l’emprise visible de la carte lors des opérations de zoom
et de déplacement ou si les résultats dépendent d'une zone fixe.

Un champ de configuration avancée est également disponible pour les utilisateurs développeurs. Celui-ci nécessite l’écriture d’un objet JSON contenant une clé ``template`` utilisant la syntaxe `Nunjucks <https://mozilla.github.io/nunjucks/fr/templating.html>`_.

Les modèles Nunjucks permettent de personnaliser l'affichage des valeurs dans les widgets. Les exemples ci-dessous illustrent quelques cas d'usage courants.

.. list-table:: Exemples de templates Nunjucks
   :header-rows: 1
   :widths: 30 35 35

   * - Cas d'usage
     - Template
     - Exemple de rendu

   * - Affichage simple
     - ``{{ value }}``
     - ``1250`` → 1250

   * - Nombre entier avec séparateur de milliers
     - ``{{ value | int | formatNumber }}``
     - ``1250000`` → 1 250 000

   * - Nombre décimal
     - ``{{ value | round(2) }}``
     - ``1250.5678`` → 1250.57

   * - Pourcentage
     - ``{{ value | round(1) }} %``
     - ``15.678`` → 15.7 %

   * - Valeur monétaire
     - ``{{ value | int | formatNumber }} €``
     - ``1250000`` → 1 250 000 €

   * - Valeur avec unité dynamique
     - ``{{ value | round(2) }} km²``
     - ``125.6789`` → 125.68 km²

.. figure:: ../_static/images/admin/admin_couche_widget_devs.png
   :alt: Exemple du champ avancé JSON d'un widget

   Exemple du champ avancé JSON d'un widget


Principe général de configuration
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

La configuration d’un widget suit généralement les étapes suivantes :

#. Créer un widget pour la couche 
#. Ajouter un ou plusieurs éléments de visualisation 
#. Choisir le type de widget 
#. Sélectionner les champs de données 
#. Définir le type d’agrégation 
#. Choisir le type de graphique 
#. Configurer l’orientation 
#. Paramétrer l’affichage des valeurs 
#. Définir les unités et l’arrondi éventuel

Types de visualisation
^^^^^^^^^^^^^^^^^^^^^^^^

.. list-table::
   :header-rows: 1
   :widths: 15 20 35 25 20

   * - Type
     - Sous-type
     - Usage
     - Données attendues
     - Agrégations disponibles

   * - Numérique
     - Somme
     - Afficher un chiffre clé correspondant à la somme d'un champ.
     - Champ numérique
     - Somme

   * - Numérique
     - Moyenne
     - Afficher un chiffre clé correspondant à la moyenne d'un champ.
     - Champ numérique
     - Moyenne

   * - Numérique
     - Compte
     - Afficher le nombre total d'objets.
     - Aucun champ obligatoire
     - Compte

   * - Graphique
     - Distribution
     - Représenter la répartition des objets par catégorie.
     - Champ textuel
     - Comptage automatique

   * - Graphique
     - Numérique
     - Comparer plusieurs indicateurs numériques.
     - Un ou plusieurs champs numériques
     - Somme, Moyenne, Compte

   * - Graphique
     - Catégorique
     - Croiser une catégorie avec une valeur numérique.
     - Champ textuel + champ numérique
     - Somme, Moyenne, Compte

Visualisations de type numérique
""""""""""""""""""""""""""""""""""

Somme
********

Le type ``Somme`` affiche un chiffre clé correspondant à la somme d’un champ numérique.

*Exemples* :

- somme de la population 
- total des logements 
- surface totale

Moyenne
*********

Le type ``Moyenne`` affiche la moyenne d’un champ numérique.

*Exemples* :

- revenu moyen 
- âge moyen 
- surface moyenne

Compte
********

Le type ``Compte`` affiche le nombre total d’objets présents dans la couche.

*Exemples* :

- nombre de communes 
- nombre d’entreprises 
- nombre de parcelles

Visualisations de type graphique
""""""""""""""""""""""""""""""""""

Distribution
*************

Le type ``Distribution`` permet de représenter la répartition des données
à partir d’un champ textuel.

*Exemples* :

- répartition par type de culture 
- répartition par catégorie d’activité 
- répartition par statut

*Configuration des données* :

- sélection d’un champ textuel.

Numérique
*************

Le type ``Numérique`` permet d’analyser un ou plusieurs champs numériques.

*Exemples* :

- comparaison de plusieurs indicateurs 
- analyse de surfaces, populations ou revenus

*Configuration des données* :

- sélection d’un ou plusieurs champs numériques 
- choix du type d’agrégation :
  
  - ``Somme`` 
  - ``Moyenne`` 
  - ``Comptage``

Catégorique
*************

Le type ``Catégorique`` permet de croiser :

- un champ de catégorie textuel 
- un champ de valeur numérique

*Exemples* :

- population par commune 
- surface agricole par type de culture 
- nombre d’emplois par secteur

*Configuration des données* :

- champ de catégorie textuel 
- champ numérique 
- type d’agrégation :

  - ``Somme`` 
  - ``Moyenne`` 
  - ``Comptage``

Paramètrage des graphiques
****************************

Les types graphiques disposent des paramètres de représentation suivants :

.. list-table::
   :header-rows: 1
   :widths: 25 35 40

   * - Paramètre
     - Description
     - Options disponibles

   * - Type de graphique
     - Définit le rendu visuel du widget.
     - Donut, Barres, Barres empilées

   * - Orientation
     - Sens d'affichage des graphiques en barres.
     - Horizontale, Verticale

   * - Afficher en pourcentage
     - Affiche les valeurs sous forme de pourcentage lorsque le type de graphique le permet.
     - Oui / Non

   * - Nombre de chiffres après la virgule
     - Définit le nombre de décimales affichées dans les valeurs du widget.
     - 0, 1, 2 décimales ou plus

Exemples de configuration
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

**Exemple 1 — Chiffre clé**

*Objectif* :

Afficher le nombre d'espace d'activité (nombre d'entités dans une couche)

*Configuration* :

- Type : ``Compte``
- Champ : ``id``

.. figure:: ../_static/images/admin/admin_couche_widget_compte1.png
   :alt: Configuration dans le backoffice

   Configuration dans le backoffice

.. figure:: ../_static/images/admin/admin_couche_widget_compte2.png
   :alt: Rendu front-office

   Rendu front-office

**Exemple 2 — Chiffre clé**

*Objectif* :

Afficher le nombre d'emplois

*Configuration* :

- Type : ``Somme``
- Champ : ``nb_emplois``

.. figure:: ../_static/images/admin/admin_couche_widget_somme1.png
   :alt: Configuration dans le backoffice

   Configuration dans le backoffice

.. figure:: ../_static/images/admin/admin_couche_widget_somme2.png
   :alt: Rendu front-office

   Rendu front-office

**Exemple 3 — Répartition**

*Objectif* :

Afficher la répartition des vocations dans les EAE

*Configuration* :

- Type : ``Distribution``
- Champ textuel : ``voc_regr``
- Graphique : ``Donut``

.. figure:: ../_static/images/admin/admin_couche_widget_distribution1.png
   :alt: Configuration dans le backoffice

   Configuration dans le backoffice

.. figure:: ../_static/images/admin/admin_couche_widget_distribution2.png
   :alt: Rendu front-office

   Rendu front-office

**Exemple 4 — Répartition**

*Objectif* :

Afficher la répartition des emplois par type d’activité

*Configuration* :

- Type : ``Numérique``
- Champ numérique : ``comdetail_eff``, ``comgros_eff``, ``const_eff``, ``indus_eff``, ...
- Agrégation : ``Somme``
- Graphique : ``Barres empilées``
- Orientation : ``Vertical``

.. figure:: ../_static/images/admin/admin_couche_widget_numeric1.png
   :alt: Configuration dans le backoffice

   Configuration dans le backoffice

.. figure:: ../_static/images/admin/admin_couche_widget_numeric2.png
   :alt: Rendu front-office

   Rendu front-office

**Exemple 5 — Valeur par catégorie**

*Objectif* :

Afficher la part du territoire en EAE par département

*Configuration* :

- Type : ``Catégorique``
- Champ catégorie : ``nom_dept``
- Champ numérique : ``surf_total``
- Agrégation : ``Somme``
- Graphique : ``Barres``
- Orientation : ``Vertical``

.. figure:: ../_static/images/admin/admin_couche_widget_categoric1.png
   :alt: Configuration dans le backoffice

   Configuration dans le backoffice

.. figure:: ../_static/images/admin/admin_couche_widget_categoric2.png
   :alt: Rendu front-office

   Rendu front-office

Onglet INCLUSIONS
~~~~~~~~~~~~~~~~~~
Il est également possible d'associer à une couche des contenus provenant d'applications externes - par exemple, pour associer des graphiques aux couches cartographiques.

Pour cela, il suffit de renseigner :

- l'icône représentative
- un libellé correspondant
- l'URL du contenu distant à mettre à disposition des utilisateurs de TerraVisu

.. image :: ../_static/images/admin/admin_couche_embed.png

Onglet SIGNALEMENTS
~~~~~~~~~~~~~~~~~~~

La fonctionnalité de signalement permet aux utilisateurs connectés de proposer des corrections sur les informations et la localisation d’une entité, avec la possibilité d’ajouter des commentaires et des pièces jointes (photos, plans).

Il est possible de configurer un formulaire de signalement associé à une couche.  
Ce formulaire apparaît dans la mini-fiche lorsqu’un utilisateur clique sur un élément de la carte.

Les paramètres suivants peuvent être définis :

- Nom du formulaire
- Champs du formulaire, pour chacun :
  
  - l’ordre d’apparition
  - le champ source associé
  - le caractère obligatoire ou non
  - un texte d’aide pour guider la saisie

.. figure:: ../_static/images/admin/admin_couche_signalement.png
   :alt: Configuration du formulaire de signalements
   :align: center

   Configuration du formulaire de signalements

.. figure:: ../_static/images/admin/admin_couche_signalement2.png
   :alt: Rendu du formulaire dans l'interface cartographique
   :align: center

   Rendu du formulaire dans l'interface cartographique

Modifier une couche
-------------------

Pour modifier une couche existante, cliquez sur la couche dans la liste et effectuez vos changements.

Dupliquer une couche
--------------------

La duplication d'une couche inclut la copie :

* du style
* de la légende
* de l'infobulle
* de la mini-fiche
* du widget

Pour dupliquer une couche cliquez sur le bouton :guilabel:`DUPLIQUER` depuis la liste des couches.

Un message indique à l'utilisateur que la couche a bien été dupliquée.


Supprimer une couche
--------------------

Pouvoir supprimer une source de données nécessite de s’assurer qu’elle n’est utilisée dans aucun vue. Si ce n’est pas le cas, la suppression ne pourra pas être effectuée.

Pour supprimer une couche, vous avez deux façons de procéder :

* dans la liste, cliquez sur la vue et en bas de la page cliquez sur le bouton :guilabel:`SUPPRIMER`
* dans la liste, cochez la couche et cliquez sur le bouton :guilabel:`SUPPRIMER`

.. note::
    Toute suppression est définitive.


Liste des vues
--------------

La configuration des menus d’accès aux couches de données s’appelle les vues.

Il s’agit de la dernière étape à réaliser (après la création de la source, puis création de la couche) pour visualiser ses données.

Pour afficher l’ensemble des vues cliquez sur :guilabel:`Liste des vues`. 

Vous arrivez sur une page présentant la liste de toutes les vues déclarées.

.. image :: ../_static/images/admin/admin_vue_liste.png

.. _creer-une-vue:

Créer une vue
-------------

Pour ajouter une nouvelle vue cliquez sur le bouton :guilabel:`CRÉER`.

Les informations à renseigner à minima lors de la création d’une nouvelle vue sont le ``nom``, le ``type de vue``, le ``classement`` et l’``arbre des couches``.

Il existe deux types de vues :

* **Carte** : les couches sont affichés dans une arborescence composée de groupes
* **Storytelling** : les couches sont affichés à droite d’une description (analyse de carte, chiffre clés..) et l’utilisateur  les fait défiler dans l’ordre dans lesquelles elles sont ordonnées dans l’arbre des couches.

Le classement permet d’affecter à la vue une position par rapport aux autres (exemple : 1ere position, deuxième position..). Il est possible de créer autant de vues que nécessaire mais il ne peut pas y avoir plus de 10 vues affichées dans le visualiseur cartographique.

Il est possible de définir une emprise géographique différente de l’emprise par défaut du visualiseur cartographique (exemple : Centre ville de Thionville). Pour cela, il suffit de dessiner la zone à afficher à l’aide de l’outil de dessin.

S’il a définit au préalable des fonds de carte dans le module :guilabel:`Liste des fonds de carte`, l’utilisateur peut choisir de les utiliser dans une vue. Si il ne le fait pas, c’est le fond de carte par défaut (Mapbox Monochrome Light) qui sera utilisé.

Une icône par défaut est appliquée à la vue si l’utilisateur ne lui en choisis pas. Sa couleur est blanche afin que l’icône se démarque bien sur le menu des vues dans le visualiseur cartographique. Le format supporté par l’outil est le png.  

.. _definition-emprises-cartographiques:

Définir les emprises cartographiques
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

L'emprise cartographique permet de définir la zone géographique affichée à l'ouverture d'une vue.

Deux modes de configuration sont disponibles dans la rubrique :guilabel:`Définissez la zone à afficher` :

* :guilabel:`Une seule zone` : permet de définir une emprise cartographique unique pour la vue.
* :guilabel:`Plusieurs zones (sélecteur de territoires)` : permet de définir plusieurs emprises cartographiques au sein d'une même vue et de faciliter la navigation entre différents territoires.

.. image :: ../_static/images/admin/admin_vue_emprisescartographiques1.png

.. note::
    - Les emprises cartographiques prédéfinies sont organisées en catégories (exemple Métropole et DROM-COM) et peuvent être utilisées dans différentes vues de l'application.
    - La création et la gestion de nouvelles emprises prédéfinies ainsi que de leurs catégories s'effectuent depuis le module de configuration de TerraVisu.

Configuration de plusieurs zones
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

Lorsque plusieurs zones sont configurées, la première correspond à la **zone principale**, affichée par défaut à l'ouverture de la vue.
Les autres zones constituent des emprises supplémentaires accessibles depuis le visualiseur.

Chaque zone est caractérisée par :

* Un **nom** (obligatoire), permettant d'identifier le territoire.
* Une **emprise géographique**, définie par un rectangle englobant (bounding box).
* Une **représentation graphique** (facultative), permettant d'identifier visuellement le territoire dans le sélecteur.

Le bouton :guilabel:`Ajouter` permet d'ajouter de nouvelles zones.
Il est également possible de modifier leur ordre d'affichage ou de les supprimer.

.. image:: ../_static/images/admin/admin_vue_emprisescartographiques2.png

Utilisation dans le visualiseur
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

Lorsqu'une vue comporte plusieurs zones, un sélecteur de territoires
est accessible depuis le bouton de recentrage de la carte
(icône maison).

L'utilisateur peut sélectionner un territoire afin de recentrer
automatiquement la carte sur l'emprise géographique correspondante,
avec un niveau de zoom adapté.

.. tip::

   La configuration de plusieurs emprises est particulièrement
   utile lorsque les données couvrent des territoires
   géographiquement éloignés, comme la France métropolitaine
   et les territoires ultramarins.

   Elle permet de proposer une navigation directe entre ces
   territoires sans avoir à afficher une emprise globale
   trop étendue.

Arbre des couches
~~~~~~~~~~~~~~~~~~

Une couche appartient obligatoirement à un groupe.

Pour ajouter un groupe cliquez sur le bouton :guilabel:`CRÉER UN GROUPE`.

Pour ajouter une couche à un groupe cliquez sur le :guilabel:`+` et choisissez la dans la liste.

Vous pouvez construire votre arbre en ajoutant, déplaçant, imbriquant les éléments. 

A partir d’un groupe, en cliquant sur les trois petits points verticaux vous avez la possibilité de :

* Ajouter une couche
* Ajouter un sous-groupe
* Paramétrer le mode de sélection des couches : exclusif, inclusif ou par variables
* Supprimer un groupe

.. note::
    Une couche ne peut être ajoutée qu’à une seule vue à la fois.


.. image :: ../_static/images/admin/admin_vue.png

L’enregistrement de la vue aura pour effet immédiat de rajouter automatiquement l’ensemble des éléments de l’arbre des couches dans le visualiseur cartographique.

Pour modifier une vue existante, cliquez sur la vue dans la liste et effectuez vos changements.

Gestion des groupes de couches
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Les groupes de couches permettent d'organiser les couches de la carte par thématique et de faciliter leur consultation dans le gestionnaire de couches.

Les groupes peuvent être **ouverts ou repliés** afin de limiter l'espace occupé dans l'interface et de mettre en avant les thématiques les plus pertinentes.

Ouverture et fermeture des groupes
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

Chaque groupe de couches peut être ouvert ou replié manuellement depuis l'arbre des couches.

Il est également possible de définir **l'état d'ouverture par défaut de chaque groupe**. Certains groupes peuvent ainsi être repliés au chargement de la carte tandis que d'autres restent ouverts.

Cette configuration permet notamment de laisser ouverts les groupes contenant les informations les plus importantes pour l'utilisateur et de replier les groupes secondaires.

Par exemple, sur une vue consacrée au développement économique, les groupes `Limites administratives`, `Périmètres de projets` et `Transports` peuvent être repliés par défaut, tandis que les groupes relatifs au développement économique restent ouverts.

.. note::

  Lorsqu'un groupe contient une couche activée par défaut, le groupe est automatiquement ouvert afin que l'utilisateur puisse identifier facilement les couches affichées sur la carte.

.. image :: ../_static/images/admin/admin_vue1.png

Sélection des couches par variables
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Le mode de sélection de couches dit "par variables" permet de rassembler plusieurs couches portant sur un même indicateur, dont la valeur est fonction de combinaisons de variables.

Ce mécanisme est particulièrement utile pour permettre la sélection du millésime de données ainsi que de l'échelle spatiale utilisée.

Pour pouvoir actionner ce mode de sélection, il est nécessaire d'avoir préalablement défini une couche par combinaison de valeurs voulues pour les variables en jeu.

**Exemple avec deux variables** :

* Variables et valeurs associées

  * Zone géographique : Département, Région
  * Année : 2020, 2050

* Couches nécessaires (sans contrainte sur le nom)

  * Couche Département 2020
  * Couche Département 2050
  * Couche Région 2020
  * Couche Région 2050

Dans la page d'édition d'une vue, vous aurez alors accès au menu suivant permettant la création d'un nouveau groupe.

1. Créer un nouveau groupe, le nommer et afficher ses paramètres :

.. image :: ../_static/images/admin/admin_vue_groupe.png

2. Sélectionner le mode de sélection de couches "par variables" et renseigner le nom des variables souhaitées :

.. image :: ../_static/images/admin/admin_vue_groupe_variables.png

3. Ajouter une couche au groupe. C'est lors de cette étape que les valeurs des différentes variables sont définies.

.. image :: ../_static/images/admin/admin_vue_groupe_variables_valeurs.png

4. Affecter une couche à chaque combinaison :

.. image :: ../_static/images/admin/admin_vue_groupe_variables_combinaisons.png


Le groupe s'affiche alors dans l'arbre des couches et comporte un sélecteur de valeurs quand il est actif.

.. image :: ../_static/images/visu/visu_groupe_variables.png

Dans le cas où la couche correspondant à une combinaison n'a pas été définie,  une erreur s'affiche lors du changement de valeurs des variables et la couche sélectionnée n'est pas modifiée.

.. image :: ../_static/images/visu/visu_groupe_variables_error.png

Supprimer une vue
-----------------

Pour supprimer une vue, vous avez deux façons de procéder :

* dans la liste, cliquez sur la vue et en bas de la page cliquez sur le bouton :guilabel:`SUPPRIMER`
* dans la liste, cochez la vue et cliquez sur le bouton :guilabel:`SUPPRIMER`

.. note::
    Toute suppression est définitive.


Fonds de carte
==============

Le module :guilabel:`Fonds de carte` de TerraVisu  permet à l’utilisateur de définir ses fonds de cartes sur lesquels viendront se superposer les couches de données cartographiques de l’application. 

L’utilisateur peut par exemple ainsi basculer d’un fond de plan cartographique à une photographie aérienne pour avoir un meilleur aperçu de la réalité physique du territoire d’étude.


Liste des fonds de carte
------------------------

Trois types de fonds de cartes peuvent être définis :

* Raster
* Vectoriel
* Mapbox ou Style
  
Pour afficher l’ensemble des fonds de carte cliquez sur :guilabel:`Liste des fonds de carte`. 

Vous arrivez sur une page présentant la liste de tous les fonds de carte existants.

.. image :: ../_static/images/admin/admin_fondscarte.png

Fonds de carte raster
~~~~~~~~~~~~~~~~~~~~~~

Les fonds de carte raster sont constitués de tuiles sous forme d'images (PNG, JPEG, etc.). Ils permettent notamment d'afficher des cartes topographiques, des orthophotographies ou des images satellitaires.

Comme pour les sources de données raster, TerraVisu prend en charge les flux **WMTS** et **XYZ**. Les flux WMS ne sont pas compatibles.

L'URL renseignée doit permettre d'accéder directement aux tuiles cartographiques. La grille de tuilage doit être compatible avec la projection Web Mercator (EPSG:3857).

Pour connaître le formalisme attendu des URL et consulter des exemples de flux compatibles, reportez-vous à la section :ref:`sources-wmts-xyz`.

Fonds de carte vectoriels
~~~~~~~~~~~~~~~~~~~~~~~~~~

Les fonds de carte vectoriels sont constitués de tuiles contenant des données géographiques vectorielles, plutôt que des images.

L'URL doit permettre d'accéder directement aux tuiles vectorielles et comporter les variables ``{z}``, ``{x}`` et ``{y}``.

Exemple de structure d'URL :

.. code-block:: text

   https://example.org/tiles/{z}/{x}/{y}.pbf


Fonds de carte Mapbox ou Style
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Il est également possible d'utiliser un fond de carte défini par un fichier de style JSON compatible avec MapLibre.

Ce fichier décrit les sources de données, les couches
cartographiques et leurs règles de représentation
(couleurs, symboles, libellés, etc.).

L'URL renseignée doit pointer vers le fichier de style JSON.

Exemple de structure d'URL :

.. code-block:: text

   https://makinamaps.makina-corpus.net/styles/cassini/style.json

Créer un nouveau fond de carte
------------------------------

Pour ajouter un nouveau fond de carte cliquez sur le bouton :guilabel:`CRÉER`.

Les informations à renseigner à minima lors de la création d’un nouveau fond de carte sont le ``Nom``, le ``Type de fond de carte`` et l’``URL``.

La taille des tuiles est modifiable mais elle est définie par défaut sur la valeur 256. Le curseur de l’amplitude du zoom permet de choisir à quel niveau de zoom les tuiles du fond de carte s’afficheront dans le visualiseur.

Une fois les fonds de plan ajoutés, l’utilisateur peut choisir de les utiliser dans les vues qu’il veut.

.. note::
    Il est possible de définir l'ordre d'affichage du fond de plan dans une vue en renseignant le champ ``Ordre``.

.. image :: ../_static/images/admin/admin_fondscarte_modification.png

Modifier un fond de carte
-------------------------

Pour modifier un fond de carte existant, cliquez sur le fond de carte dans la liste et effectuez vos changements.

Supprimer un fond de carte
--------------------------

Pour supprimer fond de carte, vous avez deux façons de procéder :

* dans la liste, cliquez sur le fond de carte et en bas de la page cliquez sur le bouton :guilabel:`SUPPRIMER`
* dans la liste, cochez le fond de carte et cliquez sur le bouton :guilabel:`SUPPRIMER`

.. note::
    Toute suppression est définitive.
