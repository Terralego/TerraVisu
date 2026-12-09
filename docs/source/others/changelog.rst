==========
Changelog
==========

2026.11.00+dev  (XXXX-XX-XX)
----------------------------

**Improvements:**

- (Config) Change Text field in sheet block to rich text field with TinyMCE
- (Front) Main map now runs on MapLibre 5 instead of Mapbox GL
- (Front) Layers state (active layers, opacity, filters, widgets, table, details, story step,
  highlights, base layer) now lives in a single store driving the map, the layers tree and the URL;
  map layers, clusters, pie charts and highlights are rendered declaratively from it
- (Front) New shorter and readable share URLs: ``#map=…&basemap=…&layers=<layer>:o50:t:w0:f(prop=a|b):d(<id>)&story=<step>``
  carrying each active layer with its opacity, table, widgets, filters and opened feature details;
  old URLs referencing layer ids are still understood
- (Front) Map glyphs are served from the smp-noto-glyphs package


2026.11.00      (2026-11-19)
----------------------------

**Security**

- Fix default elasticsearch environment variable to prevent java4shell issue

**Bugfix:**

- Fix reversion that permit storing data which cannot be indexed in ES.


2026.10.01      (2026-10-20)
----------------------------

**New features:**

- Add support for multiple extents (Territories selector)
- (Admin) Add a "multiple extents" in view form
- (Admin) Preview a file before importing it: fields, sample features and map of the data, with a new "Geo file" source type (GeoPackage, Shapefile, GeoJSON) and the choice of the GeoPackage layer
- (Admin) Download the original file of a file source
- (Admin) Follow the progress of a source refresh in its report tab
- (Admin) New layout modern layout with filters upfront, a real dashboard and several UX improvements
- (Front) Legends are grouped by layer and can be hidden
- (Front) Map side panels open full screen on mobile
- (Config) Add IFRAME type to block sheet

**Tooling**

- (Front) Migrate front-end tooling to Vite + vitest + oxlint
- (Admin) Migrate admin tooling to Vite + vitest + oxlint, on Node 24
- (Admin) Upgrade dependencies and maplibre-gl to 6, remove the Elasticsearch client

**Improvements:**

- Split the view API so that layers are loaded on demand, large views open much faster
- (Front) total rewrite of map controls, now based on MUI and using React Portals for performance
- (Front) Filter autocompletion searches as you type and finds values on layers with more than 10,000 features
- (Front) View selector sidebar is now based on MUI, reusing theme colors and providing a more accessible experience
- (Admin) Maps now use MapLibre
- (Admin) New JSON editor which works more reliably

**Bugfix:**

- Logging out of the admin or the front when logged in /config didn't work
- (Front) An unconfigured map tools group no longer shows an empty button
- (Front) Print title had a black background
- (Front) Sharing an URL with private layer could crash the app
- (Front) Loading the app from another URL than `view` could cause the CSS to not load properly
- (Admin) Colours picked for a palette lost their transparency
- (Front) Mini-sheet icon in table was not shown as selected for a layer in a sub-group
- (Front) Zoom control and attribution moved when the table or the mini-sheet opened
- (Front) Details panel and table stayed open when their layer was turned off
- (Front) Some generated legends of a layers tree node were missing
- (Front) Pie chart markers ignored the zoom range and interactions of their layer
- (Front) Layers tree logo could overflow its panel
- (Front) Opening the details of a feature crashed the app when reporting was active
- (Front) Highlighted feature was drawn below its layer
- (Front) Print header image was blurry and could prevent the export
- (Front) A layer shared by URL in a by-variable group was replaced by the group's default layer
- (Admin) Expired session crashed the app instead of going back to the login form
- (Admin) Uploading a too large file showed no explicit error message
- (Admin) Unique identifier field could not be chosen when the source fields were not detected


2026.10.00      (2026-10-07)
----------------------------

**Improvements:**

- Add referrer tag to prevent 403 errors with OSM tiles

**Documentation:**

