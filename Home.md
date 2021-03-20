# Actividad de Reposición
## Introducción
En esta actividad crear un programa en lenguaje ensamblador que realizara iterativamente el cálculo de los primeros 19 dígitos de la serie de Fibonacci.
La serie de Fibonacci consiste en una serie numérica natural, la cual es compuesta de la suma de los últimos dos dígitos de la serie.

Por ejemplo:

La lista comienza por los números 1 y 1, por lo que el siguiente dígito se calcula de esta manera

  	1+1=2

Puesto que hay un nuevo dígito, para el cálculo del siguiente número de la serie, se tomará en cuenta el 1 y 2

  	1+2=3

De esta manera, al desplazar su último y penúltimo dígito, la serie seguirá creciendo con ese mismo comportamiento

	2+3=5
	3+5=8
	5+8=13
	...
## Explicación del código
### Planteamiento en C
Para crear el codigo, primero se debe pensar en un algoritmo. Para ello, sabemos que se requiere de un un sistema While el cual salga hasta que se haya llegado a la iteración del resultado buscado. Dentro de este while, deberemos ir desplazando dos variables, el penúltimo y último dígito resuelto en la lista, por lo que éstos serán acumuladores que, conforme la lista crezca, irán actualizando sus valores con el comportamiento descrito previamente. De ésta manera, el codigo luce asi:

	while(iteración>0){
		y += x;
		x += y;
		iteración--;
	}
Pero, ¿cómo hacer que estás variables logren comenzar con dos dígitos _1_? (1+1=2). Muy fácil, si se inicializan las variables como _x=1, y=0_, podemos crear una primera iteración que comience _0,1_ y comenzar la siguiente con _1,2_. Ahora, ¿cómo omitimos ese primer 0 (puesto que se indicó que no se tomara en cuenta el _0_ inicial)? La manera más fácil es omitir la impresión de ese dato. Esto se hace preguntando si está en su primera iteración, en caso de que lo sea, omitimos la impresión del valor inicial de _y_ (y=0) y solamente imprimir el valor inicial en _x_ (x=1). Ahora el código luce así:

	int x = 1;
	int y = 0;
	
	while(iteración>0){
		if (iteración == primera iteración?){
			printf("%d\n", x);
		}
		else{
			printf("%d\n", y);
			printf("%d\n", x);
		}
		y += x;
		x += y;
		iteración--;
	}
Puesto que el ejercicio indica imprimir los primeros 19 dígitos de la secuencia, si se toma en cuenta que por cada iteración se imprimen dos valores y que la serie realmente toma en cuenta el 0, en 10 iteraciones se podrá obtener el número de dígitos indicados

	it = (19+1)/2 = 10
Por lo que finalmente podemos crear las condiciones para nuestras condicionales. Ahora, si tenemos un contador en un _while_, ¿no es mejor tomar en cuenta un _for_? Por supuesto. Dicho esto, el código finalmente queda estructurado asi:

	int x = 1;
	int y = 0;

	for(int it = 10; it > 0; it--){
		if (it == 10){
			printf("%d\n", x);
		}
		else{
			printf("%d\n", y);
			printf("%d\n", x);
		}
		y += x;
		x += y;
	}
Sin embargo, para un flujo más digerible para su traducción en lenguaje ensamblador, se tomará en cuenta su diseño en un while, el cual luce asi:

	int x = 1;
	int y = 0;
	int it = 10;
	
	while(it>0){
		if (it == 10){
			printf("%d\n", x);
		}
		else{
			printf("%d\n", y);
			printf("%d\n", x);
		}
		y += x;
		x += y;
		it--;
	}
### Traducción a Marie.js
El código estará dividido en 3 secciones:
* Loop: aquellas instrucciones que deberán suceder en todas las iteraciones hasta que el código termine
* Primera Iteración: Se espera sólo la impresión del valor de la variable _x_
* Demás Iteraciones: Se espera la impresión de las variables _x_ y _y_

Para realizar el _if(it == 10)_, la manera correcta de hacerlo será llamar el contenido actual de la variable it, comparar su diferencia con una constante _ten_ de valor 10, y si esta diferencia es igual a 0, sabremos que acaba de iniciar. Con la operación _Skipcond 400_, si la diferencia es True, procederá a hacer un salto de línea, y viceversa. Por consiguiente, si queremos que el salto lo lleve a realizar un código excepción de primera iteración, deberá realizar un salto hacía ese conjunto de datos (sólo la impresión del contenido de _x_). De lo contrario, el código deberá realizar otro conjunto de instrucciones que le corresponda al resto de las iteraciones (la impresión del contenido de _x_ y _y_).

	load it
	Subt ten /ten = 10 
	Skipcond 400 / it-ten == 10 ?
	jump normal /no, is not first iteration
	jump first /yes, it is first iteration
		
	normal,	load Y /print y
		Output
	first,	load X /print x
		Output
Posteriormente, se debe crear un loop, este tambien trabaja con base a la variable _it_. Al pasar cada iteración, se deberá restar 1 a la variable en cada iteración para hacer finito el loop. La condición de salida será cuando _it = 0_, al tener casi el mismo comportamiento del if, la estructura es muy similar. Sólo que, en esta ocasión, se modificará la variable. Mientras el valor de _it_ no llegue a 0, el loop deberá volver a comenzar y realizar todo su contenido.

	Load it /iteración --
	Subt one
	Store it

	Skipcond 400 / Are we done? (it == 0 ?)
	Jump loop / no; repeat loop
	/ yes; exit the loop
Y por último, solo falta realizar el avance de la serie, es decir, el corrimiento de ambas variables. Siendo la suma de si mismos con el valor de la otra variable, sólo se debe cargar el valor de la variable en el acumulador y sumarle el valor de la otra, para así, volverlo a guardar en la primera variable. De igual manera sucede para la otra.

	load Y /y += x
	add X
	Store Y
	
	load X /x += y
	add Y
	Store X
Claro que esto deberá ser reacomodado como se ve en la siguiente sección y deberá ser finalizado con la instrucción _halt_. Como en cualquier lenguaje, la declaración de las variables y constantes es fundamental para su funcionamiento. Por ende, se declaran todas con su respectivo valor/valor inicial.

	X, DEC 1
	Y, DEC 0
	it, DEC 10
	one, DEC 1
	ten, DEC 10
## Código
	loop,	load it
		Subt ten
		Skipcond 400 / it == 10 ?
		jump normal
		jump first 
		
	normal,	load Y /print y
		Output
	first,	load X /print x
		Output
		
		load Y /y += x
		add X
		Store Y
		
		load X /x += y
		add Y
		Store X
		
		Load it /iteración --
		Subt one
		Store it

		Skipcond 400 / Are we done?
		Jump loop / no; repeat loop
		/ yes, so exit the loop
		
	Halt
		
	X, DEC 1
	Y, DEC 0
	it, DEC 10
	one, DEC 1
	ten, DEC 10
## Output
	1
	1
	2
	3
	5
	8
	13
	21
	34
	55
	89
	144
	233
	377
	610
	987
	1597
	2584
	4181
## Video de demostración
[Link de Drive](https://drive.google.com/file/d/1V44xRAUM8sLHQsJMjnJzzK486ON5F79A/view?usp=sharing)