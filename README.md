# Quinto-lote-easy


# Ejercicio 41: Find the Difference

## Idea del algoritmo

El problema da dos textos de letras minusculas, s y t. El texto t se formo revolviendo las letras de s y agregando una letra mas en una posicion cualquiera. Hay que regresar esa letra que se agrego. Por ejemplo, con s = "abcd" y t = "abcde" la respuesta es 'e'.

Mi solucion lleva la cuenta de las letras con un arreglo llamado conteo de 26 casillas, una por cada letra del abecedario (la casilla 0 es la a, la 1 es la b, y asi hasta la 25 que es la z). Sumo las letras de s y resto las de t. Como t tiene las mismas letras que s y una mas, todas las casillas quedan en 0 menos la de la letra agregada, que queda en -1.

Mi solucion funciona asi:

1. Creo el arreglo conteo con 26 casillas, todas en 0.
2. Recorro s con la variable i. Para cada letra calculo posicion restando la letra 'a' (asi la a da 0, la b da 1, etc.) y le sumo 1 a conteo[posicion].
3. Recorro t con la variable i. Para cada letra calculo posicion de la misma forma y le resto 1 a conteo[posicion].
4. Reviso las 26 casillas de conteo. La casilla que vale -1 es la de la letra agregada.
5. Convierto el numero de esa casilla otra vez en letra sumandolo a 'a' con (char) ('a' + i), y regreso esa letra.
6. Al final del metodo hay un return 'a' que nunca se ejecuta, porque el problema asegura que siempre hay una letra agregada. Lo puse solo porque Java exige que el metodo regrese algo en todos los casos.

## Evidencia

![Evidencia Find the Difference](img/capturas/ejercicio-41.png)


# Ejercicio 42: Is Subsequence

## Idea del algoritmo

El problema da dos textos, s y t, y pide regresar true si s es una subsecuencia de t, es decir, si se pueden encontrar todas las letras de s dentro de t en el mismo orden, aunque no esten pegadas, y false si no. Por ejemplo, "abc" es subsecuencia de "ahbgdc" porque se encuentran la a, luego la b y luego la c en ese orden, pero "axc" no lo es porque no hay ninguna x.

Mi solucion recorre t de izquierda a derecha y va buscando las letras de s en orden. Uso la variable posicionS para saber cual letra de s estoy buscando en este momento.

Mi solucion funciona asi:

1. Creo la variable posicionS con valor 0, que indica que busco la primera letra de s.
2. Recorro t con la variable i, de la primera a la ultima letra.
3. En cada letra de t, reviso dos cosas: que posicionS todavia sea menor que el largo de s (o sea, que aun falten letras por encontrar) y que la letra s.charAt(posicionS) sea igual a la letra t.charAt(i).
4. Si las dos cosas se cumplen, encontre la letra que buscaba, entonces le sumo 1 a posicionS para buscar la siguiente letra de s.
5. Si no se cumplen, no hago nada y sigo con la siguiente letra de t.
6. Al terminar de recorrer t, regreso el resultado de posicionS == s.length(). Si posicionS llego al largo de s, encontre todas las letras en orden (true), y si no, faltaron letras (false). Esto tambien cubre el caso en que s es un texto vacio, que siempre es subsecuencia.

## Evidencia

![Evidencia Is Subsequence](img/capturas/ejercicio-42.png)


# Ejercicio 43: Binary Watch

## Idea del algoritmo

El problema da un reloj binario con 4 luces para la hora (de 0 a 11) y 6 luces para los minutos (de 0 a 59). Cada luz encendida vale 1 y cada luz apagada vale 0, es decir, la hora y los minutos se muestran en binario. Dado el numero turnedOn de luces encendidas, hay que regresar todas las horas posibles que puede mostrar el reloj, con la hora sin cero al inicio y los minutos siempre con dos digitos. Por ejemplo, con turnedOn = 1 la respuesta incluye "0:01", "0:02" y "8:00".

