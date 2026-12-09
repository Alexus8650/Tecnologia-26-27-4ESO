# ELECTRÓNICA BÁSICA
<p align="center">
<img src="https://github.com/Alexus8650/Tecnologia-26-27-4ESO/blob/7793bcc3dc7a9eba239744fcfa6d62fde880b242/Electronica%20Basica/Imagenes/cristianis-microchips-4924170.jpg" width="300" height="300" />
</p>
<p align="center">
Nanoslavic-Pixabay (Dominio Público)
</p>

# Resistencia fija


## ¿Para qué sirve?
Una resistencia fija es un componente electrónico que sirve para disminuir la potencia de un circuito, normalmente usado de protección, pero también utilizado de divisor de voltaje. Este transforma la electricidad que pasa por él en calor.


## Funcionamiento interno
Las resistencias tienen un cilindro de cerámica con una espiral de un semiconductor, como el carbón, rodeándolo. Esta espiral está conectada con las dos entradas de la resistencia, y esto es lo que transforma la energía eléctrica en calor, limitando la potencia del circuito.

<p align="center">
<img src="https://github.com/Alexus8650/Tecnologia-26-27-4ESO/blob/0ed14b79980e47b1be05521775f22154601a0580/Electronica%20Basica/Imagenes/Funcionamiento%20resistencias.jpg" width="700" height="700" />
</p>
<p align="center">
Luis Manuel Méndez-Licencia no definida
</p>

Hicimos una práctica con él para ver lo que tardaba en descargarse con un diodo led rojo. El montaje nos permite darle corriente por los cables gris (negativo) y amarillo (positivo) y carga el condensador y el diodo se enciende. Después de unos segundo se le quita la corriente y se pone el cronómetro, el diodo empezará a bajar la intensidad hasta apagarse, se corta el cronómetro. Esto lo hice 6 veces para conseguir una media.

## Símbolo eléctrico
El símbolo eléctrico en un circuito es el siguiente. Tenemos dos opciones, una es hacer un rectángulo en blanco con la letra "R" encima o hacer una serie de zig-zag en el cable.

<p align="center">
<img src="https://github.com/Alexus8650/Tecnologia-26-27-4ESO/blob/1ff6c1a77a0be6cc19aa53b2adf53f3c0d104fd9/Electronica%20Basica/Imagenes/resistencia-electrica.jpg" width="700" height="700" />
</p>
<p align="center">
Wikicommons-Licencia no definida
</p>

## Imagen real
Esta fue la resistencia con la que trabajé en clase.

<p align="center">
<img src="https://github.com/Alexus8650/Tecnologia-26-27-4ESO/blob/3172ba66d0bd58a09d563dd455e50d2d7b2e84e7/Electronica%20Basica/Imagenes/IMG_20261028_100937.jpg" width="250" height="300" />
</p>
<p align="center">
Alejandro Reyes-Dominio Público
</p>


## Algunas aplicaciones de uso
Las resistencia, con su propiedad de transformar la electricidad en calor, se pueden usar en muchas cosas. Casi todo lo que es electrónico y genera calor tiene resistencias. Ejemplos:
- Tostadora
- Radiador eléctrico
- Secador


## Variedades
No todas las resistencias son iguales, convierten más o menos energía en calor, se mide en ohmios. Para saber los ohmios que tiene una resistencia se le ponen unas bandas de colores al rededor de la carcasa aislante:

En mi caso tengo:
- Azul
- Gris
- Marrón
- Dorada

Siguiendo esta tabla de calculo de resistencia puedo calcular los ohmios que tiene esta que he escogido:

<p align="center">
<img src="https://github.com/Alexus8650/Tecnologia-26-27-4ESO/blob/6e2057772cd07cf82e37cfe289c469b01aad0bfa/Electronica%20Basica/Imagenes/fresistencais.jpg" width="500" height="800" />
</p>
<p align="center">
Alejandro Reyes-Dominio Público
</p>
Calculamos que tenemos delante una resistencai con 680 Ω.

__¿Pero tendrá ese valor?__

Con la última banda de color podemos calcular la tolerancia: La tolerancia es el margen de error que este dice el fabricante que podría tener la resistencia. En este caso tenemos una tolerancia del 5%.

