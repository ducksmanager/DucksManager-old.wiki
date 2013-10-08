![Structure des applications DucksManager](http://www.gliffy.com/go/publish/image/3039877/L.png)

### Généralités

DucksManager peut être décomposé en 3 parties :

* Le site en lui-même, accessible via [ducksmanager.net](http://www.ducksmanager.net). Le serveur hébergeant ce site contient également la base de données des utilisateurs et de leurs collections.

* Un deuxième serveur (dit "serveur virtuel"), qui a pour rôle principal de traiter les requêtes liées à Inducks et soumises par DucksManager. Par exemple, si DucksManager souhaite connaitre la liste des numéros existants pour un magazine donné, cette requête sera envoyée au serveur virtuel qui exécutera cette requête et renverra les résultats à DucksManager. Le serveur virtuel contient une copie de la base de données Inducks. Des détails sur le fonctionnement du serveur virtuel sont présentés dans une section suivante.

* L'application mobile [What The Duck](https://github.com/ducksmanager/WhatTheDuck), sous-projet également sur GitHub, qui utilise également le serveur virtuel pour connaître des informations liées à Inducks.


### ducksmanager.net

DucksManager propose de nombreuses fonctionnalités. Ce wiki n'est pas la place pour en faire la publicité, nous nous concentrons ici sur leurs aspects techniques :
* Gestion de collection, statistiques : [[DucksManager et Inducks]]
* [[Impression de collection]]
* Agrandir ma collection : [[Suggestions d'achats]]
* [[La bibliothèque DucksManager]]

### Fonctionnement du serveur virtuel

* [Généralités](Serveur virtuel) : Utilité, liens avec WhatTheDuck
* [[CoaDbMaker]]
* [[EdgeCreator]]


### What The Duck

TODO