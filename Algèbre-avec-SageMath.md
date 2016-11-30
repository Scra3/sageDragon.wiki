## Algèbre de base

Sage peut accomplir divers calculs d'algèbre et d'analyse de base : par
exemple, trouver les solutions d'équations, dériver, intégrer, calculer
des transformées de Laplace. Voir la [Documentation](http://doc.sagemath.org/html/en/constructions/)
pour plus d'exemples.

## Résolution d'équations

La fonction ``solve`` résout des équations. Pour l'utiliser, il convient
de spécifier d'abord les variables. Les arguments de ``solve`` sont
alors une équation (ou un système d'équations) suivie des variables à 
résoudre.

::
    sage: x = var('x')
    sage: solve(x^2 + 3*x + 2, x)
    [x == -2, x == -1]


On peut résoudre une équation en une variable en fonction des autres :

::

    sage: x, b, c = var('x b c')
    sage: solve([x^2 + b*x + c == 0],x)
    [x == -1/2*b - 1/2*sqrt(b^2 - 4*c), x == -1/2*b + 1/2*sqrt(b^2 - 4*c)]

On peut également résoudre un système à  plusieurs variables :

::

    sage: x, y = var('x, y')
    sage: solve([x+y==6, x-y==4], x, y)
    [[x == 5, y == 1]]

L'exemple suivant, qui utilise Sage pour la résolution d'un système
d'équations non-linéaires, a été proposé par Jason Grout. D'abord, on
résout le système de façon symbolique :

::

    sage: var('x y p q')
    (x, y, p, q)
    sage: eq1 = p+q==9
    sage: eq2 = q*y+p*x==-6
    sage: eq3 = q*y^2+p*x^2==24
    sage: solve([eq1,eq2,eq3,p==1],p,q,x,y)
    [[p == 1, q == 8, x == -4/3*sqrt(10) - 2/3, y == 1/6*sqrt(5)*sqrt(2) - 2/3], [p == 1, q == 8, x == 4/3*sqrt(10) - 2/3, y == -1/6*sqrt(5)*sqrt(2) - 2/3]]

Nous vous recommandons fortement de bien étudier la documentation de [[sagemath]]. Vous en aurez pour quelques heures, mais cela vous sera bien utile pour la suite !