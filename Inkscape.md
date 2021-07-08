## Tutoriel d’utilisation du module gcode d’inkscape ##

1. Ouvrir son fichier (.svg)
2. Convertir son tracé en un objet : object > object to path
3. Pour visualiser le tracé, ctrl+shift+F, remplir en transparent, stroke path choisir le style (0.1mm)
4. Définir les points d’origines : extension > gcode tools > orientation points (2 points, Z-depths -0.5)
5. Dans tools library choisir l’outil (cône, cylindre)
6. Gestion de l’area (en particulier du volume, donc de la hauteur). Pour définir l’aire (extension > gcode tools > area) il faut au préalable avoir sélectionné les chemins avec l’outil de sélection des points de contrôle.
7. Enfin, toujours en sélectionnant les points de contrôle, dans gcode tools > path to gcode, bien vérifier le nom du fichier de destination et exporter le gcode.
