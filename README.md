

**COMPTE RENDU TD LAÏN KOWALIK**


**Question 1.**

**WeightedGraph** se situe dans `dataStructure/weightedGraph.hpp`, il contient toutes les informations sur les noeuds et les arêtes du graph.
**PositionedGraph** se situe dans `osm/positionedGraph.hpp`, il utilise les points de WeightedGraph, en leur rajoutant une position pour l'affichage.

**Question 2.**

**Extraction OSM :** à l'aide d'un fichier .osm (Open Street Map), construit un WeightedGraph et un PositionedGraph.

**Simplification :** retire les noeuds inutiles, et groupe les noeuds identiques pour obtenir un graph plus lisible.

**Visualisation :** affichage du graph dans une interface. Supporte les interactions utilisateurs (Hover et clic sur un point, calcul de la tracectoire la plus courte)

**Question 3.**

`remove_degree_two_nodes_by_angle_threshold` identifie les noeuds possédant plusieurs voisins, puis calcule l’angle formé par les segments reliant le noeud courant à ses voisins à l’aide de la fonction `get_degree_two_node_angle`. Si cet angle dépasse un certain seuil, le noeud est supprimé et ses deux voisins sont directement reliés par un segment grâce à la fonction `replace_node_by_arc`. Cette méthode permet de simplifier les tracés légèrement courbés, souvent composés de nombreux noeuds, en les remplaçant par des lignes droites avec uniquement des noeuds aux extrémités. En contrepartie, la carte obtenue reflète un peu moins fidèlement la géométrie réelle du réseau.

`keep_only_largest_connected_component` repère le sous-réseau contenant le plus grand nombre de noeuds connectés, puis retire tous les noeuds appartenant aux autres composantes. ça garantit que seuls les noeuds accessibles entre eux sont conservés, ce qui évite à l’algorithme de recherche de chemin d’explorer inutilement des routes lorsque la destination n’est pas reliée au point de départ. En revanche, cette opération peut supprimer certaines zones de la carte, comme une île ou un secteur isolé qui ne serait pas connecté au réseau principal.

`group_nodes_by_connection_depth_and_proximity` rassemble les noeuds proches géographiquement lorsqu’ils sont également reliés entre eux. Pour cela, l’algorithme identifie d’abord les voisins via la fonction `get_neighbors_within_depth` et compare leurs distances. Cette approche permet de simplifier des structures complexes comme les ronds-points, en fusionnant plusieurs intersections en un seul point représentatif. Cependant, si plusieurs routes ou intersections sont très proches dans l’espace sans correspondre à une même structure, l’algorithme peut malgré tout les fusionner de manière peu cohérente.

`remove_small_ending_edge` supprime les impasses de très petite taille. Lorsqu’un noeud ne possède qu’un seul voisin et que celui-ci se trouve à une distance très faible, le noeud est retiré. ça permet d’éliminer certains segments jugés peu utiles, comme des accès secondaires, des entrées de parking ou de petits chemins annexes. Toutefois, cette simplification peut aussi entraîner la suppression de points pertinents, par exemple une adresse située au bout d’une courte impasse.



   