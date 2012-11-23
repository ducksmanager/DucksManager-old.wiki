![Inducks](http://inducks.org/images/inducks.org.png)

[Inducks](http://www.coa.inducks.org) est un site Internet permettant l'indexation de publications et d'histoires Disney. Il s'agit de la source la plus importante et la plus fiable d'informations sur les bandes dessinées Disney.
Inducks propose, comme DucksManager, une fonctionnalité de gestion de collection. Un menu de DucksManager permet d'ailleurs de l'importer dans une collection DucksManager.

DucksManager utilise les données fournies par Inducks dans de nombreuses pages :

* Lors de l'ajout d'un magazine à une collection, la liste des numéros existants est issue d'Inducks.

* Lors de la recherche d'une histoire dans la bibliothèque de l'utilisateur, les indexations d'Inducks sont utilisées pour déterminer dans quels magazines l'histoire a été publiée.

* DucksManager utilise également Inducks dans le cadre des [[Suggestions d'achats]].


Inducks propose une liste de fichiers au format ISV (données textuelles séparées par le caractère "^"), contenant l'ensemble des informations d'indexation qui constituent sa base de données. 
A intervalles réguliers, DucksManager récupére cette liste de fichiers au niveau du [[Serveur virtuel]], et y reconstitue une base de données (ce procédé est détaillé dans la section [[CoaDbMaker]]). De cette manière, il n'est pas nécessaire de solliciter le site Inducks à chaque requête d'utilisateur : il suffit simplement d'envoyer la requête, à distance, au serveur virtuel.