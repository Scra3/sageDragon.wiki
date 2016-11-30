![Logo](http://gastonsanchez.com/images/blog/mathjax_logo.png)

***

**[[MathJax]]** est une bibliothèque logicielle [[JavaScript]] cross-browser qui **affiche les formules mathématiques dans des navigateurs web**, en utilisant les balises de [[LaTeX]] ou de MathML1. [[MathJax]] est distribué comme logiciel open-source sous licence Apache.
Il charge des composants seulement quand c'est nécessaire et peut être étendu pour inclure de nouvelles fonctionnalités selon vos besoins. Il est également configurable selon vos envies et possède une riche API. Il fournit également une bonne documentation sur leur site internet.
[[jupyter]] utilise [[mathJax]] pour appliquer un rendu [[LaTeX]]

***

##  Les APIs

Les liens suivants documentent les différents composants [[MathJax]]. Ceux-ci sont implémentés en tant qu'objets [[JavaScript contenus dans la variable globale unique, __MathJax__.

***

* [Object MathJax.Hub](http://docs.mathjax.org/en/latest/api/hub.html )

***

C'est la structure principale de contrôle pour [[MathJax]]. C'est là que les **jax** (= processus d'entrée/sorties de [[MathJax]]. Le code est dans le répertoire [[MathJax]]/jax) d'entrée et de sortie sont liés ensemble, et c'est ce qui **gère le traitement des balises <script>** [[MathJax]]. Le traitement des mathématiques sur la page peut nécessiter le chargement de fichiers externes (lorsque les mathématiques incluent des fonctionnalités moins courantes, par exemple celles définies dans un fichier d'extension) et que le chargement des fichiers est asynchrone, un certain nombre des méthodes ci-dessous peuvent être renvoyées. Avant que leurs actions ne soient terminées. Pour cette raison, ils incluent des fonctions de rappel qui sont appelées lorsque l'action est terminée. **Ils peuvent être utilisés pour synchroniser les actions qui exigent que les mathématiques soient terminées avant que ces actions ne se produisent.** Reportez-vous à la documentation Utiliser des rappels pour plus de détails.

***

* [MathJax.Ajax object](http://docs.mathjax.org/en/latest/api/ajax.html)

***

L'objet MathJax.Ajax contient les données et les fonctions pour **gérer le chargement des modules externes**. Les modules ne sont chargés qu'une seule fois, même s'ils sont appelés en plusieurs endroits. Le chargement des fichiers est asynchrone et donc le code qui demande un module externe continuera à s'exécuter même si ce module n'a pas terminé le chargement, il est donc important d'être conscient des problèmes de synchronisation qui peuvent en résulter. De même, créer ou charger des feuilles de styles est une action asynchrone. En particulier, toutes les actions qui reposent sur le fichier ou la feuille de style chargée doivent être retardées jusqu'à ce que le fichier ait été complètement téléchargé.

Toute opération qui pourrait provoquer le chargement d'un fichier ou d'une feuille de style doit être synchronisée avec le reste du code via de tels rappels. Puisque le traitement des mathématiques peut entraîner le chargement des fichiers (par exemple, un balisage peu utilisé peut être implémenté dans une extension chargée uniquement lorsque ce balisage est utilisé), **tout code qui compose dynamiquement les mathématiques devra être structuré pour utiliser des rappels et ainsi garantir que les mathématiques ont été complètement traitées avant que le code tente de l'utiliser.** 

***

* [MathJax.HTML object](http://docs.mathjax.org/en/latest/api/html.html)

***

L'objet MathJax.HTML fournit des routines pour **créer des éléments HTML et les ajouter à la page**, et en particulier, il contient le code qui traite les extraits HTML de MathJax et les transforme en objets DOM réels. Il met également en œuvre les méthodes utilisées pour gérer les cookies utilisés par MathJax.

***

* [MathJax.CallBack class object](http://docs.mathjax.org/en/latest/api/callback.html)

***

L'objet MathJax.Callback est l'un des principaux mécanismes utilisés par MathJax pour synchroniser ses actions avec celles qui se produisent de façon asynchrone, comme le chargement de fichiers et de feuilles de style. Un objet de rappel est utilisé pour lier l'exécution d'une fonction à la fin d'une action asynchrone. 

* [MathJax.HTML object][http://docs.mathjax.org/en/latest/api/queue.html MathJax.CallBack.Queue class]     --------------------
Un objet Queue est utilisé pour **coordonner une séquence d'actions afin qu'elles soient exécutées l'une après l'autre**, même lorsqu'une action doit attendre qu'un processus asynchrone soit terminé. Cela garantit que les opérations sont effectuées dans le bon ordre, même lorsque le code doit attendre une autre action. 

***

* [MathJax.CallBack.Signal class](http://docs.mathjax.org/en/latest/api/signal.html)

***

Un objet Signal est utilisé pour faire **connaître le fait que MathJax a effectué certaines actions**, en donnant à d'autres codes en cours d'exécution sur la page web la **possibilité de réagir à ces actions**.

***

[Plus de choses](http://docs.mathjax.org/en/latest/index.html#advanced-topics)

***

* Un exemple concret

Voici un code d'exemple.

`<!DOCTYPE html>`
`<html>`
	`<head>`
		`<title>MathJax Dynamic Math Test Page</title>`
		`<style id="hide-math">`
			`math {display:none}`
		`</style>`
        
		`<script type="text/x-mathjax-config">`
		`MathJax.Hub.Register.StartupHook("NativeMML Jax Ready",function () {`
 				`document.getElementById("hide-math").disabled = true;`
		`});`
		`</script>`
		
		`<script type="text/x-mathjax-config">`
		`// Définition des délimiteurs inlineMath pour le préprocesseur tex2jax (http://docs.mathjax.org/en/latest/options/tex2jax.html)`
		`MathJax.Hub.Config({`
			`tex2jax: { inlineMath: [["$","$"],["\\(","\\)"]] }`
		`});`
		`</script>`
		`<script type="text/javascript"`
			`src="http://cdn.mathjax.org/mathjax/latest/MathJax.js?config=TeX-AMS_HTML-full">`
		`</script>`
	`</head>`
	`<body>`
        
	`<script>`
		`(function () {`

			`// Création d'une queue qui permettront d'éxécuter `
			`// les opération qu'on push à l'intérieur`
			`var QUEUE = MathJax.Hub.queue;`
			`var math = null;`
             
			`//  Récupérer l'élément jax quand Mathjax le produit.`

			`QUEUE.Push(function (){`
				`math = MathJax.Hub.getAllJax("MathOutput")[0];`
			`});`
             
			`//  L'évenément qui va change la sortie par rapport`
			`//  a ce que l'utilisateur rentre`
			`window.UpdateMath = function (TeX) {`
				`QUEUE.Push(["Text",math,"\\displaystyle{"+TeX+"}"]);`
			`}`
		`})();`
	`</script>`
        
	Type some TeX code:
	`<input id="MathInput" size="50" onchange="UpdateMath(this.value)" />`
	`<p>`

	`<div id="MathOutput" style="cursor:pointer">`
		`You typed: ${}$`
	`</div>`
        
	`<div id="event"></div>`
        
	`<script type="text/javascript">`
	`(function () `
		`{`
            
		`//  Afficher l'élément MathJax dans la div "event"`
		`var outputDiv = document.getElementById("event");`

		
		`var PRINT = function (text) {outputDiv.innerHTML = text+"<br/>"+outputDiv.innerHTML}`
             
		`//  Div qui contient les "math", l'équation`
		`var MathDiv = document.getElementById("MathDiv");`
             
		`//  Élément courant surligné`
		`var lastTarget = null;`

		`// variable qui contient le jax `
		`var jax = MathJax.Hub.getJaxByInputType("math/tex","MathOutput");`
             
		`//  Surligner l'élément sur lequel on a cliqué et l'enlever`
		`//  de l'ancien élément`
		`MathOutput.onclick = function (event) `
		`{`
			`if (!event) {`
				`event = window.event`
			`}`
			`var target = event.toElement || event.target;`

			`while (target && !target.id) {`
				`target = target.parentNode`
			`}`
			
			`if (lastTarget) {`
				`lastTarget.style.backgroundColor = ""`
			`}`
			`target.style.backgroundColor = "red"; `
			`lastTarget = target;`
             		
			`// afficher dans la div "event" l'élément sur lequel on a cliqué.`
			`PRINT("J'ai clique sur "+target.id+"\n");`
             
			`var mathelms = MathJax.Hub.getJaxByInputType("math/tex");`

             	`}`
             
             `})();`
            `</script>`
    `</body>`

Le code ci-dessus nous montre qu'il est possible d'agir sur les éléments d'un arbre MathJax (MathML) mais il ne permet pas d'accéder aux variables, seulement les 'spans'. Tester le code, vous verrez par vous-même. 


Voici un autre code d'exemple :

`<head>`
`<script src="https://ajax.googleapis.com/ajax/libs/jquery/2.1.3/jquery.min.js"></script>`
`<script src="https://cdn.mathjax.org/mathjax/latest/MathJax.js?config=TeX-AMS-MML_HTMLorMML"></script>`
`<script>`
	`MathJax.Hub.Config({`
		`tex2jax: {inlineMath: [['$','$'], ['\\(','\\)']]},`
		`skipStartupTypeset: true`
	`});`
`</script>`
`</head>`
	`<p>`
		`$$ z = x^2 - y^2, $$`
		`$$ \int_{-\infty}^{\infty} e^{-x^2} \, dx, $$`
		`$$ \sum_{n = 1}^{\infty} \frac{1}{n^2} $$`
	`</p>`
	`<script>`
	`$(function() `
	`{`
		`MathJax.Hub.Queue(typeset);`
                
		`function typeset() {`
			`MathJax.Hub.Typeset(document.body, getMathFromFormula);`
		`}`
                
		`function getMathFromFormula() {`
			`var jax = MathJax.Hub.getJaxByInputType("math/tex");`
			`jax.forEach(function(e) `
			`{`
				`var text = e.originalText;`
				`'<span ><p>'+text+'</p></span>';`
				`$(html).insertAfter("#"+e.inputID+"-Frame");`
			`});`
		`}`
	`});`
`</script>`

Le code ici nous montre une autre manière d'extraire des informations des formules MathJax. On récupère les jax -> **var jax = MathJax.Hub.getJaxByInputType("math/tex");**, c'est à dire toutes les formules écrites en MathJax et on va agir sur celle-ci via la fonction suivante **jax.forEach(function(e)**. On va seulement récupérer le code qui était en entrée avant l'affichage en Latex.

On a donc exposé ici plusieurs manières d'agir sur des formules affichées en Latex. Les possibilités sont multiples et MathJax propose de nombreuses méthodes pour faire tout cela.