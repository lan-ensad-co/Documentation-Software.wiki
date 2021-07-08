Blender est un des logiciels libres de modélisation 3D les plus performants sur le marché. En ouvrant le logiciel il y a plusieurs fenêtres, permettant de créer des objets et d’accéder à leurs propriétés. Par défaut Blender s’ouvre avec un cube, un éclairage et un repère. 

Dans le mode d’édition, on peut choisir des points, des lignes ou des surfaces. Une fois sélectionné, l’objet s’affiche en orange.

Dans la barre d’outils de droite, on peut choisir la clé à molette pour ajouter des « modifiers ». Il en existe plein, adaptés à chaque typologie d’objets et cela permet de faire des modifications paramétriques. Dans notre cas, nous avons utilisé l’outil « displace ».

Cet outil permet de déplacer des ensembles de points. Pour notre projet, nous avons décidé de plaquer une texture (onglet damier), en important une image ou en générant un motif de bruit paramétrique (‘noise’). Les points noirs vont être abaissés alors que les points blancs vont être montés. Il est essentiel pour un passage en machine numérique d’adapter la résolution de la texture à la fraise ou à l’outil. 

On exporte ensuite en stl en sélectionnant l’objet et en cochant l’option ‘sélection only’. 

### Raccourcis ###
* tab pour passer du mode objet au mode édition
* rotation autour de l’objet grâce à la molette de la souris
* ‘n’ pour ouvrir la fenêtre des transformations
* ‘g’ pour une translation, avec un clic court pour choisir un axe au clavier (x,y,z)
* ‘r’ pour la rotation
* ‘s’ pour la mise à l’échelle
* ‘x’ pour fermer le menu contextuel
* ‘e’ extrusion (par défaut selon la normale)
* ‘a’ sélection de tout
* shift + ‘a’ ajout de plan
* ctrl + ‘b’ bevel : sélection arêtes et doublement, + shift pour être plus doux
