======================
Plateforme TerraVisu 
======================

TerraVisu 
==========

L’application cartographique **TerraVisu** permet de manipuler un ensemble de données relatives aux différents champs de l’action publique : démographie, habitat, patrimoine, mobilité, environnement.

**TerraVisu** propose des outils d’observation et d’analyse pour comprendre l’évolution de vos territoires.

Vous voulez tester par vous-même? `Une instance de démonstration est accessible ici <https://demo-terravisu-territoires.makina-corpus.com/>`_ !

**Résumé des fonctionnalités :**

* Naviguer dans l'interface cartographique
* Intéragir avec les couches (descriptif, filtres, table attributaire, transparence, zoom sur l'emprise, synthèse statistique)
* Interroger les objets géographiques (infobulle au survol, fiche descriptive)
* Afficher des fonds de cartes
* Utiliser les outils de navigation (recherche dans les données/lieux, gestion du zoom, orientation de la carte..) 
* Exporter et partager les cartes (impression PDF, partage de la carte sur les réseaux sociaux)

Les principales fonctionnalités
===============================

L'interface cartographique
------------------------------

L'interface cartographique est décomposée en 4 parties :

* Les vues : à gauche, le panneau des vues permet d'organiser les couches par grande famille ou thématique
* L'arbre des couches : entre les vues et la carte, l'arbre des couches permet d'afficher, de rechercher une couche et de filtrer les données à voir sur la carte
* La carte : au centre, un fond de plan cartographique sur lequel se superposent des données
* Les outils de navigation : à droite, se trouvent les outils incontournables d'une application cartographique (zoom, orientation) mais aussi d'autres outils additionnels comme le retour à l'emprise initiale, le changement de fond de plan, l'impression et le partage de la carte

**Exemple**

.. image :: ../_static/images/visu/visu_interfacecarto.png

Le panneau latéral gauche
~~~~~~~~~~~~~~~~~~~~~~~~~~


Les vues
^^^^^^^^^

Les couches sont réparties dans des vues et reflètent des thématiques ou des applications métier. 

Les vues sont représentées par des pictogrammes dans le bandeau latéral gauche. 

.. image :: ../_static/images/visu/visu_vue.png
  :width: 200

Pour changer de vue, cliquez sur le pictogramme concerné.

.. note::
	Chaque vue est indépendante et il n'est pas possible d'afficher deux vues à la fois. 
	Cela signifie qu'en cliquant sur une autre vue, la carte change.

Les menus supplémentaires
^^^^^^^^^^^^^^^^^^^^^^^^^^

Depuis le panneau latéral des vues, il est possible de rajouter des boutons renvoyant vers des menus/sites supplémentaires. Cet ajout est à réaliser dans `le module de configuration <https://terravisu.readthedocs.io/en/latest/user_manual/module_configuration.html#entree-de-menus-supplementaires>`_

**Exemple de sites externes**

.. image :: ../_static/images/visu/visu_sitesexternes.png

.. note::
	Il est possible de `définir le lien des fiches détaillées <https://terravisu.readthedocs.io/en/latest/user_manual/module_configuration.html#les-fiches-detaillees>`_ en entrée de menu supplémentaire.

Le bouton Informations
^^^^^^^^^^^^^^^^^^^^^^

**Bouton de la pop-up**

.. image :: ../_static/images/visu/visu_popup_informations_button.png

**Pop-up par défaut**

.. image :: ../_static/images/visu/visu_popup_informations.png

Le bouton de connexion/déconnexion
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

**Bouton de connexion**

.. image :: ../_static/images/visu/visu_login.png

**Bouton de déconnexion**

.. image :: ../_static/images/visu/visu_logout.png

**Exemple de fenêtre de connexion**

.. image :: ../_static/images/visu/visu_login_popup.png

Les données géographiques
-----------------------------

Les données géographiques sont organisées dans des couches qui rassemblent des entités de même nature. Chaque couche de carte permet d'afficher et d'utiliser un jeu de données SIG spécifique.

**TerraVisu** dispose d'un arbre des couches sur lequel une série d'outils permet d'agir sur les différentes couches de données visibles.

Au niveau d'une couche de données, vous pouvez ainsi activer les fonctionnalités suivantes :

* Afficher/masquer la couche
* Afficher/masquer le panneau d'informations de la couche
* Afficher/masquer la table attributaire
* Afficher/masquer le panneau de filtres
* Afficher/modifier la liste des filtres appliqués
* Afficher le widget de synthèse
* Afficher du contenu provenant d'une application externe (graphiques par exemple)
* Zoomer sur son étendue spatiale
* Changer son opacité


.. image :: ../_static/images/visu/visu_interfacecarto_couche.png
  :width: 300

L'arbre des couches
~~~~~~~~~~~~~~~~~~~~~~~~~

Les données sont agencées de manière personnalisée dans l'arbre des couches.

Vous pouvez créer autant de grandes catégories et de sous-catégories de groupes de données que vous le souhaitez.

Dans le cas où il y aurait un grand nombre de couches dans l'arbre, vous pouvez utiliser la barre de recherche présente en haut du panneau pour filtrer une couche par son nom.

.. note::

  Le filtrage de couche ne peut se faire que dans la vue en cours.

**Exemple de barre de filtre**

.. image:: ../_static/images/visu/visu_filtre_arbrecouches.gif
  :width: 200
  :alt: Filtre dans l'arbre des couches

Gestion des groupes de couches
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

Les groupes permettent d'organiser les couches par thématique et peuvent être ouverts ou repliés afin de faciliter la navigation dans l'arbre des couches.

Pour chaque groupe, l'interface permet :

* d'afficher son nom complet ;
* de connaître le nombre total de couches qu'il contient ;
* de connaître le nombre de couches actuellement activées.

Le compteur permet ainsi d'identifier rapidement les couches actives d'un groupe, y compris lorsque celui-ci est replié.

Les couches d'un groupe peuvent être activées ou désactivées individuellement. Une action au niveau du groupe permet également de **désactiver en une seule fois toutes les couches actives du groupe**.

**Exemple d'un arbre de couche**

.. image:: ../_static/images/visu/visu_arbrecouches.png
  :width: 200
  :alt: Gestion des groupes de couches

.. note::

  Lorsqu'un groupe contient une couche activée par défaut, celui-ci est automatiquement ouvert afin de rendre visible la couche concernée.

L'affichage de la couche
~~~~~~~~~~~~~~~~~~~~~~~~~

Pour activer/désactiver une couche cliquez sur le curseur à gauche du nom.

La légende
^^^^^^^^^^

La légende
^^^^^^^^^^

Lorsque les couches activées disposent de légendes, celles-ci s'affichent dans la partie inférieure droite de la carte. Elles permettent de comprendre la représentation cartographique des données (couleurs, symboles, classes de valeurs, etc.).

Il est possible de masquer temporairement les légendes afin
de libérer de l'espace sur la carte.

Pour cela, cliquez sur le bouton :guilabel:`Masquer la légende` situé dans la barre des outils de navigation, en bas à droite de la carte. Cliquez de nouveau sur ce bouton pour les réafficher.

Le masquage des légendes n'a aucune incidence sur l'affichage des couches cartographiques.

**Exemple de légende disponible**

.. image:: ../_static/images/visu/visu_legende.png
    :width: 49 %
.. image:: ../_static/images/visu/visu_legendemasquee.png
    :width: 49 %

La configuration de la légende s’effectue depuis `l'outil administration <https://terravisu.readthedocs.io/en/latest/user_manual/admin_user_guide.html#onglet-legendes>`__

Le panneau de métadonnées
~~~~~~~~~~~~~~~~~~~~~~~~~~
Il est possible d'associer du contenu informatif à chaque couche. Ce contenu est mis à disposition de l'utilisateur via un panneau dédié, configurable dans `l'outil administration <https://terravisu.readthedocs.io/en/latest/user_manual/admin_user_guide.html#metadonnees>`__ de la plateforme **TerraVisu**.

**Exemple de panneau de métadonnées**

.. image :: ../_static/images/visu/visu_infos.png

La table attributaire
~~~~~~~~~~~~~~~~~~~~~~~

La table attributaire de **TerraVisu** propose les fonctionnalités suivantes :

* Visualiser le nombre total de lignes
* Afficher le nombre de lignes sélectionnées
* Afficher le nombre de lignes filtrées
* Afficher uniquement les lignes sélectionnées
* Zoomer sur l’emprise géographique des entités sélectionnées
* Ouvrir la mini-fiche d’une entité
* Trier les données selon une ou plusieurs colonnes
* Filtrer les données en fonction de l’emprise courante de la carte
* Comparer jusqu’à trois entités sur une vue détaillée
* Exporter les données (formats CSV et Excel)
* Afficher ou masquer des colonnes
* Agrandir ou réduire l’affichage de la table

.. note::
    La table attributaire est synchronisée avec la carte interactive.

    La sélection d’une entité dans la table entraîne :

    * sa mise en évidence sur la carte
    * un recentrage et un zoom sur son emprise

**Exemple d'une table attributaire**

.. image :: ../_static/images/visu/visu_table.png

Une fois la table exportée, vous pouvez travailler vos données avec votre tableur habituel et créer des graphiques, des tableaux dynamiques croisés, etc., depuis votre ordinateur.

**Exemple de sélection d'entités pour comparaison**

.. image :: ../_static/images/visu/visu_comparaison.png

Il est possible de sélectionner jusqu’à trois entités dans la table attributaire afin de comparer leurs attributs. Pour accéder à la page de comparaison, cliquez sur le bouton « Comparer ces données ».

Le filtrage des données
~~~~~~~~~~~~~~~~~~~~~~~~~~

Un jeu de données peut être filtré par ses données attributaires, c’est à dire des informations textuelles qui décrivent les caractéristiques diverses (géographiques, alphanumériques, etc.). 

Les éléments qui ne correspondent pas au filtre sont cachés et la carte est alors mise à jour.

**Exemple de filtres disponibles**

.. image :: ../_static/images/visu/visu_filtre.png
  :width: 200

Les filtres peuvent prendre plusieurs formes (case à cocher, intervalle de valeurs, curseur, champ recherche avec autocomplétion, etc.) et sont paramétrables dans `l'outil administration <https://terravisu.readthedocs.io/en/latest/user_manual/admin_user_guide.html#onglet-filtre>`__.

Les widgets
~~~~~~~~~~~~

Les widgets permettent de synthétiser, sous forme de tableaux et de graphiques dynamiques, des indicateurs utiles à l’analyse d’une couche de données. Les informations affichées se mettent automatiquement à jour en fonction des objets présents dans l’emprise spatiale courante ou dans une zone géographique fixe définie lors de la configuration de la couche dans l’outil d’administration.

Pour afficher les widgets, cliquez sur l’icône située à côté du bouton « Zoomer sur la couche ». Les widgets apparaissent alors dans le panneau situé à droite de l’écran.

.. figure:: ../_static/images/visu/visu_widget_bouton.png
   :alt: Bouton d'un widget depuis une couche

   Bouton d'un widget depuis une couche

.. figure:: ../_static/images/visu/visu_widget.png
   :alt: Exemple du rendu d'un widget

   Exemple du rendu d'un widget

Les données à afficher dans le widget sont définies par l’utilisateur dans `l'outil administration <https://terravisu.readthedocs.io/en/latest/user_manual/admin_user_guide.html#onglet-widget>`__.

Le zoom sur l'étendue spatiale
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Cet outil permet de zoomer sur l'étendue spatiale d'une couche activée. Le zoom est particulièrement utile lorsque l'on souhaite voir l'emprise géographique des éléments filtrés d'une couche.

**Exemple d'un zoom**

.. image:: ../_static/images/visu/visu_zoom_extent.gif
   :alt: Zoom sur l'emprise spaiale d'une couche
   :align: center

La modification de l'opacité 
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Pour changer l'opacité d'une couche, cliquez sur les trois petits points horizontaux à côté de l'outil filtre.

Faites glisser le curseur de droite à gauche pour modifier le pourcentage de transparence.

**Exemple de transparence sur la couche des lignes de bus**

.. image :: ../_static/images/visu/visu_transparence.png
  :width: 300

Les inclusions/contenus externes associés
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Des contenus configurés depuis une application externe, notamment des graphiques, peuvent être ajoutés à une couche. Un pictogramme et un libellé, paramétrables depuis `l'outil administration <https://terravisu.readthedocs.io/en/latest/user_manual/admin_user_guide.html#onglet-inclusions>`__, permet d'identifier chacun d'entre eux dans la liste des informations et outils disponibles sur la couche.

**Exemple de graphique**

.. image :: ../_static/images/visu/visu_graphique.png

Les intéractions avec les données affichés sur la carte
---------------------------------------------------------

Il est possible d’interagir avec les objets affichés sur la carte, dès lors que les couches ont été configurées dans `l'outil administration <https://terravisu.readthedocs.io/en/latest/user_manual/admin_user_guide.html#onglet-fenetre-au-survol>`__ pour inclure les infobulles (fenêtre au survol) ou les mini-fiches (clic).

La mini-fiche
~~~~~~~~~~~~~~~~~~~~~~~

Les informations relatives aux données sont présentées dans une fiche à droite de l'écran. Cette fiche apparaît **au clic** de l’objet cartographique.

**Exemple de fiche descriptive pour une station du métro toulousain**

.. image :: ../_static/images/visu/visu_minifiche.png
  :width: 300

Depuis `l'outil administration <https://terravisu.readthedocs.io/en/latest/user_manual/admin_user_guide.html#onglet-mini-fiche>`__, vous pouvez personnaliser la fiche de manière avancée, en y intégrant du texte, des images ou des graphiques intéractifs pour enrichir le rendu. 

Il n'y a pas de limite au contenu de la fiche tant que l'information est disponible. La fiche peut contenir des liens vers des sites web et des mails. 

Signalements
^^^^^^^^^^^^^

La fonctionnalité de **signalements** permet aux utilisateurs connectés de suggérer des corrections sur les informations attributaires d’une entité d’une couche (telles que le nom, la nature, les coordonnées, etc.), ainsi que sur sa localisation géographique. Il est possible d'ajouter des documents tels que des photos ou des plans en pièce-jointe ou de rédiger un commentaire libre.

.. note::

   - Si un signalement a déjà été réalisé sur l'entité sélectionnée, un pictogramme apparait en haut de la mini-fiche (ex : 12 signalements en cours)
   - Si l’utilisateur est connecté, qu’il peut visualiser la couche et que celle-ci est `configurée avec un formulaire de signalement <https://terravisu.readthedocs.io/en/latest/user_manual/admin_user_guide.html#onglet-signalements>`_, le bouton **« Signaler une anomalie »** apparaît dans la mini-fiche de l'entité.
   - Lorsque l’utilisateur clique sur le bouton **« Signaler une anomalie »**, le formulaire s’affiche.

   .. image:: ../_static/images/visu/visu_signalement3.png
      :width: 250

   .. image:: ../_static/images/visu/visu_signalement.png
      :width: 250

   .. image:: ../_static/images/visu/visu_signalement2.png
      :width: 200


L'infobulle au survol
~~~~~~~~~~~~~~~~~~~~~~~~

Une information résumée de la donnée, sous la forme d'une infobulle, est disponible **au survol** des objets cartographiques. Cette infobulle est configurable depuis `l'outil d'administration <https://terravisu.readthedocs.io/en/latest/user_manual/admin_user_guide.html#onglet-fenetre-au-survol>`__.

**Exemple d'infobulle sur une station de métro toulousain**

.. image :: ../_static/images/visu/visu_infobulle.png
  :width: 400

Le contenu de l'infobulle est entièrement personnalisable dans `l'outil d'administration <https://terravisu.readthedocs.io/en/latest/user_manual/admin_user_guide.html#onglet-fenetre-au-survol>`__ et peut comprendre toutes les informations que vous souhaitez.

Les outils de navigation standards
-----------------------------------

**TerraVisu** dispose des contrôles classiques de navigation :

* Recherche de lieux/adresse et dans les données actives
* Retour à l'emprise d'origine
* Gestion du zoom
* Réorientation de la carte
* Gestion des fonds de carte
* Impression vers PDF
* Partage de la carte / encapsulation

**Barre de navigation à droite sur la carte**

.. image :: ../_static/images/visu/visu_outilnavigation.png
  :width: 50

Quelques uns de ces outils de navigation sont détaillés ci-après.

La recherche sur la carte
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

La recherche sur la carte est accessible depuis l'outil :guilabel:`Loupe`. Un clic sur cet outil ouvre une **barre de recherche située en haut et au centre de la carte**.

Cette barre permet d'effectuer deux types de recherche :

* une **recherche de lieu ou d'adresse**, à partir du service de recherche géographique `Nominatim <https://nominatim.org/>`_
* une **recherche dans les champs textuels des couches activées** dans la vue. Il est par exemple possible de rechercher une parcelle à partir du nom de son propriétaire.

La recherche affiche jusqu'à **10 résultats**, classés selon leur pertinence par rapport aux termes saisis.

La recherche d'un **lieu ou d'une adresse est disponible indépendamment des couches activées** dans la vue. Il n'est donc pas nécessaire d'activer une couche pour rechercher et localiser un lieu ou une adresse sur la carte.

**Exemple de recherche**

.. image :: ../_static/images/visu/visu_recherche.png

Recherche dans les couches activées
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

Lorsqu'un résultat correspond aux attributs d'une couche activée, sa sélection permet :

* de zoomer sur l'objet correspondant 
* de sélectionner et mettre en surbrillance l'objet sur la carte 
* d'ouvrir sa mini-fiche, si celle-ci est `configurée <https://terravisu.readthedocs.io/en/latest/user_manual/admin_user_guide.html#onglet-mini-fiche>`_

Recherche d'un lieu ou d'une adresse
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

La recherche de lieu ou d'adresse fonctionne indépendamment des couches présentes sur la carte : **aucune couche n'a besoin d'être activée pour l'utiliser**.

Lorsqu'un résultat de ce type est sélectionné, la carte est automatiquement centrée et zoomée sur l'emprise géographique correspondante. Contrairement à une recherche effectuée dans les attributs d'une couche, aucun objet n'est sélectionné et aucune mini-fiche n'est ouverte.

Le retour à l'emprise d'origine
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Pour revenir à l'emprise initiale du projet, cliquez sur l'icône en forme de maison.

.. image:: ../_static/images/visu/visu_retouremprise.png

Sélection d'emprise cartographique
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Lorsque plusieurs emprises cartographiques sont configurées dans une vue, un sélecteur de territoires permet de naviguer rapidement entre les différentes zones géographiques.

Cliquez sur le territoire souhaité pour recentrer automatiquement la carte sur l'emprise correspondante.

.. image:: ../_static/images/visu/visu_emprise.png

La gestion des fonds de carte
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Plusieurs fonds de cartes sont disponibles par défaut et vos propres fonds de carte peuvent être ajoutés depuis l'`outil d'administration <https://terravisu.readthedocs.io/en/latest/user_manual/admin_user_guide.html#liste-des-fonds-de-carte>`__ 

.. image:: ../_static/images/visu/visu_fonddecarte.png

L'impression de la carte au format PDF
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Le composeur d’impression de TerraVisu permet de générer un export PDF de la carte affichée à l’écran. 

.. image:: ../_static/images/visu/visu_impression.png


L’outil offre plusieurs options de personnalisation du template d'impression défini afin d’adapter la mise en page aux besoins de l’utilisateur :

* Choix de la disposition du document (portrait ou paysage)
* Ajout d’un titre dynamique, avec paramétrage de la taille et de l’alignement (gauche, centre, droite)
* Intégration du logo prédefini dans l’en-tête, avec possibilité de définir sa position (au-dessus, à gauche ou à droite)
* Activation des éléments cartographiques tels que l’échelle et les attributions
* Possibilité de définir des bordures arrondies

**Exemple du composeur d'impression**

.. image :: ../_static/images/visu/visu_impression.png

Le partage de la carte
~~~~~~~~~~~~~~~~~~~~~~~~~~

Le bouton de partage de carte permet :

* de partager un hyperlien avec plusieurs options 
* de générer le code d’une ``iframe``

.. image :: ../_static/images/visu/visu_partage.png

Lien direct
^^^^^^^^^^^^^

Le partage de lien direct permet de générer un hyperlien afin de partager une carte et son contexte de consultation.

Plusieurs options de partage sont disponibles :

* Conserver la position et le niveau de zoom sur la carte.
* Conserver les couches activées.
* Afficher l'arbre des couches, sinon il sera rétracté.
* Conserver le fond de carte utilisé au moment du partage.

Lorsque les couches activées sont conservées, le lien permet
également de restituer leur contexte de consultation :

* L'opacité des couches.
* Les filtres appliqués.
* L'affichage de la table attributaire.
* L'affichage des widgets de synthèse dynamique.
* Les mini-fiches ouvertes.

Dans le cas d'une vue de type storytelling, l'étape de
consultation est également conservée dans le lien.

Une fois les options choisies, cliquez sur :guilabel:`Copier`
afin de copier le lien généré dans le presse-papier.

Les liens de partage utilisent un format d'URL compact et
lisible, intégrant les différents paramètres de consultation.
Les liens générés avec les anciennes versions de TerraVisu
restent compatibles.

**Exemple de partage d'hyperlien**

.. image:: ../_static/images/visu/visu_partage_contexte.png

L'exemple ci-dessous illustre le partage d'une carte avec
une couche activée, une opacité personnalisée, un filtre
sur le département des Alpes-Maritimes, une table attributaire, un widget de synthèse dynamique et une mini-fiche ouverte.

.. image:: ../_static/images/visu/visu_partage_carte.png

.. tip::

   Cette fonctionnalité permet de partager une analyse
   cartographique avec un autre utilisateur, sans que celui-ci ait à reconfigurer les couches, les filtres et les outils de consultation.

Iframe
^^^^^^^

La génération du code de l’``iframe`` se met à jour en temps réel au fur et à mesure que les options changent.

Il est possible de définir la taille de l’``iframe`` en renseignant sa largeur et sa hauteur.

Le bouton :guilabel:`Prévisualiser` permet d’obtenir un aperçu du rendu de la page TerraVisu qui sera encapsulée dans un site tiers.

**Exemple d'encapsulation**

.. image :: ../_static/images/visu/visu_encapsulation.png

La gestion du zoom
~~~~~~~~~~~~~~~~~~

Les boutons de contrôle du zoom sont situés en bas à droite
de la carte.

Pour zoomer sur la carte, utilisez la molette de la souris
vers l'avant ou cliquez sur le bouton :guilabel:`+`.

Pour dézoomer, utilisez la molette de la souris vers l'arrière
ou cliquez sur le bouton :guilabel:`-`.

.. image:: ../_static/images/visu/visu_zoom.png

Vue Globe
~~~~~~~~~

La vue Globe permet de représenter la carte sous la forme
d'un globe terrestre plutôt que d'une carte plane.

Pour activer cette représentation, cliquez sur l'icône en forme de globe située en bas à droite de la carte, sous les boutons de contrôle du zoom.

.. image:: ../_static/images/visu/visu_globe.png

Cette fonctionnalité permet notamment de faciliter l'exploration des données à l'échelle mondiale et la navigation entre des territoires géographiquement éloignés.

.. image:: ../_static/images/visu/visu_globe2.png

Cliquez de nouveau sur ce bouton pour revenir à une
représentation plane de la carte.

Les outils de navigation optionnels
-----------------------------------

Déclarations
~~~~~~~~~~~~~~~

L'outil de **déclarations** permet aux utilisateurs de faire des remontées d'informations sur la carte.

.. image:: ../_static/images/visu/visu_declaration.png

.. note::

  La définition des champs du formulaire de déclarations est paramétrable depuis le `module de configuration <https://terravisu.readthedocs.io/en/latest/user_manual/module_configuration.html#configurations-des-declarations>`__.

   .. image:: ../_static/images/visu/visu_outilnavigation_declaration.png
      :width: 50

   .. image:: ../_static/images/visu/visu_outilnavigation_declaration2.png
      :width: 300

   .. image:: ../_static/images/visu/visu_outilnavigation_declaration3.png
      :width: 300

La visualisation en Storytelling
---------------------------------

TerraVisu dispose d'une fonction de Storytelling. C'est une autre forme de visualisation qui est accessible depuis une vue dédiée. Le storytelling comprend du texte et des images qui sont parcourues comme un « slideshow » (diaporama).

Cette fonctionnalité peut servir à la communication ou de manuel d'utilisation.

Le contenu de chaque couche "Story" est à définir depuis `l'outil d'administration <https://terravisu.readthedocs.io/en/latest/user_manual/admin_user_guide.html#id1>`__.

**Exemple de storytelling**

.. image :: ../_static/images/visu/visu_storytelling.png