Mi solucion prueba todas las horas y todos los minutos posibles, que son pocos (12 por 60 = 720 combinaciones). Para cada combinacion cuento cuantas luces estarian encendidas, que es la cantidad de unos que tiene la hora en binario mas la cantidad de unos que tiene el minuto en binario. Si esa cantidad es igual a turnedOn, guardo la hora en la lista.

Mi solucion funciona asi:

1. Creo la lista resultado, que empieza vacia.
2. Con la variable hora recorro los numeros del 0 al 11, y dentro de ese ciclo, con la variable minuto recorro los numeros del 0 al 59.
3. Para cada pareja calculo la variable encendidos sumando contarUnos(hora) y contarUnos(minuto).
4. El metodo contarUnos recibe un numero y cuenta cuantos unos tiene en binario. Para eso crea la variable cantidad en 0 y, mientras numero sea mayor que 0, revisa si numero % 2 es 1 (el ultimo bit es un uno) y en ese caso le suma 1 a cantidad. Despues divide numero entre 2 para pasar al siguiente bit. Al final regresa cantidad.
5. Si encendidos es igual a turnedOn, armo el texto de la hora. Creo la variable textoMinuto con el valor de minuto, y si minuto es menor que 10 le pongo un "0" al principio para que tenga dos digitos.
6. Agrego a la lista resultado el texto formado por hora, el simbolo ":" y textoMinuto. La hora no lleva cero al inicio.
7. Al terminar los dos ciclos, regreso resultado. Si ninguna combinacion tiene turnedOn luces encendidas, la lista queda vacia, como pide el problema.

## Clases utilizadas

### List y ArrayList

List es un tipo de lista, una coleccion ordenada de elementos que puede crecer. ArrayList es una de las formas de construir una List, y la que uso aqui. A diferencia de un arreglo normal, no hay que decir de antemano cuantos elementos va a tener.

La use porque no se cuantas horas validas voy a encontrar antes de revisarlas todas, y el problema pide regresar una List<String>. Con un arreglo tendria que contar primero cuantas son para saber su tamano.

Metodos que use:
- new ArrayList<>(): crea la lista vacia.
- add(elemento): agrega un elemento al final de la lista. Lo use para guardar cada hora valida.

## Evidencia

![Evidencia Binary Watch](img/capturas/ejercicio-43.png)
![Evidencia Binary Watch](img/capturas/ejercici0-43.png)


# Ejercicio 44: Convert a Number to Hexadecimal

## Idea del algoritmo

El problema da un numero entero num de 32 bits y pide regresar su representacion en hexadecimal (base 16) como texto, con las letras en minuscula y sin ceros al inicio, excepto el cero mismo. Para los numeros negativos se usa el complemento a dos. Por ejemplo, con num = 26 la respuesta es "1a", y con num = -1 la respuesta es "ffffffff".

En hexadecimal se usan 16 simbolos: del 0 al 9 y despues a, b, c, d, e, f, que valen del 10 al 15. Para convertir uso el metodo de siempre para cambiar de base: dividir entre 16, usar el residuo como el ultimo simbolo, y repetir con el cociente.

Para los negativos, el complemento a dos de 32 bits de un numero negativo es lo mismo que sumarle 2 elevado a la 32, que es 4294967296. Por ejemplo, -1 + 4294967296 = 4294967295, que en hexadecimal es "ffffffff". Como ese numero no cabe en un int, uso un long.

Mi solucion funciona asi:

