Apartat 1 2 3: ho he fet segin les instruccions, no hi ha més misteri.

4: amb el seguent codi recuperava n parell de cartes:
`var options_data = {
	cards:2, dificulty:"hard"
};

var json = localStorage.getItem("config");
	if(json)
		options_data = JSON.parse(json);`


created: function(){
		this.num_cards = options_data.cards;

5: Amb el seguent codi he fet que les cartes es mostrin x segons depenent la dificultat
//Les cartes per defecte les mostro.
for (var i = 0; i < this.items.length; i++){
			this.current_card.push({done: false, texture: this.items[i]});
		}

//Set dificultad

		tiempoMostrar = [1500,600,150]; // E/N/H
		penalizacionError = [15,30,40]  // E/N/H
		//Mostrar cartas al inicio
		mostrandoCartas = true;
		obj = this;
		function comienzaElJuego() //Oculta les cartes
		{
			for(var i = 0; i < obj.items.length; i++)
				Vue.set(obj.current_card, i, {done: false, texture: back});	
				
			mostrandoCartas = false				
		}		
		switch(options_data.dificulty){
			case "easy":
				i_dif = 0;

			break;
			case "normal":
				i_dif = 1;
				break;
			case "hard":
				i_dif = 2;
			break;
		}
		setTimeout(comienzaElJuego, tiempoMostrar[i_dif]); // temporitzador

return 100 - this.bad_clicks * penalizacionError[i_dif]; // he modificat aquesta linia perque els punts els desconti mes o menys depenent de la dificultat.