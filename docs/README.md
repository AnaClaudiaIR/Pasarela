MODIFICACIONES:
	
	* Cambiar el sprite al blob.
	
	* Cambiar los colores
	
	* Cambiar el hueco por una pared que hay que saltar, por tanto hay que modificar los valores iniciales de gravedad y 
	velocidad del salto para poder superarlo pues con los valores iniciales no llega.
	
	* Modificar velocidad de salto y gravedad:
		
		* Valor inicial de gravedad: 950 -- Valor final: 200
		
		* Valor inicial velocidad salto: 365 -- Valor final: 350
		
	* Se esperaba que el sprite saltará más alto, y tardará más en bajar debido a la gravedad más baja. 
	
	* Al modificar el frenado, el sprite resbala ligeramente menos, mayor fuerza de rozamiento:
		
		* Valor inicial frenado: 190 -- Valor final: 300.
	
	* Ajustando todos lo valores a 999999, el sprite no se mueve y se queda flotando en el aire, rompiendo el control. 
	
	Al saltar, el sprite va más alto, superando el obstaculo. Debido a la gravedad mucho más baja, el sprite tarda más en caer, 
	además de llegar mucho más lejos y por tanto haciendo más dificíl controlarlo.
	
	Lo ideal sería modificar la gravedad a unos valores entre 300-400 para evitar este problema. La velocidad de salto puede que 
	necesite ser modificada también acorde a la gravedad, pues si la gravedad es muy alta la velocidad de salto no tendrá mucho efecto en el sprite. 
	En resumen, que tanto la gravedad como la velocidad de salto sean de valores similares. 
	
	Las modificaciones se llevan a cabo en el inspector de "Jugador". Hicieron falta unos 5 intentos para poder ajustar bien la gravedad y la velocidad de salto. 
