**Le resultat pour Tchatgpt**
Une methodologie-procédure détaillée pour créer une carte  choroplèthe

Création d’une carte choroplèthe de population par commune dans QGIS

    1. Ouvrir QGIS
        ◦ Lance QGIS 3.x depuis ton ordinateur (Windows).
        ◦ Un projet vide s’ouvre automatiquement.

    2. Charger le fichier geopackage
        ◦ Menu Couche → Ajouter une couche → Ajouter une couche GeoPackage.
        ◦ Clique sur Parcourir, sélectionne ton fichier .gpkg.
        ◦ Choisis la couche des communes, puis clique sur Ajouter.
        ◦ La carte des communes apparaît dans la fenêtre principale.

    3. Vérifier le système de coordonnées
        ◦ En bas à droite de QGIS, vérifie que le SCR est EPSG:2154 – Lambert 93.
        ◦ Si ce n’est pas le cas, clique dessus et sélectionne Lambert 93, puis valide.

    4. Ouvrir les propriétés de la couche
        ◦ Dans le panneau Couches, fais un clic droit sur la couche des communes.
        ◦ Clique sur Propriétés.

    5. Créer la carte choroplèthe
        ◦ Dans la fenêtre des propriétés, va dans l’onglet Symbologie.
        ◦ En haut, remplace Symbole unique par Gradué.
        ◦ Dans Valeur, choisis le champ POP (population).
        ◦ Choisis un mode de classification (par exemple : Quantiles).
        ◦ Choisis un nombre de classes (5 est un bon début).
        ◦ Sélectionne une rampe de couleurs (clair → foncé).
        ◦ Clique sur Classer, puis sur OK.
        ◦ La carte affiche maintenant la population par commune.

    6. Ajouter un fond de carte (optionnel)
        ◦ Menu Navigateur → XYZ Tiles.
        ◦ Double-clique sur OpenStreetMap.
        ◦ Place cette couche sous la couche des communes dans la liste.

    7. Passer en mode mise en page
        ◦ Menu Projet → Nouvelle mise en page.
        ◦ Donne un nom à la mise en page (ex. : Carte population).
        ◦ Une nouvelle fenêtre s’ouvre.

    8. Ajouter la carte à la mise en page
        ◦ Clique sur Ajouter une carte.
        ◦ Dessine un rectangle sur la page.
        ◦ La carte s’affiche dans la mise en page.

    9. Ajouter les éléments cartographiques
        ◦ Titre : bouton Ajouter une étiquette → ex. Population par commune.
        ◦ Légende : bouton Ajouter une légende.
        ◦ Échelle graphique : bouton Ajouter une barre d’échelle.
        ◦ Orientation (Nord) : bouton Ajouter une flèche Nord (optionnel).

    10. Ajuster la mise en page
        ◦ Déplace et redimensionne les éléments pour une lecture claire.
        ◦ Vérifie que les textes sont lisibles.

    11. Exporter la carte en PDF
        ◦ Menu Mise en page → Exporter en PDF.
        ◦ Choisis le dossier de destination.
        ◦ Clique sur Enregistrer.

    12. Vérification finale
        ◦ Ouvre le PDF exporté.
        ◦ Vérifie que la carte, la légende et le titre sont corrects.
