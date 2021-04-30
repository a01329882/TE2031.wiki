# Uso y almacenamiento de Memoria EEPROM de 256KB (24LC256) por medio de I2C
Ingenieritos Pop
* Roberto López Orea A01329882
* Iván Jesús Vázquez Rivera A01329911
* Luis Alfredo Pérez Rentería A01329646
* Ian Calhy Vázquez Domínguez A01423732
## Introducción
En este proyecto parcial se continuó trabajando sobre una Raspberry PI 3. En este proyecto se implemento un programa escrito en Python3 que permite escribir 20 datos distintos en las 20 primeras localidades de memoria de una EEPROM 24LC256. Los datos ingresados por el usuario a través de la terminal, serán almacenados para realizar las siguientes operaciones según su contenido:

1. Las localidades pares se suman y se almacena el resultado en la localidad 21
2. Las localidades nones se restan y se almacena el resultado en la localidad 22
3. Las localidades que son número primo se multiplican y se almacenan en la localidad 23
4. Las localidades que son múltiplo de 3 se eleva cada valor al cuadrado y se suman y se almacena en la localidad 24

Ya realizadas las operaciones, los datos usados en cada una de éstas y los resultados serán mostrados por medio de una pantalla OLED conectada en el mismo I2C. Después de mostrar los resultados en la pantalla OLED, el usuario podrá escribir en las localidades 21 a 24 con los valores que él decida; para posteriormente, sumar estos nuevos 4 datos al resultado de la suma de las localidades pares (véase punto 1.) e imprimir el resultado en la pantalla OLED.
***
## Desarrollo
### Configuraciones
Código de configuración de la pantalla OLED

	# Change these
	# to the right size for your display!
	WIDTH = 128
	HEIGHT = 64  # Change to 64 if needed
	BORDER = 5

Código de configuración del I2C

	# Use for I2C.
	i2c = board.I2C()
	oled = adafruit_ssd1306.SSD1306_I2C(WIDTH, HEIGHT, i2c, addr=0x3C, reset=oled_reset)
### Funciones
* leerBloque(_número de localidades a guardar_)

En esta función se crea una lista la cual será llenada según los valores de los datos guardados en el número de localidades especificados. La función regresa la lista creada.

	def leerBloque (n):
	    arreglo = []
	    for i in range (n):
	        arreglo.append(bus.read_byte(address))
	    return arreglo
* primo(_número_)

Esta función recibe el contenido de la localidad a analizar para checar si éste es primo o no.

	def primo(a):
	    for n in range(2, a):
	        if a % n == 0:
	            return False
	    return True
* multiplicar(_lista_)

La función recibe una lista y regresa la multiplicación de cada uno de sus valores.

	def multiplicar(s):
	    res = 1
	    for y in range(len(s)):
	        res *= s[y]
	    return res

* sumarcuadrados(_lista_)

La función recibe una lista y regresa la suma de los cuadrados de cada uno de sus valores.

	def sumarcuadrados(d):
	    res = 0
	    for y in range(len(d)):
	        res += d[y]*d[y]
	    return res
* imprimirOled(_mensaje_)

