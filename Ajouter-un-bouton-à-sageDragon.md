Afin de créer un nouveau bouton sage, vous devez tout simplement modifier la fonction 

![](http://image.prntscr.com/image/eb8b861ffa1f447fa60cbbee8773931f.png)


$("body").on('click','button[title =\"sageButtonNOM_FONCTION\"]', function() {
			var cell = Jupyter.notebook.get_cell(Jupyter.notebook.get_selected_cells_indices());
			//On diff notre entrée
			NOM_FONCTION_EXECUTE_PAR_BOUTTON(cell);
		});
`