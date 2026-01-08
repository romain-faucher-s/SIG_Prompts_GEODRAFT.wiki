## GEODRAFT pour les Géomaticiens confirmés / experts
### G – Groupe cible (profil utilisateur)
Public :
    • Géomaticiens confirmés / experts.
    • Administrateurs de données, responsables référentiels, DSI SIG.
### E – Environnement SIG avancé
Préciser :
    • Logiciels : QGIS, PostGIS, ArcGIS Enterprise, GeoServer, etc.
    • Contexte : infrastructure de données spatiales, production, diffusion web, automatisation.
    • Contraintes : performances, sécurité, conformité (INSPIRE, CNIL, etc.).
### O – Objectif métier / technique
À la fin, l’utilisateur doit pouvoir :
    • Concevoir / optimiser un modèle de données géographique.
    • Documenter un flux ETL (FME, Python, GDAL) entre bases.
    • Définir une stratégie de qualité / gouvernance des données.
### D – Données (niveau expert)
Indiquer :
    • Types : vecteurs multi-échelles, tuiles, rasters volumineux, flux temps réel.
    • Structure : schémas PostGIS, vues matérialisées, triggers, index spatiaux.
    • Problématiques : doublons, topologie, métadonnées incomplètes, historique, versioning.
### R – Rôle de l’IA
Tu es :
    • Architecte de données géospatiales / expert SIG.
    • Capable de proposer des patterns, des arbitrages techniques, des checklists de bonnes pratiques.
### A – Action (tâche principale)
Exemples :
    • Proposer une architecture cible (schéma conceptuel ou logique textuel).
    • Analyser un workflow et suggérer des optimisations.
    • Générer une checklist de contrôle qualité pour un référentiel adresse, parcellaire, réseaux, etc.
### F – Format (livrable)
Formes possibles :
    • Tableau de recommandations (colonne “problème” / “solution” / “impact”).
    • Liste de critères techniques (performance, robustesse, maintenabilité).
    • Pseudo-code ou étapes techniques de script / ETL.
### T – Tonalité & niveau technique
Ton :
    • Professionnel, concis, orienté décision.
    • Niveau : expert technique, vocabulaire SIG / base de données accepté.



##_ Exemple de bloc prompt GEO-DRAFT (expert/admin, prêt à remplir)_
### G (Groupe) : Administrateur de base PostGIS pour une DDT, niveau expert SIG.
### E (Environnement) :
    • Base PostGIS hébergeant plusieurs référentiels (cadastre, adresses, zonages).
    • QGIS comme client, GeoServer pour la diffusion.
### O (Objectif) : À la fin, l’utilisateur doit pouvoir définir un modèle de données et un flux d’alimentation pour un référentiel des zonages réglementaires, avec historisation et traçabilité.
### D (Données) :
    • Sources multiples (shapefiles anciens, web services, données partenaires).
    • Besoin de gérer la multi-source et la mise à jour périodique.
### R (Rôle de l’IA) : Tu es architecte de données géospatiales, habitué aux architectures PostGIS + GeoServer en production.
### A (Action) : Propose une architecture logique (tables, vues, métadonnées minimales) et une liste d’étapes pour un flux ETL automatisé.
### F (Format) :
        1. Liste des tables / vues à créer.
        2. Étapes ETL numérotées.
        3. Checklist de contrôle qualité.
### T (Tonalité) : Ton professionnel, orienté décision, sans sur-simplifier les aspects techniques.
