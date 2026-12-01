# Thèmes Blender « Claude »

Deux thèmes d'interface pour Blender reprenant la palette de Claude : fonds ivoire ou anthracite chauds, texte doux, accent terracotta.

| Fichier | Rendu |
| --- | --- |
| `Claude_Dark.xml` | Interface sombre (`#262624`, panneaux `#30302e`), accent `#d97757` |
| `Claude_Light.xml` | Interface claire (`#f0eee6`, panneaux `#faf9f5`), accent `#d97757` |

## Installation

1. Télécharger le fichier `.xml` voulu.
2. Dans Blender : **Édition ▸ Préférences ▸ Thèmes**.
3. Cliquer sur **Installer…** en haut de la fenêtre et choisir le fichier.
4. Le thème apparaît ensuite dans la liste des préréglages sous le nom « Claude Dark » ou « Claude Light ».

Pour revenir en arrière, choisir « Blender Dark » dans la même liste.

## Compatibilité

- Prévus pour **Blender 5.0 à 5.3**. La structure vient du thème de référence de Blender 5.3, complétée par les réglages propres aux versions 5.0 à 5.2.
- Dans Blender 5.3, la console système affiche quelques lignes `… not found` au chargement : ce sont ces réglages des versions précédentes, ignorés sans conséquence.
- Blender 4.x utilise un autre format de thème : le fichier ne s'y applique que partiellement.

## Choix de conception

- La couleur de remplissage des éléments sélectionnés est un terracotta légèrement plus profond (`#b85a37`) afin que le texte blanc reste lisible (contraste 4,6:1).
- Les couleurs à valeur conventionnelle sont celles de Blender : axes X/Y/Z, images clés, types de nœuds, jeux de couleurs d'os, bandes du séquenceur.
- Dans le thème clair, les éditeurs d'image, de nœuds, de clips et le séquenceur gardent un fond sombre, ainsi que la barre d'outils, comme dans le thème « Blender Light » officiel : leurs icônes et couleurs sont dessinées pour un fond sombre.
