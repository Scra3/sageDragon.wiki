Un certain nombre de fichiers [[javascript]] nous a aidé à comprendre le fonctionnement de [[Jupyter]], notamment la gestion des cellules, des inputs et outputs.
Ces fichiers se trouvent dans `SageMath/local/lib/python2,7/site-package/notebook/static/notebook/js/`

notebook.js C’est le fichier qui créer tous les éléments du [[notebooks]], il utilise les fonctions de la plupart des autres fichier js , permet de créer et d’interagir avec la bar d’outils, les cellules, leur input et output…
Les fonctions de notebook.js s’applique à Jupyter.notebook.

***

![](http://image.prntscr.com/image/3eff6dd913814fd1ad38da0cd7737c74.png)

***
**cell.js et codecell.js**

Fichiers qui gèrent les fonctions agissant sur les cellules.
Ces fonctions s’appliquent à une cellule.

**cell.js**

![](http://image.prntscr.com/image/86b6083ddb974969ae989a2381c79462.png)