<p align="center">
<img src="https://github.com/Alexus8650/Tecnologia-26-27-4ESO/blob/5b82e42304b6b83a5f948bbafc6e91b9013b955a/Electronica%20Basica/Imagenes/q.png" width="250" height="300" />
</p>
<p align="center">
Alejandro Reyes-Dominio Público
</p>
A Esto se lo restamos y sumamos a lo que supuestamente tiene (680 Ω) y obtendremos un rango en el que todo lo que esté entre estos dos números estará dentro del la tolerancia.

<p align="center">
<img src="https://github.com/Alexus8650/Tecnologia-26-27-4ESO/blob/aefa06920ddc875296906f9bf5e1d19d1a47a069/Electronica%20Basica/Imagenes/Rango.png" width="250" height="300" />
</p>
<p align="center">
Alejandro Reyes-Dominio Público
</p>
Todo lo que esté entre 646-714 Esterá dentro de la tolerancia. En mi caso me midió el polímetro 669 Ω, está dentro de la tolerancia.





# Resistencias variables
Las resistencias variables son las que pueden cambiar su valor de ohmios. En este cuaderno expondré las siguientes:
- Potenciómetro
- LDR
- NTC
- PTC


## ¿Para qué sirve?
Las resistencias variables tienen las mismas propiedades que las fijas a excepción de dos cosas:
- Su valor se ve modificado por algún factor
- Se utilizan también para conseguir datos del entorno

## Funcionamiento interno


### Potenciómetro
Esta resistencia cambia su valor en base a la posición de una de sus patillas. Existen muchos tipos, pero el más común es el siguiente. Este tiene tres patillas, las dos de más afuera pertenecen a la misma pieza una pieza con un material resistor, y la del centro es la que detecta el cambio de ohmios del circuito. Este pin del medio tiene una varilla que se puede girar, entonces esta va tocando el material resistor, conforme la giras más o menos material resistor tendrá que traspasar la electricidad para cerrar el circuito.


<p align="center">
<img src="https://github.com/Alexus8650/Tecnologia-26-27-4ESO/blob/13a55bf4d39424466caf60ec5087d3cecfdfdefc/Electronica%20Basica/Imagenes/Funcionamiento%20pot.png" width="250" height="300" />
</p>
<p align="center">
Alejandro Reyes-Dominio Público
</p>

La cantidad de ohmios que tiene un potenciómetro se mide en la cantidad máxima en la que puede estar. En mi caso, viendo la imagen anterior, podemos ver que tiene un valor de 2K2, o 2000 + 200 ohmios, 2200 ohmios. Si cogemos un polímetro lo podemos medir con las dos patillas que están juntas y nos da 1,94k, se queda más de 200 corto. 

<p align="center">
<img src="https://github.com/Alexus8650/Tecnologia-26-27-4ESO/blob/6d56cb84f42eedc38eb20a38c8fc773d566f49f4/Electronica%20Basica/Imagenes/Pot%20entero.jpg" width="250" height="300" />
</p>
<p align="center">
Alejandro Reyes-Dominio Público
</p>

Viendo esto, ahora lo mejor sería girar la varilla del medio y ver lo que miden las dos partes del potenciómetro.

| Parte izquierda | Parte derecha |
|-----|-----|
| <img src="https://github.com/Alexus8650/Tecnologia-26-27-4ESO/blob/6d56cb84f42eedc38eb20a38c8fc773d566f49f4/Electronica%20Basica/Imagenes/Pot%20pos%201.jpg" width="250" height="300" /> | <img src="https://github.com/Alexus8650/Tecnologia-26-27-4ESO/blob/6d56cb84f42eedc38eb20a38c8fc773d566f49f4/Electronica%20Basica/Imagenes/Pot%20pos%2032.jpg" width="250" height="300" > |
| <img src="https://github.com/Alexus8650/Tecnologia-26-27-4ESO/blob/daee63a05c06ce018581ff0a7f64f03530024ea3/Electronica%20Basica/Imagenes/pot%20pos%2012.jpg" width="250" height="300" /> | <img src="https://github.com/Alexus8650/Tecnologia-26-27-4ESO/blob/daee63a05c06ce018581ff0a7f64f03530024ea3/Electronica%20Basica/Imagenes/pot%20pos%20322.jpg" width="250" height="300" > |
<p align="center">
Alejandro Reyes-Dominio Público
</p> 