1. Si num es 0, regreso "0", porque con 0 el ciclo no se ejecutaria y el resultado quedaria vacio.
2. Creo la variable numero de tipo long con el valor de num.
3. Si numero es negativo, le sumo 4294967296 para obtener su complemento a dos de 32 bits.
4. Creo el texto digitos con el valor "0123456789abcdef", donde la posicion de cada simbolo es su valor (la posicion 10 es la a, la 15 es la f). Creo tambien la variable resultado como un texto vacio.
5. Mientras numero sea mayor que 0, repito los pasos 6 a 8.
6. Calculo resto = numero % 16, que es lo que sobra al dividir entre 16. Ese numero (de 0 a 15) indica el simbolo.
7. Tomo el simbolo con digitos.charAt(resto) y lo pego al principio de resultado, porque el residuo siempre da el simbolo de mas a la derecha.
8. Divido numero entre 16 (division entera) para quedarme con lo que falta por convertir.
9. Cuando numero llega a 0, regreso resultado.

## Evidencia

![Evidencia Convert a Number to Hexadecimal](img/capturas/ejercicio-44.png)



# Ejercicio 45: Longest Palindrome

## Idea del algoritmo

El problema da un texto s con letras minusculas y mayusculas, y pide regresar el largo del palindromo mas largo que se puede formar usando esas letras. Las mayusculas y las minusculas son letras distintas, por ejemplo "Aa" no es palindromo. Por ejemplo, con s = "abccccdd" la respuesta es 7, porque se puede formar "dccaccd".

Un palindromo se lee igual al derecho y al reves, entonces cada letra debe aparecer en parejas, una a cada lado, y solo puede sobrar una letra sin pareja que va en el centro. Por eso, de cada letra puedo usar todas sus parejas, y al final, si sobro alguna letra sin pareja, puedo poner una sola de ellas en el centro.

Para contar las letras uso un arreglo llamado conteo de 128 casillas, donde cada letra usa la casilla que corresponde a su numero interno en Java (asi las mayusculas y las minusculas tienen casillas distintas).

Mi solucion funciona asi:

1. Creo el arreglo conteo con 128 casillas, todas en 0.
2. Recorro s con la variable i. Para cada letra guardo su numero en la variable posicion y le sumo 1 a conteo[posicion].
3. Creo la variable longitud con valor 0 y la variable hayImpar con valor false.
4. Recorro las 128 casillas de conteo. En cada una, le sumo a longitud la cantidad de letras que se pueden usar en parejas, que es (conteo[i] / 2) * 2. La division entre 2 descarta la letra que sobra si la cantidad es impar, y al multiplicar por 2 quedan solo las letras que forman parejas.
5. Si conteo[i] % 2 es igual a 1, esa letra aparece una cantidad impar de veces, o sea que le sobra una letra sin pareja, entonces cambio hayImpar a true.
6. Al terminar de revisar las casillas, si hayImpar es true, le sumo 1 a longitud, porque una de las letras sin pareja puede ir en el centro del palindromo.
7. Regreso longitud.

## Evidencia

![Evidencia Longest Palindrome](img/capturas/ejercicio-45.png)




# Ejercicio 46: Fizz Buzz

## Idea del algoritmo

El problema da un numero entero n y pide regresar una lista de textos con una posicion por cada numero del 1 al n. Para cada numero i, el texto es "FizzBuzz" si i es divisible entre 3 y entre 5, "Fizz" si solo es divisible entre 3, "Buzz" si solo es divisible entre 5, y el propio numero i escrito como texto si no es divisible entre ninguno. Por ejemplo, con n = 5 la respuesta es ["1","2","Fizz","4","Buzz"].

Un numero es divisible entre otro cuando al dividirlo no sobra nada, es decir, cuando el residuo es 0. En Java el residuo se calcula con el simbolo %, por ejemplo i % 3 == 0 significa que i es divisible entre 3.

Mi solucion funciona asi:

1. Creo la lista resultado, que empieza vacia.
2. Con la variable i recorro los numeros desde 1 hasta n.
3. Si i % 3 == 0 y tambien i % 5 == 0, agrego "FizzBuzz" a la lista. Esta condicion va primero porque un numero divisible entre 3 y entre 5 tambien cumpliria las otras dos, y quiero que gane "FizzBuzz".
4. Si no, pero i % 3 == 0, agrego "Fizz".
5. Si no, pero i % 5 == 0, agrego "Buzz".
6. Si no se cumple ninguna de las tres condiciones, agrego el numero i convertido a texto, juntandolo con un texto vacio: "" + i.
7. Al terminar el ciclo, regreso resultado.