Esta función imprime el mensaje recibido en la pantalla. Primero se limpia el contenido de la pantalla para después insertar e imprimir un nuevo mensaje.

	def imprimirOled(text):
	    oled.fill(0)
	    image = Image.new("1", (oled.width, oled.height))
	    draw = ImageDraw.Draw(image)
	    font = ImageFont.load_default()
	    # Draw Some Text
	    (font_width, font_height) = font.getsize(text)
	    draw.text(
	    (oled.width // 2 - font_width // 2, oled.height // 2 - font_height // 2),
	    text,
	    font=font,
	    fill=255,)
	    oled.image(image)
	    oled.show()
	    #texto = text.decode("utf-8")
	    #print (texto)

* imprimirArreglo(_lista_)

Esta función recibe una lista para mandar cada uno de los mensajes a la función imprimirOled(). El delay permite al usuario ver el mensaje por 1 segundo.

	def imprimirArreglo(b):
	    for x in range(len(b)):
	        imprimirOled(str(b[x]))
	        time.sleep(1)

### Main

`.SMBus(1)` es una función que comunica al bus de I2C. `address` es la dirección física del I2C de la memoria en la Raspberry. `regmsbyte` es el byte más significativo en un registro. `reglsbyte` es el byte menos significativo en un registro. Posteriormente, se crea una lista `valores` la cual recibe en su primera localidad el bit menos significativo, esto será necesario para especificar en qué localidad del bloque completo deberá empezar.

	bus = smbus.SMBus(1)
	address = 0x50
	regmsbyte = 0x00
	reglsbyte = 0x00
	valores = []
	valores.append(reglsbyte)

En este for se solicitan los 20 datos a utilizar. Mientras estos datos no quepan en un byte (0-255), no se tomarán en cuenta. Después, se insertarán dentro de la lista `valores`.

	for i in range (20):
	    entrada = -1
	    while (entrada<0 or entrada>255):
	        entrada = int(input("Ingrese un numero entre 0 y 255. Numero ["+str(i)+"]: "))
	    valores.append(entrada)

Como comprobación, en terminal se manda a imprimir el contenido de la lista completa. `bus.write_i2c_block_data()` solicita la dirección física de la memoria, su byte más significativo, y como último parámetro, una lista que empieza con la localidad del byte menos significativo y los valores a guardar. El delay se encarga de darle tiempo a la memoria de almacenar toda su información. Finalmente se reubica al comienzo la memoria y se crean las listas a ser usadas para las operaciones a realizar.

	print(valores)
	bus.write_i2c_block_data(address,regmsbyte,valores)
	time.sleep(0.5)
	bus.write_i2c_block_data(address,regmsbyte,[reglsbyte])
	pares = []
	impares = []
	primos = []
	multDeTres = []

En este proceso se llenan unas listas conforme a las operaciones a realizar en función de las localidades de la memoria.

	for i in range (20):
	    temp = int(bus.read_byte(address))
	    if (i+1)%2 == 0:
	        pares.append(temp)
	    else:
	        impares.append(temp)
	    if primo(i+1):
	        primos.append(temp)
	    if (i+1)%3 == 0:
	        multDeTres.append(temp)

Esta sección se encarga de la impresión de los datos usados en cada una de las operaciones.

	imprimirOled("Pares: ")
	time.sleep(1)
	imprimirArreglo(pares)
	imprimirOled("Impares: ")
	time.sleep(1)
	imprimirArreglo(impares)
	imprimirOled("Primos: ")
	time.sleep(1)
	imprimirArreglo(primos)
	imprimirOled("Multiplos de 3: ")
	time.sleep(1)
	imprimirArreglo(multDeTres)

Para el almacenamiento de los resultados, se requirió de la función `to_bytes()` para convertir el resultado de cada una de las operaciones en un número de 4 bytes (comenzando por el más significativo especifiacado por el parámetro "big"), para posteriormente ser almacenados en las localidades 21, 22, 23, y 24. 

	respares = sum(pares).to_bytes(4,"big")
	resimpares = (sum(impares)).to_bytes(4,"big")
	resprimos = (multiplicar(primos)).to_bytes(4,"big")
	resmult = (sumarcuadrados(multDeTres)).to_bytes(4,"big")

En este bloque se imprimen en la pantalla OLED los resultados obtenidos en las 4 operaciones a realizar con un delay de 1 segundo para su visualización

	imprimirOled("Suma de pares ")
	time.sleep(1)
	imprimirOled(str(sum(pares)))
	time.sleep(1)
	imprimirOled("Resta de impares ")
	time.sleep(1)
	imprimirOled(str(-sum(impares)))
	time.sleep(1)
	imprimirOled("Multiplicacion de primos ")
	time.sleep(1)
	imprimirOled(str(multiplicar(primos)))
	time.sleep(1)
	imprimirOled("Suma cuadrados multiplos 3")
	time.sleep(1)
	imprimirOled(str(sumarcuadrados(multDeTres)))
	time.sleep(1)

Para el almacenamiento de los 4 resultados, se hizo una conversión a 4 bytes para tener un rango más amplio de los posibles resultados a obtener. Dicho esto, para la escritura en las 4 localidades, se almacenan a partir de la dirección 20 el resultado de cada una de ellas. Finalmente se le da un delay de medio segundo para poder almacenar la información en la memoria.

	bus.write_i2c_block_data(address,regmsbyte,[20, int(respares[0]),int(respares[1]),int(respares[2]),int(respares[3]),
	                                            int(resimpares[0]),int(resimpares[1]),int(resimpares[2]),int(resimpares[3]),
	                                            int(resprimos[0]),int(resprimos[1]),int(resprimos[2]),int(resprimos[3]),
	                                            int(resmult[0]),int(resmult[1]),int(resmult[2]),int(resmult[3])])
	time.sleep(0.5)

En este bloque, se hace la impresión de los resultados de las operaciones en terminal.

	bus.write_i2c_block_data(address,regmsbyte,[20])
	print("Suma pares: "+str(int.from_bytes(leerBloque(4),"big")))
	print("Suma impares: "+str(-int.from_bytes(leerBloque(4),"big")))
	print("Multiplicacion primos: "+str(int.from_bytes(leerBloque(4),"big")))
	print("Suma cuadrados: "+str(int.from_bytes(leerBloque(4),"big")))

Enseguida, según lo solicitado, se leen 4 nuevos datos para ser introducidos por el usuario en las localidades 21, 22, 23, y 24. Puesto que los resultados no fueron introducidos dentro de la lista `valores`, se puede usar la función `append()` para almacenar estos 4 nuevos datos en la lista, y ser usados en la última operación a realizar. Posteriormente se sustituyen los nuevos datos en sus respectivas localidades, se vacía la lista de números pares previamente creada, y finalmente se vuelve a reubicar la memoria en la dirección 0 para su lectura.

	for i in range (4):
	    entrada = -1
	    while (entrada<0 or entrada>255):
	        entrada = int(input("Ingrese un numero entre 0 y 255. Numero ["+str(i)+"]: "))
	    valores.append(entrada)
	bus.write_i2c_block_data(address,regmsbyte,valores)
	time.sleep(0.5)
	pares.clear()
	bus.write_i2c_block_data(address,regmsbyte,[reglsbyte])

Finalmente se realiza la operacion de la suma de pares más las últimas 4 localidades recién insertadas. El resultado obtenido es impreso tanto en terminal como en la pantalla OLED. En la pantalla OLED se finaliza el programa imprimiendo el mensaje "Finalizado".

	for i in range (24):
	    temp = int(bus.read_byte(address))
	    if (i+1)%2 == 0:
	        pares.append(temp)
	    else:
	        if ((i+1)>20):
	            pares.append(temp)
	imprimirOled(str(sum(pares)))
	print(sum(pares))
	time.sleep(3)
	imprimirOled("Finalizado")
## Input
	1
	3
	5
	2
	2
	4
	6
	8
	9
	3
	12
	14
	1
	4
	6
	3
	8
	10
	4
	6
## Código
Véase [Código del programa](https://github.com/a01329882/TE2031/blob/SegundoExamenParcial/Examen2Practico)
## Output (Terminal)
	
	Ingrese un numero entre 0 y 255. Numero [0]: 1
	Ingrese un numero entre 0 y 255. Numero [0]: 1
	Ingrese un numero entre 0 y 255. Numero [1]: 3
	Ingrese un numero entre 0 y 255. Numero [2]: 5
	Ingrese un numero entre 0 y 255. Numero [3]: 2
	Ingrese un numero entre 0 y 255. Numero [4]: 2
	Ingrese un numero entre 0 y 255. Numero [5]: 4
	Ingrese un numero entre 0 y 255. Numero [6]: 6
	Ingrese un numero entre 0 y 255. Numero [7]: 8
	Ingrese un numero entre 0 y 255. Numero [8]: 9
	Ingrese un numero entre 0 y 255. Numero [9]: 3
	Ingrese un numero entre 0 y 255. Numero [10]: 12
	Ingrese un numero entre 0 y 255. Numero [11]: 14
	Ingrese un numero entre 0 y 255. Numero [12]: 1
	Ingrese un numero entre 0 y 255. Numero [13]: 4
	Ingrese un numero entre 0 y 255. Numero [14]: 6
	Ingrese un numero entre 0 y 255. Numero [15]: 3
	Ingrese un numero entre 0 y 255. Numero [16]: 8
	Ingrese un numero entre 0 y 255. Numero [17]: 10
	Ingrese un numero entre 0 y 255. Numero [18]: 4
	Ingrese un numero entre 0 y 255. Numero [19]: 6
	[0, 1, 3, 5, 2, 2, 4, 6, 8, 9, 3, 12, 14, 1, 4, 6, 3, 8, 10, 4, 6]
	Suma pares: 57
	Suma impares: -54
	Multiplicacion primos: 69120
	Suma cuadrados: 454
	Ingrese un numero entre 0 y 255. Numero [0]: 10
	Ingrese un numero entre 0 y 255. Numero [1]: 11
	Ingrese un numero entre 0 y 255. Numero [2]: 12
	Ingrese un numero entre 0 y 255. Numero [3]: 13
	103
## Output de Pantalla OLED
[Link del Video](https://youtu.be/iGiKPkvjgHg)

	Pares:
	3
	2
	4
	8
	3
	14
	4
	3
	10
	6
	Impares:
	1
	5
	2
	6
	9
	12
	1
	6
	8
	4
	Primos:
	1
	3
	5
	2
	6
	12
	1
	8
	4
	Multiplos de 3:
	5
	4
	9
	14
	6
	10
	Suma de pares
	57
	Resta de impares
	-54
	Multiplicacion de primos
	69120
	Suma cuadrados multiplos 3
	454
	103
	Finalizado
## Referencias
[Recursos de Clase](https://sites.google.com/tec.mx/te2031etr/p%C3%A1gina-principal/temas?authuser=0)

[smbus2](https://pypi.org/project/smbus2/)