Sumando las dos partes nos da 1,16k + 0,85k = 2,01k ; Esto es un dato no muy alejado a la marca que nos dice en fabricante: 2,2k.


### LDR
La LDR es una resistencia sensible a la luz. Normalmente hecha de sulfuro de cadmio. Este material lo que hace es que, al recibir luz, se vuelve más conductor y reduce su resistencia, y si no la recibe o recibe menos pues al contrario. En la prueba que hicimos, pasamos de tener 1,2k a 11,33k (casi 10 veces más en la sombra que en la luz):

| LDR en la luz | LDR en la sombra |
|-----|-----|
| <img src="https://github.com/Alexus8650/Tecnologia-26-27-4ESO/blob/996dabd7933665ec3565bb35a5edf55600594af3/Electronica%20Basica/Imagenes/LDR%20a%20luz.jpg" width="250" height="300" /> | <img src="https://github.com/Alexus8650/Tecnologia-26-27-4ESO/blob/996dabd7933665ec3565bb35a5edf55600594af3/Electronica%20Basica/Imagenes/LDR%20a%20oscuras.jpg" width="250" height="300" > |
| <img src="https://github.com/Alexus8650/Tecnologia-26-27-4ESO/blob/996dabd7933665ec3565bb35a5edf55600594af3/Electronica%20Basica/Imagenes/LDR%20res%20a%20liz.jpg" width="250" height="300" /> | <img src="https://github.com/Alexus8650/Tecnologia-26-27-4ESO/blob/996dabd7933665ec3565bb35a5edf55600594af3/Electronica%20Basica/Imagenes/LDR%20res%20a%20oscuras.jpg" width="250" height="300" > |
<p align="center">
Alejandro Reyes-Dominio Público
</p> 


### NTC
Los NTC son una resistencia variable a la temperatura, la cual a más temperatura menos resistencia.


### PTC
Son también una resistencia variable a la temperatura, pero funciona al revés de la NTC, a más temperatura más resistencia.



## Símbolo eléctrico


### Potenciómetro
El potenciómetro, al igual que la resistencia fija, tiene dos maneras de expresarse dibujado en un circuito:

<p align="center">
<img src="https://github.com/Alexus8650/Tecnologia-26-27-4ESO/blob/13a55bf4d39424466caf60ec5087d3cecfdfdefc/Electronica%20Basica/Imagenes/Potenciometre_simbol.jpg" width="250" height="300" />
</p>
<p align="center">
Alejandro Reyes-Dominio Público
</p>


### LDR
Hay varias maneras de representarla, pero la más usada y conocida es esta:

<p align="center">
<img src="https://github.com/Alexus8650/Tecnologia-26-27-4ESO/blob/e0da4dd106a765ffa54f48e4e0e7f84ff922a6ba/Electronica%20Basica/Imagenes/Simblo%20LDR.png" width="250" height="300" />
</p>
<p align="center">
Alejandro Reyes-Dominio Público
</p>


### NTC

<p align="center">
<img src="https://github.com/Alexus8650/Tecnologia-26-27-4ESO/blob/f1a2eade2661f3738ffcb2a8ccd866fa86b111c4/Electronica%20Basica/Imagenes/NTC.png" width="250" height="300" />
</p>
<p align="center">
Alejandro Reyes-Dominio Público
</p>


### PTC

<p align="center">
<img src="https://github.com/Alexus8650/Tecnologia-26-27-4ESO/blob/a723beb0a7a2dabc81d7348a255575bfdbcb0752/Electronica%20Basica/Imagenes/PTC.png" width="250" height="300" />
</p>
<p align="center">
Alejandro Reyes-Dominio Público
</p>


## Imagen real


### Potenciómetro
El potenciómetro que usamos en clase tiene la patilla del centro hacia el otro lado, la que está solo. Pero tiene el mismo funcionamineto.

<p align="center">
<img src="https://github.com/Alexus8650/Tecnologia-26-27-4ESO/blob/728c432aa6fb65c45cc20842d72b5efb497a898c/Electronica%20Basica/Imagenes/Pot.jpg" width="250" height="300" />
</p>
<p align="center">
Alejandro Reyes-Dominio Público
</p>