- Update python version for Read the Docs - (ref #1340)


2026.08.00      (2026-08-14)
----------------------------

**New features:**

- Add option to collapse layer groups by default
- Add an API to search, filter and analyse layer features
- (Admin) Add a discretization editor with palettes and previews
- (Admin) Support GeoPackage sources
- (Front) New search UI, using ElasticSearch for now but designed to work with GeoAPI

**Improvements:**

- (Front) Improve layers tree groups behaviour and design
- (Admin) Improve view edit form and layer tree
- Add a k-means discretization method for layer styling

**Bugfix:**

- (Admin) Fix renaming layer in tree not updating the layer label on the front

**Documentation:**

- Icons, search bar, group layer's management and discretization improvements (ref #1321)

2026.07.00      (2026-07-31)
----------------------------

**New features:**

- Manage icons in a dedicated view, shared across all layers instead of per-layer
- Add a customizable SVG icon picker in layer styles


**Improvements:**

- (Admin) Allow variable type for extrusion base height in layer style


2026.06.00      (2026-06-16)
----------------------------

**Improvements:**

- Add option to configure chart in widget and sheet configuration (ref #1260)

**Documentation:**

- Add doc about charts in widget and sheet configuration (ref #1260)


2026.02.00      (2026-02-02)
----------------------------

**New features**

- Create Detailed Sheet configuration in Admin

**Improvements:**

- Remove legacy Share Control + Table UI improvements by @Bo-Duke in #1079
- Add options to PDF export dialog
- Add basemap to Share, fixes on PDF export
- Datatable extent filter fix by @Bo-Duke in #1070
- Fix new Datatable + remove old implementation of datatable
- Replace Blueprint's datatable with MUI + Tanstack table
- Add worker autoscale for celery


2025.12.00      (2025-12-10)
----------------------------

**New features**

- Add API endpoints and backend for Report and Declarations functionalities (for users to provide feedback about data layers)
- Ability to change user password in admin

**Performances**
- Improve source listing by view to speed up map view.

**Documentation:**

- Update doc with new features (ref #894)

**Bugfix:**

- Fix debug user form


2025.07.00.pre1 (2025-07-11)
----------------------------

**New features**

- Show application screen splash
- Configure layers to compare features in external tool

**Improvements:**

- Update to python 3.12

**Documentation:**

- Add sphinx_immaterial theme
- Improve README.md


2024.06.0      (2024-06-21)
---------------------------

**New features**

- Configure data source refresh report, at each refresh or periodically.


2024.02.7      (2024-02-15)
---------------------------

**Bugfix:**

- Fix source status sort in admin
- WMTS sources are exclude from filtering by status in admin


2024.02.6      (2024-02-06)
---------------------------

**Improvements:**

- Sources in admin can now be sorted / filtered by status and layers count


2024.02.5      (2024-02-06)
---------------------------

**Improvements:**

- Sources in admin can now be sorted / filtered by model type and update date


2024.02.4      (2024-02-05)
---------------------------

**Improvements:**

- Add source layers in admin list
- Add source status and report status filter in admin
- Add new source status, "In Progress"
- Add author to Source, auto linked at creation
- Add info tab to source details

**Documentation:**

- Add configuration dashboard doc

**Bugfix:**

- Admin : Fix widgets form crashing on existing widget-less layers


2024.02.3      (2024-02-02)
---------------------------

**Breaking changes**

- To access new debug panel, you should add 'debug' exception in nginx configuration file.

**Improvements:**

- Split Config dashboard debug entries in another /debug/ panel.


2024.02.2      (2024-02-01)
---------------------------

**Improvements:**

- Switch from django-grappelli to django-admin-interface for config dashboard
- Improve config dashboard


2024.02.1      (2024-02-01)
---------------------------

**New features :**

- Admin interface for widgets configuration (admin)
- Widgets can now have an icon and a title (admin & front)
- Widgets can be limited to a specified bbox (admin & front)
- Option to deactivate search in layers (config & front)

**Bug fixes :**

- Fix build non-split for CSS overrides


2024.01.1      (2024-01-22)
---------------------------

**Improvements:**
- Terra-front is now part of Visu-front

**New features:**
- Support for layers grouped by variables (admin & front)

**Bug fixes:**
- New icon for layer's informations (front)
- Fix piecharts going over legends (front)
- Remove options to display labels on secondary styles (admin)


2024.01.0      (2024-01-12)
---------------------------

**Improvements:**

- Backend preparation to group layer by variables


2023.11.2      (2023-11-22)
---------------------------

**Improvements:**

- Tooltips added to buttons without text in admin


2023.11.1      (2023-11-20)
---------------------------

**New features**

- Ability to manage and use permanent access token to auto login.


2023.11.0      (2023-11-16)
---------------------------

**Improvements:**

- Layers information popup now renders HTML content (front)
- Improvements on source list and report tab (admin)


**Bugfix**

- Fix admin's layerlist filter on view (#458)
- Fix admin layout issues


**New features**

- Embed dialog (admin and front)
- Label option on polygon, line and circle layers (admin and front)


2023.10.7      (2023-10-25)
---------------------------

**Improvements:**

- Enable sentry in frontend and admin, configuration with new environment variables (cf. doc)
- Remove logo from pdf print (#394)
- Add some color to login/logout button to improve login status visibility.


**Bugfix**

- Fix data tab being empty on datasource edit page (#410)


2023.10.6      (2023-10-24)
---------------------------

**Bugfix**

- Search control is now above legends and other map controls (#413)
- Map style is now correctly set at layer creation (#349)
- WMTS source group access is now working (no public by default) (#406)


2023.10.5      (2023-10-16)
---------------------------

**New features:**

- It is now possible to configure a legend for wmts sources

**Bugfix**

- Fix elasticsearch index type error on json data type


2023.10.4      (2023-10-11)
---------------------------

**Bugfix**

- Fix missing translation for label in search control results
- Fix map base layer labels and selection by URL


2023.10.3      (2023-10-11)
---------------------------

**Bugfix**

- Fix new search location feature usage


2023.10.2      (2023-10-06)
---------------------------

**Bugfix**

- Check if report existing to update it when celery task fail
- Source auto refresh exclude PENDING source now


2023.10.1      (2023-10-01)
---------------------------

**Improvements:**

- Ability to go on direct view with base layer defined by ID


2023.10.0      (2023-1-02)
---------------------------

**New features:**

- Add search providers configuration to improve search locations

**Improvements:**

- Improve frontend translations
- Disable errors in console when style image already loaded


2023.9.0       (2023-09-28)
---------------------------

**Bugfix**

- Increase max body size for upload files


2023.8.4       (2023-08-04)
---------------------------

**New features:**

- Add distance measurement map control (draw on the map and return the distance measured of the drawing)

**Bugfix**

- Allow numbers in source filters


2023.8.3       (2023-08-29)
---------------------------

**Improvements:**

- Optimize source refresh and ES indexation process


2023.8.2       (2023-08-10)
---------------------------

**Improvements:**

- Add close button to partners modal
- Improve source reporting interface in admin

**Bugfix**

- Allow numbers in source filter variables in admin


2023.8.1       (2023-08-03)
---------------------------

**Improvements:**

- Add filter feature for layers tree
- Make some A11y enhancements

**Bugfix**

- Remove legend scaling
- Fix invisible splash-screen catching clicks


2023.7.2       (2023-07-25)
---------------------------

**Improvements:**

- Add icon categorization in layers in admin.

**Bugfix**

- Fix tooltip on menubar in frontend.


2023.7.1       (2023-07-11)
---------------------------

**Improvements:**

- Enable legends for WMTS layers.
- Piecharts are now clickable.
- Piecharts are disabled in extra styles.
- Icons can now be categorized in layer admin.


2023.7.0       (2023-07-03)
---------------------------

**Improvements:**

- Pie charts improvements


2023.6.13      (2023-06-30)
---------------------------

**Bugfix**

- Fix content overflow in storytelling


**Improvements:**

- Pie charts legend definition


2023.6.12      (2023-06-27)
---------------------------

**Bugfix**

- Fix unauthenticated access to Source API endpoint exception.
- Legend title, content and box width are fixed


2023.6.11      (2023-06-23)
---------------------------

**New features:**

- Map visualization with circular diagrams

**Bugfix**

- Fix info content overflow if height taller than window


2023.6.10      (2023-06-22)
---------------------------

**Improvements:**

- Add more options to info content editor in config dashboard


2023.6.9       (2023-06-21)
---------------------------

**Bugfix**

- Fix duplicated legends


2023.6.8       (2023-06-20)
---------------------------

**New features:**

- Allow to define and display pie charts in layer style

**Improvements:**

- Split default info content template in multiple blocks to enhance customization


2023.6.7       (2023-06-19)
---------------------------

**Bugfix**

- Fix upper white ribbon in responsive view
- Use autocomplete field for source in layer secondary style and list filter
- Fix map PDF export
- Fix API filters


2023.6.6       (2023-06-14)
---------------------------

**Improvements:**

- Customize info menu content in config dashboard

**Bugfix**

- Fix restricted menus not showing after login


2023.6.5       (2023-06-14)
---------------------------

**Bugfix**

- Use an autocomplete widget to select source in layer definition in admin (Not limited to 100 elements anymore)


2023.6.4       (2023-06-09)
---------------------------

**Improvements:**

- Ability to define default text for SSO and internal login buttons in frontend and admin


2023.6.3       (2023-06-08)
---------------------------

**Bugfix**

- Fix instance config panel with new dashboard
- Fix user login state after an SSO login in frontend


2023.6.2       (2023-06-07)
---------------------------

**New feature**

- Complete OIDC login feature in frontend and admin

**Improvements:**

- In admin layer style, ability to choose if icon style overlaps or not


2023.6.1       (2023-06-01)
---------------------------

**Improvements:**

- Provide user and initial token in both frontend and admin settings API
- Provide login and logout urls in API settings in case of SSO authentification enabled


2023.5.5       (2023-05-31)
---------------------------

**Improvements:**

- Implement JWT token generation to authenticate through sessions


2023.5.4       (2023-05-30)
---------------------------

**Improvements:**

- Allow icon_allow_overlap in layer admin style definition


2023.5.3       (2023-05-25)
---------------------------

**Improvements:**

- Allow customization by providing var/conf/{static | templates} folders tu override and adding custom files


2023.5.2       (2023-05-17)
---------------------------

**Improvements:**

- Frontend CSS simplified location


2023.5.1       (2023-05-17)
---------------------------

**Bugfix**

- Fix style image already loaded in frontend

**Improvements:**

- Layer legend title is not required anymore


2023.5.0       (2023-05-10)
---------------------------

**Bugfix**

- Fix legend null values in admin


2023.4.9       (2023-04-26)
---------------------------

**Bugfix**

- Prevent deleted style key in admin to keep null value

**Improvements:**

- Increase style categorization from 20 to 100 element max in admin layer style.


2023.4.8       (2023-04-24)
---------------------------

**Bugfix**

- Fix permission management on source list in admin
- Fix regression with style category color picker in admin


2023.4.7       (2023-04-21)
---------------------------

**Bugfix**

- Fix layer duplication and notification in admin


2023.4.6       (2023-04-20)
---------------------------

**Improvements:**

- Layer duplication in admin improved and now made by backend duplication


2023.4.5       (2023-04-20)
---------------------------

**Improvements:**

- Disable autocomplete / autofill on PostGIS source form in admin

**Bugfix**

- Allow PostGIS source form edition in admin without retype password


2023.4.4       (2023-04-19)
---------------------------

**Improvements:**

- Improve admin to define polygons patterns
- Filter frontend with non empty views
- Default view is now the first ordered for an user (authenticated or not)


2023.4.3       (2023-04-13)
---------------------------

**Improvements:**

- Allow to set group access to extra menu items
- Include basic certificates in docker image


2023.4.2       (2023-04-11)
---------------------------

**New features:**

- Allow using style images patterns in polygon advanced styles


2023.4.1       (2023-04-07)
---------------------------

**New Version**

**New Simplified Installation**

**New documentation**

**Bug fixes:**

- Fix and allow date usage in source fields and imported data
- Fix group creation / edition in admin
- Fix LayerTree cache management
- Fix bug when no base layer defined in scene (#109)

**New features:**

- Use icon and patterns in point / polygon styles


**Improvements:**

- Direct use elasticsearch connector for data indexation instead of terra-bonobo-nodes
- Better layer duplication
- Some instance configuration managed in config panel (/config/)

**Maintenance**

- From Python 3.6 to 3.10
- From Django 2.2 to 4.1
- All python packages updated
- Admin node-js from 12 to 18
