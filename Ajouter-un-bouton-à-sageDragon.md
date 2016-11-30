Afin de créer un nouveau bouton sage, vous devez tout simplement modifier la fonction 
`
/*
	** Display input cell
	*/
	var click_on_button = function(){
		//Permet de rafraichir le DOM et d'ajouter nos fonctionnalités
		// On écoute sur le bouton factor
		$("body").on('click','button[title =\"sageButtonFactor\"]', function() {
			var cell = Jupyter.notebook.get_cell(Jupyter.notebook.get_selected_cells_indices());

			//On factorise notre entrée
			factor(cell);
		});
		// On écoute sur le bouton solve
		$("body").on('click','button[title =\"sageButtonSolve\"]', function() {
			var cell = Jupyter.notebook.get_cell(Jupyter.notebook.get_selected_cells_indices());

			//On factorise notre entrée
			solve(cell);
		});		
		// On écoute sur le bouton Plot
		$("body").on('click','button[title =\"sageButtonPlot\"]', function() {
			var cell = Jupyter.notebook.get_cell(Jupyter.notebook.get_selected_cells_indices());

			//On plot notre entrée
			plot(cell);
		});
			// On écoute sur le bouton Diff
		$("body").on('click','button[title =\"sageButtonDiff\"]', function() {
			var cell = Jupyter.notebook.get_cell(Jupyter.notebook.get_selected_cells_indices());

			//On diff notre entrée
			diff(cell);
		});
	};
`

Et rajouter ces lignes en modifiant les noms de variable.


`
$("body").on('click','button[title =\"sageButtonNOM_FONCTION\"]', function() {
			var cell = Jupyter.notebook.get_cell(Jupyter.notebook.get_selected_cells_indices());
			//On diff notre entrée
			NOM_FONCTION_EXECUTE_PAR_BOUTTON(cell);
		});
`