CoaDbMaker est le terme technique donné à l'action quotidienne automatique consistant à intégrer la base de données [Inducks](DucksManager et Inducks) au serveur virtuel.

Un script shell Unix (prochainement ajouté sur le dépôt GitHub) permet de réaliser l'enchaînement suivant :
* Récupération de l'ensemble des fichiers stockés sur Inducks dans le répertoire [http://coa.inducks.org/inducks/isv/](http://coa.inducks.org/inducks/isv/) : il s'agit notamment des fichiers ISV contenant les données et du script nommé createtables.sql qui indique la structure de la base de données.
* Nettoyage du script createtables.sql.
* Vidage de la base de données Inducks locale et exécution du script SQL précédemment nettoyé. Ainsi cette base de données Inducks est recrée à partir de zéro tous les jours