### LDR

<p align="center">
<img src="https://github.com/Alexus8650/Tecnologia-26-27-4ESO/blob/30b7bc15008e1ea9e9fd95b37a1c2efdc080e083/Electronica%20Basica/Imagenes/IMG_20261209_092743.jpg" width="250" height="300" />
</p>
<p align="center">
Alejandro Reyes-Dominio Público
</p>


### NTC

<p align="center">
<img src="https://github.com/Alexus8650/Tecnologia-26-27-4ESO/blob/30b7bc15008e1ea9e9fd95b37a1c2efdc080e083/Electronica%20Basica/Imagenes/IMG_20261209_092550.jpg" width="250" height="300" />
</p>
<p align="center">
Alejandro Reyes-Dominio Público
</p>


### PTC
No tenemos el componente de PTC en clase, pero es súper similar al del NTC.


## Algunas aplicaciones de uso


### Potenciómetro
Se utiliza sobre todo en control de cosas.
- Tiempo en el microhondas
- Volúmen
- Control de temperatura


### LDR
El LDR se puede aplicar como detectores de luz. Entonces se pueden poner para:
- Encender el alumbrado público.
- Ajustar el brillo de las pantallas.
- Cambiar a modo visión nocturna de una cámara.


### NTC
Se puden usar en:
- Aires acondicionados
- Neveras y congeladores
- Calefacciones


### PTC
Se usan como sensores electrónicos y como sistema de protección del sobre calentamiento.


## Variedades


### Potenciómetros
Existen 4 grandes tipos:
- Rotatorio: El que he explicado.
- Deslizante: Aumenta conforme se desliza hacia arriba o abajo de una línea el tope.
- Digital: Cambia el valor mediante señales eléctricas.
- Multivuelta: Como el que he explicado pero el material resistor está como un muelle, entonces tienes que dar más vueltas para llegar a su tope.


### LDR
En los LDR puede cambiar el material fotosensible que se use, depende del que se use servirá para medir unas luces u otras:
- Sulfuro de cadmio (Luz visible).
- Seleniuro de cadmio (Otras longitudes de onda aparte de la luz visible).
- Sulfuro de plomo (Radiación infraroja).
- Seleniuro de plomo (Radiación infraroja).


### NTC
Los NTC pueden venir de muchas formas, entre ellas:
- NTC de perla
- NTC de disco
- NTC de sonda
- NTC SMD


### PTC
Existen muchas formas:
- PTC de disco
- PTC cerámicos
- PTC rearmables
- PTC SMD


# Condensadores


## ¿Para qué sirve?
Sirven para almacenar energía eléctrica, esto hace que cuando deje de circular corriente por él, el condensador funcionará de batería durante un periodo breve. 


## Funcionamiento interno
Un condensador tiene por dentro enrollados placas conductoras y entre medias una aislante, de forma que no puede pasar la electricidad de una placa a otra. Cuando lo conectas a una corriente, las cargas negativas de una placa pasan por todo el circuito hasta llegar a la otra placa. Cuando le quitas la corriente, las dos placas intentan equilibrar se en cargas y pasa el exceso por el resto del circuito hasta llegar a la otra placa.

En clase hicimos una práctica para ver el tiempo que mantiene un diodo led rojo encendido. Este montaje me permitía cargar el condensador y cuando le dejaba de dar corriente iría apagando el diodo poco a poco. Medí lo que tardaba en apagarse 6 veces e hice la media:

