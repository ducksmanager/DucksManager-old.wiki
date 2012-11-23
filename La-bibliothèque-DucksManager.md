La bibliothèque DucksManager permet aux utilisateurs de visionner leur collection de magazines Disney comme s'ils étaient en face de leurs étagères.

La bibliothèque est compatible avec tous les navigateurs exceptées les versions de Internet Explorer inférieures à la version 9.

Quelques règles de gestion :
* L'ordre des magazines affiché dans la bibliothèque est déterminé par celui indiqué par l'utilisateur dans la section "Options de la bibliothèque". Par défaut, les magazines sont triés par nom de pays puis par nom de magazine croissants.
* Le type de bois de la bibliothèque et des étagères peut également être personnalité par l'utilisateur. Par défaut, les types de bois utilisés sont respectivement HONDURAS MAHOGANY (acajou) et KNOTTY PINE (pin).

Le déroulement de la génération de la bibliothèque est le suivant :
* Lors du chargement de la page "Ma bibliothèque", la collection de l'utilisateur connecté est analysée. Pour chaque numéro, le traitement suivant est effectué :
 * Une requête est effectuée pour déterminée si le numéro est visible : ce sera le cas s'il est présent dans la table tranches_pretes et si le fichier image correspond existe réellement sur le serveur (il sera recherché dans edges/<pays>/gen/<magazine>.<numero>.png).
  * Si l'image existe, ses dimensions (hauteur et épaisseur de la tranche) sont stockées.
  * Sinon, une requête est effectuée pour récupérer les dimensions d'un numéro similaire à celui dont on souhaite afficher la tranche. Si aucun numéro similaire, on utilisera les dimensions de tranche par défaut (15x200 mm).