## Clases utilizadas

### List y ArrayList

List es un tipo de lista, una coleccion ordenada de elementos que puede crecer. ArrayList es una de las formas de construir una List, y la que uso aqui. A diferencia de un arreglo normal, no hay que decir de antemano cuantos elementos va a tener.

La use porque el problema pide regresar una List<String>, y porque asi puedo ir agregando un texto por cada numero sin preocuparme por el tamano.

Metodos que use:
- new ArrayList<>(): crea la lista vacia.
- add(elemento): agrega un elemento al final de la lista. Lo use para guardar cada texto de la respuesta.

## Evidencia

![Evidencia Fizz Buzz](img/capturas/ejercicio-46.png)



# Ejercicio 47: Third Maximum Number

## Idea del algoritmo

El problema da un arreglo de enteros nums y pide regresar el tercer numero mas grande, sin contar los repetidos. Si no existen tres numeros distintos, se regresa el numero mas grande. Por ejemplo, con nums = [2,2,3,1] los numeros distintos son 3, 2 y 1, entonces el tercer maximo es 1. Con nums = [1,2] solo hay dos numeros distintos, entonces se regresa el maximo, que es 2.

Mi solucion recorre el arreglo una sola vez y va guardando en tres variables los tres numeros distintos mas grandes que ha visto hasta ese momento: primero (el mas grande), segundo y tercero. Las tres variables son de tipo long y empiezan en Long.MIN_VALUE, que es un numero menor que cualquier int y que uso para indicar "todavia no hay numero aqui". Uso long porque el arreglo puede contener el numero mas pequeno que cabe en un int, y si usara int no podria distinguirlo de "no hay numero".

Mi solucion funciona asi:

1. Creo las variables primero, segundo y tercero con valor Long.MIN_VALUE.
2. Recorro el arreglo con la variable i. En cada vuelta guardo nums[i] en la variable numero, de tipo long.
3. Si numero es igual a primero, a segundo o a tercero, es un numero repetido y no hago nada.
4. Si no es repetido y numero es mayor que primero, lo pongo como nuevo primero: tercero toma el valor de segundo, segundo toma el valor de primero, y primero toma el valor de numero.
5. Si no, y numero es mayor que segundo, lo pongo como nuevo segundo: tercero toma el valor de segundo y segundo toma el valor de numero.
6. Si no, y numero es mayor que tercero, lo pongo como nuevo tercero.
7. Al terminar de recorrer el arreglo, si tercero sigue valiendo Long.MIN_VALUE, es porque no hubo tres numeros distintos, entonces regreso primero convertido a int con (int) primero.
8. Si tercero si tiene un numero, regreso tercero convertido a int con (int) tercero.

## Evidencia

![Evidencia Third Maximum Number](img/capturas/ejercicio-47.png)
![Evidencia Third Maximum Number](img/capturas/ejercici0-47.png)



# Ejercicio 48: Add Strings

## Idea del algoritmo

El problema da dos numeros no negativos escritos como texto, num1 y num2, y pide regresar su suma tambien como texto, sin convertir los textos completos a numeros y sin usar clases para numeros grandes. Por ejemplo, con num1 = "456" y num2 = "77" la respuesta es "533".

Mi solucion hace la suma como se hace a mano en la escuela: de derecha a izquierda, sumando digito con digito y llevando el acarreo al siguiente lugar. Para convertir una letra que es un digito en su valor, le resto el caracter '0', por ejemplo '7' - '0' da el numero 7.

Mi solucion funciona asi:

1. Creo la variable resultado como un texto vacio, la variable i con la posicion del ultimo digito de num1 (num1.length() - 1), la variable j con la posicion del ultimo digito de num2 (num2.length() - 1) y la variable llevada con valor 0.
2. Mientras i sea mayor o igual que 0, o j sea mayor o igual que 0, o llevada sea mayor que 0, repito los pasos 3 a 7. Asi se siguen sumando digitos hasta que se acaban los dos textos y ya no queda nada por llevar.
3. Creo la variable suma con el valor de llevada.
4. Si i es mayor o igual que 0, todavia quedan digitos en num1, entonces le sumo a suma el digito num1.charAt(i) - '0' y le resto 1 a i para pasar al digito de su izquierda.
5. Si j es mayor o igual que 0, hago lo mismo con num2: le sumo a suma el digito num2.charAt(j) - '0' y le resto 1 a j.
6. El ultimo digito de suma es suma % 10, y lo pego al principio de resultado, porque voy de derecha a izquierda.
7. Actualizo llevada con suma / 10 (division entera), que vale 1 si suma fue 10 o mas, y 0 si no.
8. Cuando se acaban los digitos y ya no hay llevada, regreso resultado. Esto tambien cubre cuando los textos tienen distinto largo, porque el texto mas corto simplemente deja de aportar digitos.

## Evidencia

![Evidencia Add Strings](img/capturas/ejercicio-48.png)



# Ejercicio 49: Max Consecutive Ones

## Idea del algoritmo

El problema da un arreglo nums que solo tiene ceros y unos, y pide regresar la mayor cantidad de unos seguidos que hay en el arreglo. Por ejemplo, con nums = [1,1,0,1,1,1] la respuesta es 3, porque al final hay tres unos seguidos.

Mi solucion recorre el arreglo una sola vez y va contando los unos seguidos que lleva en ese momento. Cuando aparece un cero, la racha se corta y el conteo empieza otra vez desde 0. Ademas voy guardando la racha mas larga que he visto.

Mi solucion funciona asi:

1. Creo la variable maximo con valor 0, que guarda la racha mas larga que he visto, y la variable actual con valor 0, que guarda cuantos unos seguidos llevo ahora.
2. Recorro el arreglo con la variable i, de la primera a la ultima casilla.
3. Si nums[i] es igual a 1, le sumo 1 a actual, porque la racha crecio.
4. Despues de sumar, si actual es mayor que maximo, guardo ese valor en maximo, porque encontre una racha mas larga que todas las anteriores.
5. Si nums[i] no es 1 (es decir, es 0), la racha se corto, entonces regreso actual a 0.
6. Al terminar de recorrer el arreglo, regreso maximo. Esto tambien cubre el caso de un arreglo sin unos, donde maximo se queda en 0.

## Evidencia

![Evidencia Max Consecutive Ones](img/capturas/ejercicio-49.png)



# Ejercicio 50: Running Sum of 1d Array

## Idea del algoritmo

El problema da un arreglo de enteros nums y pide regresar otro arreglo del mismo tamano donde cada casilla i tenga la suma de todos los numeros de nums desde la casilla 0 hasta la casilla i. Por ejemplo, con nums = [1,2,3,4] la respuesta es [1,3,6,10], porque 1 = 1, 1 + 2 = 3, 1 + 2 + 3 = 6 y 1 + 2 + 3 + 4 = 10.

Mi solucion calcula cada casilla por separado: para cada posicion i, suma desde cero todos los numeros que van de la casilla 0 hasta la casilla i, y guarda el resultado en la casilla i de un arreglo nuevo.

Mi solucion funciona asi:

1. Creo el arreglo resultado con el mismo tamano que nums.
2. Recorro nums con la variable i, de la primera a la ultima casilla.
3. En cada vuelta de i creo la variable suma con valor 0.
4. Con la variable j recorro las casillas de nums desde la 0 hasta la i, y en cada una le sumo nums[j] a suma.
5. Al terminar de recorrer con j, guardo suma en resultado[i].
6. Al terminar de recorrer con i, regreso resultado.

## Evidencia

![Evidencia Running Sum of 1d Array](img/capturas/ejercicio-50.png)
