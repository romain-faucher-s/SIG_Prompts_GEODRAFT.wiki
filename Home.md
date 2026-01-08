Welcome to the SIG_Prompts_GEODRAFT wiki!


:notebook: [Aide à l'écriture d'une page Wiki](gitlab_wiki_template)

---

Sommaire

[[_TOC_]]

---

# :earth_americas: Projet Géo-IDE

## Vues urbanisées de l'architecture Géo-IDE selon une démarche SOA

[Vues urbanisées de l'architecture Géo-IDE selon une démarche SOA](geoide_projet_vue_urbanisee_soa)

## Principes généraux de conception et d'implémentation dans Géo-IDE

[Principes généraux de conception et d'implémentation dans Géo-IDE](geoide_projet_conception_implementation)

## Politique de gestion des projets Géo-IDE

[Politique de gestion des projets Géo-IDE](geoide_projet_gestion)

# :earth_americas: Infrastructure Geo-IDE : informations générales

## [Liste des organisations](geoide_liste_organisations) utilisatrices de Géo-IDE

## Accompagnement

- [Webstatic : Nos dépôts et leur fonctionnement](webstatics_gsg)
- Gestion des ressources FOAD
  - [Conception et organisation des ressources avec MyScenari](Conception%20et%20organisation%20des%20ressources%20avec%20MyScenari)
  - [Stockage des sources des FOAD géomatiques](Stockage%20des%20sources%20des%20FOAD%20g%C3%A9omatiques)
  - [Gérer parcours et contenu de formation sur SYFOADD](G%C3%A9rer%20parcours%20et%20contenu%20de%20formation%20sur%20SYFOADD)

## Exploitation - MCO

- :cloud: [Infrastructure cloud : URLs des modules et des outils d'administrations](urls_cloud)
- :books: [Documentations utilisateurs en ligne](geoide_doc_utilisateurs)
- :tools: [L'outillage utilisé au PMIRG](outils_pmirg)
- :chart_with_upwards_trend: [Supervision de l'infrastructure Géo-IDE](geoide_supervision)
  - [Faire supervision une application par le PSIN](supervision_psin)
  - [Configurer la supervision sur Kibana](supervision_kibana)
- :bar_chart: Statistiques
  - [Statistiques de consultation de l'infrastructure Géo-IDE (awstats)](geoide_stats_awstats)
  - [Outillage interne de productions de statistiques (EcoSQL,Superset)](geoide_stats_EcoSQL_Superset)
- :massage: [Inventaire des comptes geo-ide et homedirectories existants](inventaire_comptes_entrepots)
- :elephant: [Base de Données Géo-IDE](geoide_db)
- :spider_web: [Services OGC utiles](Services%20OGC%20utiles) {+A enrichir+}
- [Gestion des problèmes CORS](cors_configuration)
- [Glossaire Géo-IDE](Glossaire%20G%C3%A9o-IDE)
- Gestion des comptes Géo-IDE
  - [Création d'un compte Géo-IDE](Cr%C3%A9ation%20d'un%20compte%20G%C3%A9o-IDE)
  - Entrepôt/Géobase centrale [gestion de l'espace de stockage - quotas](gestion_de_l_espace_de_stockage)
  - [Suppression de compte](suppression_de_compte_geoide)
  - [Neutralisation du comte SG](geoide_comptes_neutralisation_sg)
  - [Création d'un compte pour un particulier](geoide_comptes_particulier)
- [Fusion des régions](Fusion%20des%20r%C3%A9gions)
- [Cerbère, Cerbère Bouchon et Kiosque Requêteur](cerbere_cerbere-bouchon_kiosque_requeteur)
- [Suivi des anomalies et évols](pnn)
- [Migration RIE](Migration%20RIE)
- EtaLab, SGMAP, data.gouv ...
- INSPIRE :
  - Interactions avec le geoportail Inspire
- [Outil de validation d'un flux ATOM](https://validator.w3.org/feed/check.cgi?) (_Utile pour vérif technique, mais non officiellement reconnu par la France_)
- Proxy Géomatique
- Archives
  - :key: [~~Obtention et activation de YubiKey pour accès sécurisé intégration/bastions~~](yubikey_activation)

## Recette

### PlateFormes de Test CampToCamp

- [PlateFormes de test mises à disposition par CampToCamp](geoide_dev_C2C_plateforme_test)

### PlateFormes de Recette Centre Serveur (Rundeck)

- [Architecture technique et accès aux PFR](recette_cs_rundeck)
- PlateFormes de Recette Géo-IDE
  - [PROD (PFR)](https://gitlab-forge.din.developpement-durable.gouv.fr/snum/ds/gsg/geo-ide-plateformes-configurations/geo-ide-plateforme-recette/-/blob/master/README.md)
  - [MCO (PFR-01)](https://gitlab-forge.din.developpement-durable.gouv.fr/snum/ds/gsg/geo-ide-plateformes-configurations/geo-ide-plateforme-recette-01/-/blob/master/README.md)
  - [DEV (PFR-02)](https://gitlab-forge.din.developpement-durable.gouv.fr/snum/ds/gsg/geo-ide-plateformes-configurations/geo-ide-plateforme-recette-02/-/blob/master/README.md)

### PlateFormes de Recette ECO4 (offre IaaS)

- [Description générale des plateformes de recette](description_generale_des_plateformes_de_recette)
  - [Description de la pfr_2 pour mise en place des services JMS](description_de_la_pfr_2_pour_mise_en_place_des_services_JMS)
- [Création de l'infrastructure d'une plateforme de recette](creation_de_l_infrastructure_d_une_pfr)
- [Configuration des machines d'une PFR avant son exploitation](configuration_des_machines_d_une_pfr_avant_son_exploitation)
- Récupération et alimentation des données :
  - [Alimentation de la base `geoide`](alimentation_de_la_base_geoide)
  - [Alimentation des fichiers de la `GEOBASE`](alimentation_des_fichiers_de_la_geobase)
  - [Alimentation des fichiers de QGIS Server](alimentation_des_fichiers_de_qgis_server)
  - [Alimentation des fichiers de GeoServer](alimentation_des_fichiers_de_GeoServer)
- [Mise en place des sauvegardes sur les machines](mise_en_place_des_sauvegardes_sur_les_machines)
- [Organisation du code Ansible](organisation_du_code_ansible)
- [Déploiement des applications GéoIDE avec Ansible](deploiement_des_applications_geoide_avec_ansible)
- [Tests des PlateFormes de recette](tests_des_plateformes_de_recette)
- [Test de GI Patrimoine en Compo Docker](gi_patrimoine_pfr_iaas_docker)

## Déploiement

- [Procédures de déploiement en Centre Serveur](geoide_deploiement_cs)
- [Architecture de déploiement en production sur le Cloud Eco4](geoide_deploiement_eco4_prod)

## Migration

- [MIC Eco Prod](https://gitlab-forge.din.developpement-durable.gouv.fr/snum/ds/gsg/wiki/-/wikis/MIC-G%C3%A9o-IDE-Eco4-PROD)

## Identité visuelle

- [Logo geoide](geoide_logo)

# :earth_americas: Modules Géo-IDE

## Géo-IDE Base

### Accompagnement

- [Migrer une instance Géo-IDE Base sur un nouveau serveur](gibase_migration_serveur)

### Développement - Déploiement

- [Installer un serveur eSBL avec Géo-IDE Base et sa config au niveau du Zéphir](installer%20geo%20ide%20base%20esbl%20zephir)

### Exploitation - MCO

- [URLs des Géo-IDE Base](urls_gi_bases)
- [Connexion aux serveurs Eole](Connexion-aux-Serveur-Eole-Variante-G%C3%A9omatique)
  - [Paramétrer Putty pour accéder a une machine Eole via 2 rebonds](parametrer-putty-pour-acceder-a-une-machine-eole-via-2-rebonds)
- [Base de connaissance - support des incidents Geoide Base](Support-des-incidents-Geoide-Base)

### Recette

- [Procédure de recette des paquets Base dans l'environnement eole](recette%20paquet%20eole)

## Géo-IDE Entrepôt

### Accompagnement

- [Procédure pour basculer une organisation de Base à Entrepôt](bascule_gibase_gientrepot)

### Développement - Déploiement

- [Déploiement sur le IaaS](deploiement_iaas_entrepot)

### Exploitation - MCO

- [exploitation de l'IHM](gi_entrepot_ihm)
- [utilisation de l'API REST](gi_entrepot_api)

### Recette

- [Organisation des ressources pour la recette](gi_entrepot_organisation_recette)

## Géo-IDE Catalogue

### Accompagnement

- Organisation des FOAD Catalogue

`à rédiger`Mise en place d'une session de FOAD Géo-IDE Catalogue

`à rédiger`Comptes existants dans l'instance école de Géo-IDE Catalogue

Participants aux sessions : "Page Google Doc":https://docs.google.com/spreadsheet/ccc?key=0AkNex8ChM2tydERDN3Z3RjhVMmpNM084WkFrMUYtYmc&usp=sharing#gid=14

### Développement - Déploiement

### Exploitation - MCO

- [Supervision Catalogue](Supervision%20Catalogue)
- Utilisation des services web BOC/Catalogue
  - [service-descendant](service-descendant)
  - [base-notify](base-notify)
  - [carto-catalog](carto-catalog)
  - [catalog-csw](catalog-csw)
- Moissonnage
  - [Moissonnage par les plateformes régionales](catalog-csw-moissonnage-plateforme-regionale) :warning: **A mettre à jour**
  - [Moissonnage pour "data.gouv"](catalog-csw-moissonnage-data-gouv)
  - [Points de moissonnages CSW](catalog-csw-moissonnage-points)
- [Comprendre le fonctionnement technique de Catalogue, BOC et services](comprendre-le-fonctionnement-technique-de-catalogue-boc-services)

\--\>Resynchronisation complète Base Centrale -\> Entrepôt BO : https://portail.centre-serveur.developpement-durable.gouv.fr/issues/22719

\--\>"Les nuits studieuses de Géo-IDE":https://scm-forge.din.developpement-durable.gouv.fr/redmine/projects/geo-ide/wiki/Les_nuits_studieuses_de_G%C3%A9o-IDE_Catalogue (réplications et "batchs" nocturnes, opérations de moissonnage, ...)

\--\> Catalogues partenaires : `à rédiger`Relation avec le GPU`à rédiger`GeoCatalogue

\--\> Analyse des `à rédiger`Plantages

Purge du Front-Office (Geonetwork)

### Recette

## Géo-IDE Carto2

### Accompagnement

### Développement - Déploiement

- [carto-api - Load balancing](carto-api%20load%20balancing)
- [qgis-server - Load balancing](qgis-server%20load%20balancing)
- [qgis-server - déploiement](qgis-server_deploiement)
- [géoserver - compilation de GDAL pour l'exploitation du format TAB](geoserver_compilation_gdal)

### Exploitation - MCO

- [Migration des tickets du backlog redmine Forge](migration%20tickets%20backlog)
- [Supervision Carto2](Supervision%20Carto2)
- [Ajout d'une autorité de certification dans le truststore](Ajout%20d'une%20autorit%C3%A9%20de%20certification%20dans%20le%20truststore)
- [Clonage de l'entrepôt de production sur la plate-forme de recette](Clonage%20de%20l'entrep%C3%B4t%20de%20production%20sur%20la%20plate-forme%20de%20recette)
- [Clonage de l'entrepôt de production sur la plate-forme école](Clonage%20de%20l'entrep%C3%B4t%20de%20production%20sur%20la%20plate-forme%20%C3%A9cole)
- [GeoServer : procédure de suppression des threads persistants](GeoServer%20Proc%C3%A9dure%20de%20suppression%20des%20threads%20persistants)
- [QGIS Server : exploitation d'une configuration GPKG](QGIS%20Server)
- [Migration des cartes CartoV0 vers Carto2](migration_v0_carto2)
- [Support - Cartes non supprimables](cartes_non_supprimables)
- [Comprendre le fonctionnement technique de Carto2](comprendre-le-fonctionnement-technique-de-carto2)

### Recette

- [Modifications à apporter aux cas de tests Carto2 dans TestLink](a_modifier_testlink_carto2)
- [Ephemere, à traiter : Notes discussions HL/JLB au sujet de l'import qgis et sa recette](notes_discussion_HL_JL_import_qgis)

## Géo-IDE Patrimoine

### Accompagnement

### Développement - Déploiement

**Module centralisé**

- [Gestion de projet Jira](https://camptocamp.atlassian.net/jira/software/c/projects/GSPAT/boards/1093?useStoredSettings=true)
- [Documentation Confluence](https://camptocamp.atlassian.net/wiki/external/MDczMTZlMWUwMTZmNDVkMmIxM2I2MmQxNDk5M2U4MzU)
- [Code source GitLab](https://gitlab-forge.din.developpement-durable.gouv.fr/snum/ds/gsg/geo-ide-modules/module-patrimoine)
- [Plate-Forme de Test C2C](https://patrimoine-ui.mte-patrimoine-test.camptocamp.com/browse) -\> plus d'infos [ici](https://gitlab-forge.din.developpement-durable.gouv.fr/snum/ds/gsg/wiki/-/wikis/geoide_dev_C2C_plateforme_test#g%C3%A9o-ide-patrimoine)
- [Plate-Forme de Test PFR IaaS Compo Docker](http://patrimoine-geo-ide.geoide-int1.r2.eco4.cloud.e2.rie.gouv.fr/) -\> plus d'infos [ici](gi_patrimoine_pfr_iaas_docker)
- [Spécifications fonctionnelles et techniques](https://gitlab-forge.din.developpement-durable.gouv.fr/snum/ds/gsg/geo-ide-modules/elements-de-documentation-de-conception)
  - [Spécifications MVP version 1.0](https://gitlab-forge.din.developpement-durable.gouv.fr/snum/ds/gsg/geo-ide-modules/elements-de-documentation-de-conception/-/tree/main/geoide%20patrimoine%20-%20Sp%C3%A9cifications%20g%C3%A9n%C3%A9rales/P%C3%A9rim%C3%A8tre%20d%C3%A9finitif%20de%20la%20v1?ref_type=heads)
- [Méthodologie d'organisation et de rédaction des User Story](geoide_patrimoine_methodologie_us)

**Client de détection de changement / réplication**

- [Serveur NextCloud pour client local](serveur%20NextCloud%20pour%20client%20local)
- [Architecture de tests pour client local](architecture-technique-de-tests-du-client-local)
- [Architecture technique](geoide-patrimoine-clientlocal-architecture-technique)
- [Compilation du client Windows](geoide-patrimoine-clientlocal-compilation-win)
- POC
  - [Déploiement du client local sous linux](geoide-patrimoine-clientlocal-poc-linux)
  - [Déploiement du client local sous windows](geoide-patrimoine-clientlocal-poc-windows)
- Industrialisation
  - [~~Exigences - initialisation~~](geoide-patrimoine-clientlocal-exigences_initialisation)
  - [Exigences](geoide-patrimoine-clientlocal-exigences)
  - [Fonctionnement et mise en œuvre](https://gitlab-forge.din.developpement-durable.gouv.fr/snum/ds/gsg/wiki/-/wikis/geoide-cls-fonctionnement-et-mise-en-oeuvre)

**Migration des informations de métadonnées issues de GI Base**

- [Organisation des données dans Base](Organisation-des-donn%C3%A9es-dans-Base)
- [Récupération des informations de Base](https://gitlab-forge.din.developpement-durable.gouv.fr/snum/ds/gsg/wiki/-/wikis/R%C3%A9cup%C3%A9ration-des-informations-de-GI-Base)

### Exploitation - MCO

### Recette

## Géo-IDE Distribution

### Mise à disposition des référentiels pour les services

- [Diffusion des référentiels](geoide_distribution_diffusion)

### Mise à disposition des référentiels par l'infrastructure Géo-IDE

- [Mise à disposition des référentiels vecteurs pour Carto V0 (data-distri)](geoide_distribution_data_distri_origine)
- [Mise à disposition des référentiels IGN en BD - POC EcoSQL](geoide_distribution_ref_ign_ecosql_poc)
- [Mise à disposition des référentiels OSM en BD - POC EcoSQL](geoide_distribution_osm_ecosql_poc)

### Exploitation - MCO

- [MIC - stratégie de migration vers le CloudEco](geoide_distribution_mic)
- [Mise en œuvre d'une chaîne d'intégration centralisée dans le CloudEco (IaaS ECO4)](geoide_distribution_integration_infra_iaas)
- [Architecture de GI Distribution](geoide_distribution_architecture)
- [Accès au serveur de diffusion (WACS)](geoide_distribution_diffusion_wacs)

# :globe_with_meridians: Services de référentiels : GéoRef, GéoLittoral, IGN

## Géoref

- Infrastructure Legacy
  - [Connexion ssh vers intégration legacy Géoref Bordeaux](georef_integration_legacy)
- Infrastructure Cloud
  - [MIC - Migration de GéoRef dans le cloud](georef_mic)
  - [Architecture de déploiement PaaS Eco4 et connexion ssh vers intégration Géoref Cloud Paris](georef_acces_integration_cloud)
- Exploitation
  - [Mise à jour des données Géoref - exploitation du "tenant intégration"](georef_fonctionnement_integration)
  - Anciennes pages utiles (:zap: à mettre à jour)
    - [georef_serveur_recette](georef_serveur_recette)
    - [geowebcache_cache_cartographique](geowebcache_cache_cartographique)
- [Supervision de GéoRef](georef_supervision)
- [Accès en mode déconnecté à GéoRef (exploitation des pyramides précalculées par Descartes)](georef_acces_mode_deconnecte)
- [Décommisonnement de Géoref :exclamation: 2024 :exclamation:](georef_decommisionnement)
  - [Script de migration vers la Géoplateforme dans Géo-IDE (Carto2)](ign_georef_geoplateforme_gi_migration_script)
- [Géoref](georef) : _repris de_ https://scm-forge.din.developpement-durable.gouv.fr/redmine/projects/georef/wiki et son "Étude de convergence des services Géoref et Géoportail" : https://scm-forge.din.developpement-durable.gouv.fr/redmine/projects/etude-de-convergence-des-services-georef-et-geoportail/wiki

## Localisation à la parcelle

- [Service de localisation (infrastructure Géoref)](georef_localisation_parcelle)
- [Service de localisation - évolution/urbanisation (IGN) ](localisation_parcelle_urbanisation)
- [Composants de localisations à la parcelle]

## Géolittoral

- [GéoLittoral](geolittoral)
- :bangbang: [MIC - Migration de GéoLittoral ECO2 vers ECO4](geolittoral_mic)
- [Connexion ssh vers intégration Géolittoral Cloud Paris](geolittoral_acces_integration_cloud)
- Mise en place des `à rédiger`OSCOM
- [Procédure d'intégration de l'ortho V3 geolittoral](geolittoral_procedure_integration_ortho_v3)
- {+À enrichir +}[GéoLittoral GeoWebCache](geolittoral_geowebcache)

## IGN (Géoportail / Géoplateforme)

- [Services Géoportail](ign_geoportail_services)
- [Migration Géoportail -\> Géoplateforme](ign_geoportail_geoplateforme)
  - [Script de migration vers la Géoplateforme dans Géo-IDE (Carto2)](ign_geoportail_geoplateforme_gi_migreation_script)
- Géoplateforme
  - [Site Institutionnel IGN](https://www.ign.fr/geoplateforme/la-geoplateforme-en-bref)
  - [Site Géoservices](https://geoservices.ign.fr/presentation)
  - [Portail "cartes.gouv"](https://cartes.gouv.fr/)
  - [Géoplateforme (généralités)](ign_geoplateforme)
  - [Accéder aux services Géoplateforme](ign_geplateforme_services)
  - [Utiliser l'entrepôt Géoplateforme](ign_geplateforme_entrepot)

## Mise à disposition des référentiels dans Géo-IDE

`à rédiger`Catalogage et mise à disposition des référentiels dans Géo-IDE

# :globe_with_meridians: Autres services Géomatiques

## FTP-SIG

- [FTP-SIG : Description du service](https://geoinformations.metier.e2.rie.gouv.fr/service-ftp-sig-a3131.html)
- [FTP-SIG : Gestion des comptes](ftp_sig_administration)

## Descartes

[Page Géoinformation de Descartes](https://geoinformations.metier.e2.rie.gouv.fr/l-offre-descartes-a1370.html)

- V5.2.0 (version carto2)
  - [Projet GitLab](https://gitlab-forge.din.developpement-durable.gouv.fr/snum/ds/gsg/descartes-modules/descartes)
- V6.0.0 (version modulaire publique)
  - [Documentation](https://pub.gitlab-pages.din.developpement-durable.gouv.fr/geomatique/descartes/d-docs/)
  - [Projet GitLab (dépôt public)](https://gitlab-forge.din.developpement-durable.gouv.fr/pub/geomatique/descartes)
  - [Application de démonstration](https://descartes.din.developpement-durable.gouv.fr/demo/)
  - [Services centralisés - swagger](https://descartes-server.din.developpement-durable.gouv.fr/services/api/docs.html)
  - [Services centralisés - Supervision](http://psin.supervision.e2.rie.gouv.fr/portails/MonApplication.php?application=DESCARTES)
  - [Autres liens utiles](https://pub.gitlab-pages.din.developpement-durable.gouv.fr/geomatique/descartes/d-docs/links/)
- V7 - projets de migration (OL8 et autres composants techniques)
  - [Projet GitLab](https://gitlab-forge.din.developpement-durable.gouv.fr/pub/geomatique/descartes/migration)

# :books: Formations géomatiques

## Ressources et modalités de mise de œuvre d'une formation géomatique portée par GSG
- [Mettre en œuvre une formation Géomatique (site WEB à destination des chargés de formation et tuteurs)](https://mettre-en-oeuvre-une-formation-geomatique-b75e02.gitlab-pages.din.developpement-durable.gouv.fr/)
- [Supports des formations (espace BNUM "Eformations_geomatique")](https://bnum.din.gouv.fr/?_task=workspace&_action=workspace&_uid=eformations_geomatique-2&_page=home&_force_bnum=1)

##  Formations à distance: QGIS et PostgreSQL 

### QGIS Prise En Main
- [FOAD QGIS PEM](https://gitlab-forge.din.developpement-durable.gouv.fr/snum/ds/gsg/wiki/-/wikis/FOAD-QGIS-PEM)
### QGIS PERFectionnement 
- [FOAD QGIS PERF](https://gitlab-forge.din.developpement-durable.gouv.fr/snum/ds/gsg/wiki/-/wikis/FOAD-QGIS-PERF)
### PostgreSQL et Initiation SQL
- [FOAD PostgreSQL et Initiation SQL: infrastructure de formation et initialisation des formations](https://gitlab-forge.din.developpement-durable.gouv.fr/snum/ds/gsg/wiki/-/wikis/FOAD-PostgreSQL-et-Initiation-SQL:-infrastructure-de-formation-et-initialisation-des-formations)

# :tools: Outils géomatiques (progiciels, plugins, ...)

## Serveurs Eole Géomatiques

- [Connexion aux serveurs Eole Géomatique](Connexion-aux-Serveur-Eole-Variante-G%C3%A9omatique)
  - [Paramétrer Putty pour accéder a une machine Eole via 2 rebonds](parametrer-putty-pour-acceder-a-une-machine-eole-via-2-rebonds)
- [Eole Variante Géomatique](eole_variante_geomatique)
- [Eole Variante Geo-IDE](eole_variante_geoide)

##  QGIS (Assistance, Plugins, Fiches, Liste de discussion, Package ...)

### Assistance
- [Assistance](https://gitlab-forge.din.developpement-durable.gouv.fr/snum/ds/gsg/wiki/-/wikis/Doc-util)
### Dépôts de plugins QGIS
- [Dépôts de plugins QGIS](QGIS_plugins)
### Répertoire interne de plugins QGIS
- [Répertoire interne de plugins QGIS](https://gitlab-forge.din.developpement-durable.gouv.fr/snum/ds/gsg/wiki/-/wikis/rep_interne_plugin_qgis)
### Fiches pratiques
- [Fiches pratiques](https://gitlab-forge.din.developpement-durable.gouv.fr/snum/ds/gsg/wiki/-/wikis/Fiches-pratiques)
### Liste de discussion qgis postgre
- [Liste de discussion qgis postgre](https://gitlab-forge.din.developpement-durable.gouv.fr/snum/ds/gsg/wiki/-/wikis/Liste-discussion-QGIS)
### Package QGIS
- [Package QGIS](https://gitlab-forge.din.developpement-durable.gouv.fr/snum/ds/gsg/wiki/-/wikis/Pack_qgis)
### Qualification et accompagnement de QGIS Desktop
- [Qualification et accompagnement de QGIS Desktop](QGIS_qualification_accompagnement)
 

## PostgreSQL

- [Installation, sauvegarde et restauration de PostgreSQL sous Linux](postgresql_installation_sauvegarde_restauration)
- [La console PSQL](la_console_psql)
- [Documentation Utilisateur Géoinformations](https://geoinformations.metier.e2.rie.gouv.fr/postgresql-postgis-r702.html)

## Extensions et plugins QGIS et PostgreSQL

- [Asgard](asgard_presentation)
- [Plume](plume_presentation)
- Géo-IDE
  - [QGIEntrepot](https://gitlab-forge.din.developpement-durable.gouv.fr/snum/ds/gsg/qgis/plugins-qgis/qgientrepot)
  - [QGIDistribution](https://gitlab-forge.din.developpement-durable.gouv.fr/snum/ds/gsg/qgis/plugins-qgis/qgidistribution)
  - [Carto2_Exporter](https://gitlab-forge.din.developpement-durable.gouv.fr/snum/ds/gsg/geo-ide-modules/carto2/carto-qgis-plugin)
- [Autres plugins](https://gitlab-forge.din.developpement-durable.gouv.fr/snum/ds/gsg/qgis/plugins-qgis)

# :notebook: Produits et services DNUM

[**SPOTE** - Catalogue des offres de produits ou services numériques à destination des acteurs du numérique de l’Etat](https://spote.developpement-durable.gouv.fr/lesOffres)

# :microscope: Wiki techniques (transversal / infrastructure)

## Cartes Agent, accès Bastion SSH et VPN

- [Description de l'offre "Bastion SSH Universel"](https://spote.developpement-durable.gouv.fr/offre/bastion-ssh-universel)
- [Accéder au "Bastion Universel" (Windows/Linux)](ssh_bastion_universel)
- [Extraire son certificat Carte Agent (Windows/Linux)](ssh_carte_agent_certificat)
- [Se connecter en ssh à une machine d'un projet IaaS](se_connecter_en_ssh_a_une_machine_d_un_projet_iaas)
- [Accéder à une machine distante en ssh/sftp avec le certificat de sa carte agent](ssh_acces_via_carte_agent)
- **Windows**
  - [Installation et configuration d'un accès VPN SSL (BigIP)](vpn_big_ip)
  - [Paramétrage de Putty pour accéder à une machine du IaaS (via 2 rebonds)](parametrer-putty-pour-acceder-a-une-machine-via-2-rebonds)
  - :new: - {+A tester+} [Windows : utiliser un vrai client ssh avec la carte agent de l'état (ou comment se passer de putty)](https://gitlab-forge.din.developpement-durable.gouv.fr/-/snippets/123)
- **Linux**
  - [Utilisation de la Carte Agent sous Linux (copie de la partie de carte à puce du wiki Infrastructure Réseau) :exclamation: obsolète :exclamation:](carte_a_puce)
  - [Installation et configuration d'un accès VPN IPSEC DSGC (IKE V1) :exclamation: obsolète :exclamation:](vpn_ipsec_dsgc)
    - [Ajout de certificats](vpn_ipsec_dsgc_add_certificates)
  - [Installation et configuration d'un accès VPN IPSEC Ecureuil (IKE V2) :new:](vpn_ipsec_ecureuil)
    - :warning: [Renouvellement des certificats à mi-vie](carte_agent_new_certificates) - **2024**
    - :warning: [Ajout de certificats](vpn_ipsec_dsgc_add_certificates_Ecureuil) - **avant 08 juillet 2024**
  - [Utilisation de la Carte Agent dans FireFox sous Linux](carte_agent_add_certificates_ff)
  - [Se créer un alias de commande qui charge automatiquement les clés de la carte agent avant la connexion ssh](se_creer_un_alias_ssh2)
  - [Installation VPN et accès SSH sous {+Linux Mint+} (:person: RetEx Nicolas Pecqueur)](retex%20npecqueur)
  - [Installation VPN, réseaux DNUM et PAME sous Linux Mint 22.2/Ubuntu 24.04 (:person: RetEx Philippe Belais)](retex_vpn_ubuntu24)

## GitLab (Gestion de code source, versionnement, CI/CD)

- [Accès GitLab Forge MTE](https://gitlab-forge.din.developpement-durable.gouv.fr/users/sign_in)
- [Généralités (comptes, accès, sauvegardes, fonctionnalités)](gitlab_general)
- [Organisation et bonnes pratiques](gitlab_gsg)
- [Import d'un projet local non versionnné](gitlab_import_projet_local)
- [Import d'un projet Git existant](gitlab_import_projet_git)

