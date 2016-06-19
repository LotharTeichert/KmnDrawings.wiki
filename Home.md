Welcome to the KmnDrawings wiki!

I prepare a publication about some progress in Zarankiewicz's conjecture.
This project is intended to support the publication by sourcecodes, Windows binaries, datasets, and documentation.


## KmnDrawings #
The program KmnDrawings takes a drawing of K(m, n) and generates drawings of K(m+1, n) by adding a node. The area to place the new node, its cyclic ordering and the maximum number of additional crossings must be specified.

The program works interactively. It takes some commands from `stdin` and gives it output on `stdout`. But using it manually is quite cumbersome. A Python unit *Drawings* is available for a convenient use in Python scripts.

### List of commands #
* a - exit program
* b - take a drawing of K(m,n)
* c - set mode *report all drawings*
* d - set mode *report number of drawings*
* e - set mode *report first drawing*
* f - set mode *accept any drawing*
* g - set mode *accept only relevant drawings*
* h(n) - initialize the drawing of a star graph, i. e. a K(1, n)
* ? - list available commands
* (cyclic ordering) (bnd) (area) - generate drawings of K(m+1,n) by placing a node with given cyclic ordering, upper bound of additional crossings and index of area. (area) may be -1 meaning *try all areas*.

Command b must be followed by a description of a drawing. The first lines contains the number of areas and for each area the number of edges, seperated by one blank each. Each of the following lines contains the description of an area. The description of an area is a list of attributes of the edges. Edges are giben in clockwise order around the area. The attributes are: the index of the area on the other side of the edge, the index of the edge in the list of edges of the area on the other side, the path of the edge. 