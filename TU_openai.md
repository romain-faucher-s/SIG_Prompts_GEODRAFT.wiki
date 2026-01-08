Le résultat : Exemple du mème prompt dans openai 
Voici un pas-à-pas simple et guidé pour créer ta carte choroplèthe de population par commune dans QGIS 
1. Ouvrir QGIS et créer un nouveau projet
Lance QGIS 3.x.
Clique sur Projet → Nouveau pour partir d’un projet vide.
En bas à droite de l’écran, vérifie que le système de coordonnées est EPSG:2154 – Lambert 93.
Sinon, clique dessus et sélectionne Lambert 93 (EPSG:2154).

2. Charger les données (geopackage)
Clique sur Couche → Ajouter une couche → Ajouter une couche vecteur.
Dans Type de source, choisis Fichier.
Clique sur Parcourir, sélectionne ton fichier .gpkg, puis Ajouter.
Sélectionne la couche des communes et clique sur OK.
La carte des communes apparaît dans la fenêtre principale.

3. Vérifier les attributs (POP et NOM_COM)
Fais un clic droit sur la couche communes → Ouvrir la table d’attributs.
Vérifie que les champs NOM_COM (nom des communes) et POP (population) sont bien présents.
Ferme la table.

4. Créer la carte choroplèthe (style par population)
Clic droit sur la couche communes → Propriétés.
Va dans l’onglet Symbologie.
En haut, remplace Symbole unique par Gradué.
Dans Valeur, choisis le champ POP.
Choisis une rampe de couleurs (par exemple clair → foncé).
Dans Mode, laisse Quantiles (bon choix pour débuter).
Clique sur Classer pour créer les classes.
Clique sur OK → la carte choroplèthe s’affiche.

5. Ajouter un fond de carte (optionnel mais recommandé)
Dans le panneau Explorateur, ouvre XYZ Tiles.
Double-clique sur OpenStreetMap.
Place cette couche sous la couche des communes (glisser-déposer).

6. Créer la mise en page (carte prête pour un rapport)
Clique sur Projet → Nouvelle mise en page.
Donne un nom (ex. Carte population) → OK.
Clique sur Ajouter une carte puis dessine un rectangle sur la page.
Ajuste l’étendue de la carte si besoin.

7. Ajouter les éléments essentiels
Titre :
Clique sur Ajouter une étiquette
Texte : Population par commune
Légende :
Clique sur Ajouter une légende
Vérifie que les classes de population sont lisibles
Échelle graphique :
Clique sur Ajouter une barre d’échelle
Source des données (recommandé) :
Ajoute une étiquette : Source : Données communales – projection Lambert 93

8. Exporter la carte en PDF
Clique sur Mise en page → Exporter en PDF.
Choisis l’emplacement du fichier.
Laisse les options par défaut et clique sur Enregistrer.

Tu as créé une carte choroplèthe de population par commune et l’as exportée en PDF, prête à être intégrée dans un rapport interne.
