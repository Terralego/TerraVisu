========================
Module de configuration
========================

Le module de configuration est accessible via l’URL du visualiseur, suivie de ``/config``.

Par exemple :

::

   https://visu.mon-instance.fr/config

Depuis le bandeau supérieur (header), il est possible de naviguer entre les interfaces :

- le bouton **« ADMIN »** permet de revenir à l’outil d’administration ;
- le bouton **« VOIR LE SITE »** permet de retourner au visualiseur.

Le bouton **« DEBUG »** donne accès à une interface avancée de l'outil d’administration.  
Elle permet notamment de gérer les tâches Celery, les sources TerraVisu, les tâches périodiques ainsi que les utilisateurs.

Cette interface est destinée aux administrateurs.

Panneau de configuration
=========================

.. figure:: ../_static/images/django/config.png
   :alt: Panneau de configuration
   :align: center

   Panneau de configuration


Options de configuration
-------------------------

L'entrée ``Config`` dans la section CONSTANCE du panneau de configuration offre le moyen à l'utilisateur de spécifier finement certains paramètres, activer des outils supplémentaires, personnaliser le thème de l'application, etc.

Les paramètres généraux de configuration de l'application se trouve dans la section ``/config/constance/config/``.

.. figure:: ../_static/images/django/config2.png
   :alt: Page de configuration
   :align: center

   Page de configuration

Frontend options
~~~~~~~~~~~~~~~~~~

Options permettant d'activier ou paramétrer des fonctionnalités supplémentaires dans l'application.

- ``VIEW_ROOT_PATH`` : Chemin de la vue racine de l'application
    - Exemple : view 
- ``OPENID_SSO_LOGIN_BUTTON_TEXT`` : Texte du bouton de connexion pour OpenID
    - Exemple : Connexion CD49
- ``OPENID_DEFAULT_LOGIN_BUTTON_TEXT`` : Texte par défaut du bouton de connexion
    - Exemple : Autre utilisateur
- ``MEASURE_CONTROL`` : Option pour activer lecontrôle MapBox des mesures sur la carte
- ``MEASURE_DRAW_STYLES`` : Personnalisation du style pour le contrôle des mesures sur la carte
    - Exemple : 