| Montaje | Medidas | Media |
|-----|-----|-----|
| <img src="https://github.com/Alexus8650/Tecnologia-26-27-4ESO/blob/9a820b952b04d01382a670cae0c27bf9cd0f13fa/Electronica%20Basica/Imagenes/Montaje%20condendasor.jpg" width="250" height="300" /> | [Medida 1](https://github.com/Alexus8650/Tecnologia-26-27-4ESO/blob/main/Electronica%20Basica/Imagenes/Timer%201.jpg) [Medida 2](https://github.com/Alexus8650/Tecnologia-26-27-4ESO/blob/main/Electronica%20Basica/Imagenes/Timer%202.jpg) [Medida 3](https://github.com/Alexus8650/Tecnologia-26-27-4ESO/blob/main/Electronica%20Basica/Imagenes/Timer%203.jpg) [Medida 4](https://github.com/Alexus8650/Tecnologia-26-27-4ESO/blob/main/Electronica%20Basica/Imagenes/Timer%204.jpg) [Medida 5](https://github.com/Alexus8650/Tecnologia-26-27-4ESO/blob/main/Electronica%20Basica/Imagenes/Timer%205.jpg) [Medida 6](https://github.com/Alexus8650/Tecnologia-26-27-4ESO/blob/main/Electronica%20Basica/Imagenes/Timer%206.jpg) | (1.58 + 1.53 + 1.45 + 1.66 + 1.67 + 1.73) / 6 = **1,60333333333** |
<p align="center">
Alejandro Reyes-Dominio Público
</p> 


## Símbolo eléctrico

<p align="center">
<img src="https://github.com/Alexus8650/Tecnologia-26-27-4ESO/blob/38eb7e8909b606d69c3148efde714d6ae42aa6a2/Electronica%20Basica/Imagenes/Condensador.png" width="250" height="300" />
</p>
<p align="center">
Alejandro Reyes-Dominio Público
</p>


## Imagen real

<p align="center">
<img src="https://github.com/Alexus8650/Tecnologia-26-27-4ESO/blob/30b7bc15008e1ea9e9fd95b37a1c2efdc080e083/Electronica%20Basica/Imagenes/IMG_20261209_093351.jpg" width="250" height="300" />
</p>
<p align="center">
Alejandro Reyes-Dominio Público
</p>


## Algunas aplicaciones de uso
Usados para:
- Transformar corriente alterna en corriente continua
- Componente de seguridad/protección del circuito


## Variedades
Existen muchísimos tipos, de los más comúnes:
- Condensadores electroñíticos
- Condensadores variables
- Supercondensadores


# Diodos


## ¿Para qué sirve?
Los diodos sirven para obligar el paso de corriente hacia un lado. Estos componentes permiten el paso de corriente solo hacia una dirección, y si esta dirección cambia, es te componente detiene la circulación de corriente.


## Funcionamiento interno
Los diodos están divididos en dos, una parte cargada negativamente y otra positivamente. Esto hace que la corriente que quiera ir de la parte positiva a la negativa no pueda circular poruqe se encuentra al cátodo, que es positivo y la corriente se queda ahí. Si quiere circular alrevés se encontrará a el ánodo primero y querrá irse a la parte positiva, entonces salta hacia ella.


## Símbolo eléctrico

<p align="center">
<img src="https://github.com/Alexus8650/Tecnologia-26-27-4ESO/blob/3af21d61a80ca83ba587cd096ba8972e0e437d21/Electronica%20Basica/Imagenes/Diodo.png" width="250" height="300" />
</p>
<p align="center">
Alejandro Reyes-Dominio Público
</p>


## Imagen real

<p align="center">
<img src="https://github.com/Alexus8650/Tecnologia-26-27-4ESO/blob/30b7bc15008e1ea9e9fd95b37a1c2efdc080e083/Electronica%20Basica/Imagenes/IMG_20261209_093436.jpg" width="250" height="300" />
</p>
<p align="center">
Alejandro Reyes-Dominio Público
</p>


## Algunas aplicaciones de uso
El diodo se usa de:
- Protección contra cambios de corriente
- Transformador de corriente alterna a continua
- Sensor


## Variedades
Existen muchos tipos de diodos:
- Zener
- Láser
- Schottky
- Led
- Rectificador


# Leds


## ¿Para qué sirve?
Los leds son un tipo de diodo, como he dicho antes, pero con la peculiaridad de que emite luz cuando pasa la corriente de ánoido a cátodo.


## Funcionamiento interno
Tiene un funcionamiento interno similar, la diferencia es que, en el led, se realiza y amplifica el efecto llamado electroluminiscencia. Este efecto surge cuando pasan los electrones de la corriente por la barrera del. diodo.

Los leds tienen un límite de voltaje al que si traspasan se funden. Este valor cambia dependiendo del color que sea. Yo hice una práctica con un diodo rojo para ver cual sería la fuente de alimentación más optima. Esta es la fórmula a seguir: V<sub>Fuente</sub> = V<sub>LED</sub> + (R x I).

Sustituimos por los valores siguientes:
- Voltaje del LED = 1,6
- Ohmios = 220
- Intensidad = 20 mA = 0,02 A

Y se nos queda así: V<sub>Fuente</sub> = 1,6 + (220 x 0,02) = 1,6 + 4,4 = 6 V

Podemos ver que la pila/betería optima es una de 6 V.

## Símbolo eléctrico

<p align="center">
<img src="https://github.com/Alexus8650/Tecnologia-26-27-4ESO/blob/3824ff11886946e1438be9e6b0f8eb1c8060da28/Electronica%20Basica/Imagenes/LEd.png" width="500" height="300" />
</p>
<p align="center">
Alejandro Reyes-Dominio Público
</p>


## Imagen real

<p align="center">
<img src="https://github.com/Alexus8650/Tecnologia-26-27-4ESO/blob/30b7bc15008e1ea9e9fd95b37a1c2efdc080e083/Electronica%20Basica/Imagenes/IMG_20261209_093106.jpg" width="500" height="300" />
</p>
<p align="center">
Alejandro Reyes-Dominio Público
</p>


## Algunas aplicaciones de uso
Se utilizan en todo tipos de cosas:
- Bobillas
- Pantallas
- Faros de coches
- Semáforos
- Linternas


## Variedades
Existen varios tipos:
- Leds convencionales (Emiten un color).
- Leds RGB (Emiten más de 16 millones de colores).
- Led SMD
- Led de alta potencia
- Led de infrarojo
- Led ultravioleta


# Transistores


## ¿Para qué sirve?
Los transistores tiene dos funciones claras:
- Función de botón.
- Función de amplificador de señal.


## Funcionamiento interno
Los transistores tienen tres partes: negativo, positivo, negativo (el más común). Y tres pines a cada parte, la base, que va al medio, al positivo, el colector y el emisor, ambos a negativo. Esto hace que de colector, que a emisor no pueda haber corriente, porque la base positiva está en medio. Sin embargo, si le damos una corriente mínima a la base, pasará hacia el emisor y cargará negativamente la parte positiva, permitiendo el flujo de corriente de colector a emisor.

El problema es que es necesario saber las patillas que tiene un transistor si son la base el emisor o el transistor. Asique los polímetros tienen una herramienta implementada para medirlo. Esta herramienta tiene varias posiciones en la que poner el transistor, se trata de ir poniéndolas hasta que de señal en una, y entonces te dice la base, el emisor y el colector.

| Medición | Polímetro | Transistor |
|-----|-----|-----|
| <img src="https://github.com/Alexus8650/Tecnologia-26-27-4ESO/blob/ddc2275d27dc440abf3c57b14f31d0128711d242/Electronica%20Basica/Imagenes/Med%20pol.jpg" width="700" height="600" /> | <img src="https://github.com/Alexus8650/Tecnologia-26-27-4ESO/blob/ddc2275d27dc440abf3c57b14f31d0128711d242/Electronica%20Basica/Imagenes/Trans%20pol.jpg"/> | <img src="https://github.com/Alexus8650/Tecnologia-26-27-4ESO/blob/ddc2275d27dc440abf3c57b14f31d0128711d242/Electronica%20Basica/Imagenes/Transistor%20marcado.jpg"/> |


## Símbolo eléctrico

| PNP | NPN |
|-----|-----|
| <img src="https://github.com/Alexus8650/Tecnologia-26-27-4ESO/blob/5c18c911e811a4561319f88327e3215fa22c4b97/Electronica%20Basica/Imagenes/TRans%202.png"/> | <img src="https://github.com/Alexus8650/Tecnologia-26-27-4ESO/blob/5c18c911e811a4561319f88327e3215fa22c4b97/Electronica%20Basica/Imagenes/Trans%201.png"/> |
<p align="center">
Alejandro Reyes-Dominio Público
</p>

## Imagen real

<p align="center">
<img src="https://github.com/Alexus8650/Tecnologia-26-27-4ESO/blob/713e25258dc37e46272740abffdf269d7431d5df/Electronica%20Basica/Imagenes/Trans.jpg" width="500" height="300" />
</p>
<p align="center">
Alejandro Reyes-Dominio Público
</p>


## Algunas aplicaciones de uso
Se pueden usar como amplificadores, ya que al dar corriente a la base, pasa por las otras dos una corriente exagerada. Esto se usa en:
- Móviles
- Coches
- Radios
- Televisores
- Ordenadores


## Variedades
Los transistores tienen el módulo NPN (el que he explicado) y el PNP, que tiene la misma finalidad, uso y dan lugar a lo mismo.


# Relés


## ¿Para qué sirve?
Un relé sirve de puente de la electrónica a la electricidad. Este componente es capaz de controlar interruptores de la electricidad desde la electrónica.


## Funcionamiento interno
Un relé tiene la está compuesto por dos partes:
- Electroimán
- Conmutadores

Estos conmutadores se cambian de posición con ayuda del electroimán, es electroimán tira la palanquita del conmutador a la otra parte y cambia de pin. Este conmutador tiene una posición natural en la que toca el pin más alejado, y cuando el electroimán tira de el se pone en posición de tensión, pero no puede volver a su posición de relax hasta que el electroimán deje de funcionar.

| Conmutador relajado | Conmutador en tensión |
|-----|-----|
| <img src="https://github.com/Alexus8650/Tecnologia-26-27-4ESO/blob/ca35f0db888216421256138553c0e32da9d7efe2/Electronica%20Basica/Imagenes/Conmutador%20relax.png" width="300" height="800" /> | <img src="https://github.com/Alexus8650/Tecnologia-26-27-4ESO/blob/ca35f0db888216421256138553c0e32da9d7efe2/Electronica%20Basica/Imagenes/Conmutador%20tensionado.png" width="300" height="800" /> |
<p align="center">
Alejandro Reyes-Dominio Público
</p>

Los relés tienen normalmente dos de estos conmutadores.

En clase hicimos un circuito el cual hace que con una LDR cambie la dirección de un motor, este circuito funciona con un relé y un transistor. El transistor bloquea el paso de corriente hasta que por la base le entra corriente. Esta base tiene delante una resistencia, que compite por corriente con otra que tiene en paralelo. La diferencia es que tenemos un LDR también en el circuito, y si le ponemos mucha resistencia hacemos que no pase la corriente suficiente como para llegar a la base y permitir la corriente por ahí. Sin embargo, si le bajamos la resistencia al LDR, dejará pasar algo de corriente a la base y hará que pase corriente por el electroimán cambiando los conmutadores del relé. Estos conmutadores tienen puestos el negativo y positivo en el motor de una manera y cuando se cambian están justo al revés para que gire al contrario.

<p align="center">
<img src="https://github.com/Alexus8650/Tecnologia-26-27-4ESO/blob/5870f02614e9b5c2c10e65b38d260570e0705a93/Electronica%20Basica/Imagenes/rele.PNG" width="800" height="400" />
</p>
<p align="center">
Alejandro Reyes-Dominio Público
</p>


## Símbolo eléctrico

<p align="center">
<img src="https://github.com/Alexus8650/Tecnologia-26-27-4ESO/blob/7109b9eeacbf674a4fa2ee0bcd627ee650ba2d31/Electronica%20Basica/Imagenes/Simbolo%20relay.PNG" width="500" height="300" />
</p>
<p align="center">
Alejandro Reyes-Dominio Público
</p>


## Imagen real

<p align="center">
<img src="https://github.com/Alexus8650/Tecnologia-26-27-4ESO/blob/18aadaf81d59b13130cd0d93433f7975dd81f46b/Electronica%20Basica/Imagenes/IMG_20261209_092441.jpg" width="500" height="300" />
</p>
<p align="center">
Alejandro Reyes-Dominio Público
</p>


## Algunas aplicaciones de uso
Los relés se pueden usar para controlar circuitos con voltajes mucho mayores como los de la red eléctrica de tu casa. Es el componente perfecto para controlar cuando quieres que funcione una máquina u otra.


## Variedades
Los relés pueden venir con un interuptor en vez de un conmutador, o lo que viene siendo funcionalmente lo mismo, un conmutador el que no puedes usar un pin. Incluso con uno solo en vez de dos:
- **SPST**: Tiene solo un interruptor
- **SPDT**: Tiene un solo conmutador
- **DPST**: Tiene dos interruptores
- **DPDT**: Tiene dos conmutadores (Con los que hemos trabajado)



































