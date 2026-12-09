# Spyke bloques

Lo primero que tenemos que haces es registrar los puertos que tengo en uso en el hub:
En este caso puedes ver una captura de la lectura que hace el programa.
![hub.png](hub.png)

| F | B | E | A | D  | c |
| --- | --- | --- | --- | --- | --- |
| M der | M izq | m der | m izq | color 1 | color2 |

En la esquina inferior izquierda del programa podemos añadir más bloques de movimiento y de sensores.

![extensiones.png](extensiones.png)

También tenemos una previsualización de los motores al seleccionarlos en un bloque.

Si seleccionamos los motores F+B en lugar de B+F el robot se mueve en sentido contrario.

![configuracion.png](configuracion.png)

Empezamos con el primer programa:

Definimos el movimiento de nuestro robot mediante un bloque personalizado en el que concretamos las características de nuestro robot. Arrancamos el programa con un bloque de color rojo.

El diámetro de rueda es 6,24→ 3,14*6,24=19,6cm el perímetro de la rueda. El perímetro me da la distancia que recorre el robot en una rotación.

![Primer.png](Primer.png)

El sensor de color lo podemos usar para encontrar posiciones en el tablero, podemos buscar un color o la luz reflejada.

![segundo.png](segundo.png)

Podemos configurar el desplazamiento rectilíneo valiéndonos del medidor de ángulos que tienen los motores (encoder). Para saber lo que se desplaza en grados/cm hacemos la siguiente operación.

El desplazamiento por vuelta de nuestra rueda la calculamos antes y es: 19,6cm

Ahora dividimos 360º/19,6cm=18,37º/cm

Si queremos movernos 30cm debemos multiplicar este número por 18,37º/cm.

18,37º/cm*30cm.

![Tercer.png](Tercer.png)

Desplazamiento rectilíneo.
En este programa vamos a desplazarnos en línea recta ayudándonos del sensor de giro o girosensor. Este sensor detecta tres giros diferentes, respecto al eje Z que es el de guiñada, respecto al eje X e Y.
Medimos todo el tiempo el ángulo de guiñada y corregimos con este dato el error en la trayetoria. 

Un consejo, si vas a fijar el ángulo de guiñada a 0 es mejor hacer una pausa de 2s, ayuda a que el sensor se estabilice.

El parámetro -0.7 es el grado en que aplicamos la corrección al desvío de la trayectoría. Habría que hacer pruebas para saber cual es el valor más idóneo.

![cuarto.png](cuarto.png)

Calibrar giros:

Los giros también los controlamos con el ángulo de guiñada, aún así vamos a acumular error, así que tenemos que hacer  una corrección experimental, a modo de ejemplo puse 6.

Se podría hacer una tabla poniendo diferentes grados y anotando el ángulo final para diferentes correcciones.

Ejemplo de tabla.

| Ángulo | 60 | 60 | 45 | 45 |
| --- | --- | --- | --- | --- |
| Corrección | 5 | 7 | 5 | 7 |
| Ángulo medido | 62 | 59 | 46 | 45 |

![giros.png](giros.png)

Por último un sigue líneas con cálculo de la dirección ideal, el recorrido lo hace midiendo la cantidad de luz reflejada.

![Sexto.png](Sexto.png)