- ``SEARCH_IN_LOCATIONS`` : Option pour activer la recherche par lieux sur la carte
- ``SEARCH_IN_LOCATIONS_PROVIDER`` : Fournisseur de recherche par lieu (Nominatim uniquement)
- ``NOMINATIM_URL`` : URL de recherche du service Nominatim (https://nominatim.openstreetmap.org/search.php)
- ``NOMINATIM_USE_VIEWBOX`` : Option 'viewbox' de Nominatim pour filtrer les résultats
- ``NOMINATIM_VIEWBOX_MIN_LAT`` : Latitude minimum pour l'option 'viewbox' de Nominatim
- ``NOMINATIM_VIEWBOX_MIN_LONG`` : Longitude minimum pour l'option 'viewbox' de Nominatim
- ``NOMINATIM_VIEWBOX_MAX_LAT`` : Latitude maximum pour l'option 'viewbox' de Nominatim
- ``NOMINATIM_VIEWBOX_MAX_LONG`` : Longitude maximum pour l'option 'viewbox' de Nominatim
- ``REPORT_MAIL_SIGNATURE`` : Signature insérée à la fin des e-mails de notification concernant les Signalements et Déclarations

General options
~~~~~~~~~~~~~~~~~~

- ``INSTANCE_TITLE`` : Titre de l'instance
    - Exemple : Observatoire du territoire du Maine-et-Loire

Map BBOX options
~~~~~~~~~~~~~~~~~~

Ces paramètres permettent de limiter l'étendue de la recherche si les options ``NOMINATIM_VIEWBOX_`` ne sont pas renseignées.

- ``MAP_BBOX_LNG_MIN`` : Longitude minimum de la BBox de la carte
- ``MAP_BBOX_LNG_MAX`` : Longitude maximum de la BBox de la carte
- ``MAP_BBOX_LAT_MIN`` : Latitude minimum de la BBox de la carte
- ``MAP_BBOX_LAT_MAX`` : Latitude maximum de la BBox de la carte

Map Zoom options
~~~~~~~~~~~~~~~~~~

Ces paramètres permettent de spécifier un niveau minimal et maximal entre lesquels il sera possible de naviguer sur la carte.

- ``MAP_MAX_ZOOM`` : Zoom maximum de la carte
- ``MAP_MIN_ZOOM`` : Zoom minimum de la carte

Map default options
~~~~~~~~~~~~~~~~~~~~~

Ces paramètres permettent de définir l'emprise spatiale de l'application.
Cette emprise pourra être redéfinie au niveau de chaque vue dans l'outil d'administration (se référer à la section :ref:`Créer une vue <creer-une-vue>`).

- ``MAP_DEFAULT_ZOOM`` : Zoom par défaut de la carte
- ``MAP_DEFAULT_LNG`` : Longitude par défaut du centre de la carte
- ``MAP_DEFAULT_LAT`` : Latitude par défaut du centre de la carte

Mapbox options
~~~~~~~~~~~~~~~~~~

La clé Mapbox est obligatoire pour l'affichage des cartes de définition de l'emprise spatiale dans `l'outil d'administration <https://terravisu.readthedocs.io/en/latest/user_manual/admin_user_guide.html#creer-une-vue>`__.

- ``MAPBOX_ACCESS_TOKEN`` : Clé Mapbox

Theme Options
~~~~~~~~~~~~~~~~~~

Options de personnalisation du thème de l'application.

- ``INSTANCE_LOGO`` : Logo affiché en haut à gauche du menu des vues
- ``INSTANCE_LOGO_FRONTEND_URL`` : URL du logo de l'application
- ``INSTANCE_FAVICON`` : Favicon
- ``INSTANCE_SPLASHSCREEN_ENABLED`` : Active le logo de démarrage
- ``INSTANCE_SPLASHSCREEN`` : Logo de démarrage
- ``INSTANCE_CREDITS`` : Crédits de l'instance, s'affiche sur la carte en mode impression
- ``INSTANCE_INFO_CONTENT`` : Contenu de l'onglet 'Informations' de l'application
- ``INSTANCE_LOGIN_MESSAGE`` : Message à afficher avec le formulaire de connexion 
- ``REPORT_MAIL_SIGNATURE`` : Signature insérée à la fin des e-mails de notification concernant les Signalements et Déclarations
	

Viewlayer
---------------

Catégories d'emprises
~~~~~~~~~~~~~~~~~~~~~~~~

Les catégories d'emprises permettent de regrouper et d'organiser les emprises cartographiques prédéfinies à l'échelle de l'instance TerraVisu.

Depuis la rubrique :guilabel:`ViewLayer`, cliquez sur :guilabel:`Catégories d'emprises` pour consulter, créer, modifier ou supprimer des catégories.

Pour créer une catégorie, cliquez sur :guilabel:`Ajouter catégorie d'emprises`, renseignez son nom puis enregistrez.

Par exemple, les catégories « Métropole » et « DROM-COM » permettent de distinguer les emprises de la France métropolitaine de celles des territoires ultramarins.

.. image:: ../_static/images/django/config_categories_emprises.png

Configurations des déclarations
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Cette entrée permet de configurer le formulaire affiché dans le visualiseur.

Le formulaire est accessible via le bouton **« Déclarations »**, situé dans les contrôles de la carte. Lorsqu’un utilisateur clique sur ce bouton puis sur la carte, le formulaire se déploie.

Il est possible d’y ajouter des champs de saisie ainsi qu’un texte explicatif pour guider l’utilisateur.

.. figure:: ../_static/images/django/config_declarations.png
   :alt: Configuration du formulaire de déclarations
   :align: center

   Configuration du formulaire de déclarations


Déclarations
~~~~~~~~~~~~~

Lorsqu’un formulaire de déclaration est complété puis soumis depuis le visualiseur, une nouvelle entrée est créée dans la liste accessible à l’adresse ``/config/terra_layer/declaration/``.

.. figure:: ../_static/images/django/config_declarations2.png
   :alt: Liste des déclarations réalisées
   :align: center

   Liste des déclarations réalisées

Pour consulter le détail d’une déclaration, cliquez sur son nom dans la colonne **« Déclaration »**.

Il est possible de modifier le statut d’une déclaration (**Nouveau**, **En cours**, **Accepté**, **Rejeté**) et d’y associer un message.

Lors d’un changement de statut, l’auteur de la déclaration reçoit un e-mail l’informant de la prise en charge de sa demande.

.. figure:: ../_static/images/django/config_declarations3.png
   :alt: Détail d'une déclaration
   :align: center

   Détail d'une déclaration

Emprises
~~~~~~~~~~~~~

Les emprises permettent de prédéfinir des zones géographiques qui pourront être utilisées lors de la configuration des vues dans l'outil d'administration de TerraVisu.

Depuis la rubrique :guilabel:`ViewLayer`, cliquez sur :guilabel:`Emprises` pour consulter, créer, modifier ou supprimer les emprises disponibles dans l'instance.

.. image:: ../_static/images/django/config_emprises.png

Pour créer une nouvelle emprise, cliquez sur
:guilabel:`Ajouter emprise` et renseignez les informations
suivantes :

* **Nom** : nom permettant d'identifier le territoire.
* **Catégorie** : catégorie à laquelle rattacher l'emprise.
* **Latitude min** : limite sud de l'emprise.
* **Longitude min** : limite ouest de l'emprise.
* **Latitude max** : limite nord de l'emprise.
* **Longitude max** : limite est de l'emprise.
* **Pictogramme** (facultatif) : représentation graphique
  permettant d'identifier visuellement le territoire dans
  le sélecteur de territoires.

Les quatre coordonnées géographiques définissent le rectangle
englobant (bounding box) de l'emprise.

Les emprises ainsi créées sont disponibles lors de la configuration des vues dans l'outil d'administration. Une même emprise peut être utilisée dans plusieurs vues.

Pour plus d'informations sur leur utilisation, reportez-vous
à la section :ref:`definition-emprises-cartographiques`.

Signalements
~~~~~~~~~~~~~~

Lorsqu’un formulaire de signalement est complété puis soumis depuis le visualiseur, une nouvelle entrée est créée dans la liste accessible à l’adresse ``/config/terra_layer/report/``.

.. figure:: ../_static/images/django/config_signalement.png
   :alt: Liste des signalements réalisés
   :align: center

   Liste des signalements réalisés

Pour consulter le détail d’un signalement, cliquez sur son nom dans la colonne **« Signalement »**.

Il est possible de modifier le statut d’un signalement (**Nouveau**, **En cours**, **Accepté**, **Rejeté**) et d’y associer un message.

Lors d’un changement de statut, l’auteur du signalement reçoit un e-mail l’informant de la prise en charge de sa demande.

.. figure:: ../_static/images/django/config_signalement2.png
   :alt: Détail d'un signalement
   :align: center

   Détail d'un signalement

Visu
-------

Entrée de menus supplémentaires
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Il est possible de définir une ou plusieurs entrées de menus/sites supplémentaires, affichées dans le panneau latéral gauche du visualiseur.

Pour créer une nouvelle entrée, rendez-vous à l’adresse ``/config/visu/extramenuitem/``.

.. figure:: ../_static/images/django/config_menussup.png
   :alt: Liste des menus supplémentaires
   :align: center

   Liste des menus supplémentaires

Il est également possible de restreindre l’accès à ces menus à certains groupes d’utilisateurs.

.. figure:: ../_static/images/django/config_menussup2.png
   :alt: Détail d'une entrée de menu supplémentaire
   :align: center

   Détail d'une entrée de menu supplémentaire

Les fiches détaillées
-----------------------

Présentation
~~~~~~~~~~~~~~~~

Le module de fiches détaillées permet de créer des fiches enrichies, intégrant différents types de contenus : graphiques, textes, tableaux, pictogrammes, etc.

Ces fiches apportent une réelle valeur ajoutée aux données sources en les structurant, en les mettant en forme et en les rendant plus accessibles.

La configuration se déroule en trois étapes :

1. `Définir les champs de fiche <https://terravisu.readthedocs.io/en/latest/user_manual/module_configuration.html#champs-de-fiche>`_
2. `Créer une fiche <https://terravisu.readthedocs.io/en/latest/user_manual/module_configuration.html#fiches-detaillees>`_
3. `Ajouter et organiser les sections de contenu <https://terravisu.readthedocs.io/en/latest/user_manual/module_configuration.html#sections-de-fiche>`_


Mise à jour en temps réel
~~~~~~~~~~~~~~~~~~~~~~~~~~~

Les modifications apportées à la configuration des fiches sont appliquées immédiatement.

Aucun redéploiement de l'application n'est nécessaire pour visualiser les changements. Les sections, champs et données sont mis à jour en temps réel dans l'interface utilisateur.

Principe de configuration 
~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Le module de configuration permet de construire des fiches adaptées aux besoins des utilisateurs afin de faciliter l'analyse des données.

Il est notamment possible de :

* ajouter ou supprimer des champs ;
* modifier l'ordre des informations ;
* organiser les données en sections ;
* ajouter des tableaux ;
* intégrer des cartes ;
* afficher des graphiques ;
* configurer des vues Panoramax ;
* personnaliser l'affichage des indicateurs.

1. Champs de fiche
^^^^^^^^^^^^^^^^^^^^^

Plusieurs types de champs sont disponibles :

- **booléen** : avec possibilité d’associer des pictogrammes 
- **textuel** 
- **numérique** : avec possibilité de définir un suffixe et le nombre de décimales

.. figure:: ../_static/images/django/config_fiche_champs.png
   :alt: Liste des champs de fiche
   :align: center

   Liste des champs de fiche

2. Fiches détaillées
^^^^^^^^^^^^^^^^^^^^^^

La sous-section **Fiches détaillées** permet de déclarer une nouvelle fiche.

Pour cela, il est nécessaire de renseigner :

- son nom 
- un identifiant unique à utiliser 
- la ou les sources associées (qui doivent partager ce même identifiant)

.. figure:: ../_static/images/django/config_fiche.png
   :alt: Modification de fiche détaillée
   :align: center

   Modification de fiche détaillée

Cette section permet également de définir les champs qui seront affichés dans `la liste des fiches <https://terravisu.readthedocs.io/en/latest/user_manual/module_sheet.html#liste-des-fiches>`_.

3. Blocs de fiche (sections)
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

.. figure:: ../_static/images/django/config_fiche_bloc_liste.png
   :alt: Liste des sections de fiche
   :align: center

   Liste des sections de fiche

Champs
""""""""

.. figure:: ../_static/images/django/config_bloc_champ.png
   :alt: Édition d'une section de type "Champs"
   :align: center

   Édition d'une section de type "Champs"

.. figure:: ../_static/images/django/config_bloc_champ_visu.png
   :alt: Rendu d'une section de type "Champs"
   :align: center

   Rendu d'une section de type "Champs"

Carte
""""""""

.. figure:: ../_static/images/django/config_bloc_carte.png
   :alt: Édition d'une section de type "Carte"
   :align: center

   Édition d'une section de type "Carte"

.. figure:: ../_static/images/django/config_bloc_carte_visu.png
   :alt: Rendu d'une section de type "Carte"
   :align: center

   Rendu d'une section de type "Carte"

Panoramax
""""""""""""

.. figure:: ../_static/images/django/config_bloc_panoramax.png
   :alt: Édition d'une section de type "Panoramax"
   :align: center

   Édition d'une section de type "Panoramax"

.. figure:: ../_static/images/django/config_bloc_panoramax_visu.png
   :alt: Rendu d'une section de type "Panoramax"
   :align: center

   Rendu d'une section de type "Panoramax"

Iframe
""""""""""""

.. figure:: ../_static/images/django/config_bloc_iframe.png
   :alt: Édition d'une section de type "Iframe"
   :align: center

   Édition d'une section de type "Iframe"

.. figure:: ../_static/images/django/config_bloc_iframe_visu.png
   :alt: Rendu d'une section de type "Iframe"
   :align: center

   Rendu d'une section de type "Iframe"

Booléens
""""""""""

.. figure:: ../_static/images/django/config_bloc_booleen.png
   :alt: Édition d'une section de type "Booléens"
   :align: center

   Édition d'une section de type "Booléens"

.. figure:: ../_static/images/django/config_bloc_booleen_visu.png
   :alt: Rendu d'une section de type "Booléens"
   :align: center

   Rendu d'une section de type "Booléens"

Graphique radar
""""""""""""""""

.. figure:: ../_static/images/django/config_bloc_graphiqueradar.png
   :alt: Édition d'une section de type "Graphique radar"
   :align: center

   Édition d'une section de type "Graphique radar"

.. figure:: ../_static/images/django/config_bloc_graphiqueradar_visu.png
   :alt: Rendu d'une section de type "Graphique radar"
   :align: center

   Rendu d'une section de type "Graphique radar"

Graphique de distribution
""""""""""""""""""""""""""

.. figure:: ../_static/images/django/config_bloc_graphiquedistrib.png
   :alt: Édition d'une section de type "Graphique de distribution"
   :align: center

   Édition d'une section de type "Graphique de distribution"

.. figure:: ../_static/images/django/config_bloc_graphiquedistrib_visu.png
   :alt: Rendu d'une section de type "Graphique de distribution"
   :align: center

   Rendu d'une section de type "Graphique de distribution"

Graphique en barre
"""""""""""""""""""

.. figure:: ../_static/images/django/config_bloc_graphiqueenbarre.png
   :alt: Édition d'une section de type "Graphique en barre"
   :align: center

   Édition d'une section de type "Graphique en barre"

.. figure:: ../_static/images/django/config_bloc_graphiqueenbarre_visu.png
   :alt: Rendu d'une section de type "Graphique en barre"
   :align: center

   Rendu d'une section de type "Graphique en barre"

Tableau de champs
"""""""""""""""""""

.. figure:: ../_static/images/django/config_bloc_tableauchamps.png
   :alt: Édition d'une section de type "Tableau de champs"
   :align: center

   Édition d'une section de type "Tableau de champs"

.. figure:: ../_static/images/django/config_bloc_tableauchamps_visu.png
   :alt: Rendu d'une section de type "Tableau de champs"
   :align: center

   Rendu d'une section de type "Tableau de champs"

Texte
""""""""

.. figure:: ../_static/images/django/config_bloc_texte.png
   :alt: Édition d'une section de type "Texte"
   :align: center

   Édition d'une section de type "Texte"

.. figure:: ../_static/images/django/config_bloc_texte_visu.png
   :alt: Rendu d'une section de type "Texte"
   :align: center

   Rendu d'une section de type "Texte"

