La bibliothèque DucksManager permet aux utilisateurs de visionner leur collection de magazines Disney comme s'ils étaient en face de leurs étagères.

La bibliothèque est compatible avec tous les navigateurs exceptées les versions de Internet Explorer inférieures à la version 9.

Quelques règles de gestion :
* L'ordre des magazines affiché dans la bibliothèque est déterminé par celui indiqué par l'utilisateur dans la section "Options de la bibliothèque". Par défaut, les magazines sont triés par nom de pays puis par nom de magazine croissants.
* Le type de bois de la bibliothèque et des étagères peut également être personnalité par l'utilisateur. Par défaut, les types de bois utilisés sont respectivement HONDURAS MAHOGANY (acajou) et KNOTTY PINE (pin).

Le déroulement de la génération de la bibliothèque est le suivant :
* Lors du chargement de la page "Ma bibliothèque", la collection de l'utilisateur connecté est analysée (voir [Edge.class.php](../../DucksManager/tree/master/Edge.class.php)::getPourcentageVisible() ) Pour chaque numéro, le traitement suivant est effectué (voir [Edge.class.php](../../DucksManager/tree/master/Edge.class.php):Edge() ):
 * Une requête est effectuée pour déterminée si le numéro est visible : ce sera le cas s'il est présent dans la table tranches_pretes et si le fichier image correspond existe réellement sur le serveur (il sera recherché dans edges/\<pays\>/gen/\<magazine\>.\<numero\>.png).
 * Si l'image existe, ses dimensions (hauteur et épaisseur de la tranche) sont stockées, et l'élément suivant est ajouté au code HTML qui sera intégré à la page :
```
<img class="tranche" name="<pays>/<magazine>.<numero>" 
     width="<largeur>" height="<hauteur>" id="<pays>/<magazine>.<numero>"/>
```
  * Sinon, une requête est effectuée pour récupérer les dimensions d'un numéro similaire à celui dont on souhaite afficher la tranche. Si aucun numéro similaire n'est trouvé, on utilisera les dimensions de tranche par défaut (15x200 mm). Dans ce cas c'est le code suivant qui sera créé :
```
<img class="tranche" name="Edge.class.php?pays=<pays>&magazine=<magazine>&numero=<numero>&grossissement=1.5" 
     width="<largeur>" height="<hauteur>" id="<pays>/<magazine>.<numero>"/>
```
  Ceci aura pour effet de générer une image par défaut, contenant seulement le nom du magazine et le numéro de la tranche.
<br />

 Ainsi, que la tranche ait été créée ou non, une balise d'image est créée. Au lieu de l'attribut "src", habituellement utilisé pour indiquer la source de l'image, c'est l'attribut "name" qui la contient. L'image ne sera donc pas chargée dès l'insertion du code HTML dans la page de la bibliothèque. Le chargement sera en fait réalisé dynamiquement par un script JavaScript (voir [js/edges2.js](../../DucksManager/tree/master/js/edges2.js):charger_bibliotheque() et [js/edges2.js](../../DucksManager/tree/master/js/edges2.js):charger_tranche() ) : une fois le code HTML des images des tranches ajouté à la page, ces images sont une à une chargées, dans l'ordre où elles sont affichées dans la bibliothèque.