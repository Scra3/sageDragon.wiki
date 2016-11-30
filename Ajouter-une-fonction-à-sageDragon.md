Chaque fonction qui seront appelées lors des cliques boutons (par exemple : expand, factor...)  suivent à peu près le même schémas. 
On commence par récupérer la formule sur laquelle on va exécuter une commande (donc le texte présent dans l’input de la cellule). 
On vérifie si le texte récupérer dans l’input n’est pas vide et on commence par appeler create_var() pour créer toutes les variables (voir le fonctionnement de create_var()). 
Puis on formate une chaîne de caractères afin de formater la commande à envoyer au kernel. 
Si l’output n’est pas vide on le vide puis enfin appelle check_and_execute_formule(cell, operation) avec la cellule sur laquelle on veut agir et la commande à exécuter. 

Afin de créer une fonction [[sageDragon]], vous pouvez utiliser le modèle suivant

***

![](http://image.prntscr.com/image/1690c6a30f164182bbd4f54f8c4167da.png)

***


N'oubliez pas de créer un bouton en suivant ce guide :   [[Ajouter-un-bouton-à-sageDragon]]