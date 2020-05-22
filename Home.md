# KASI
## La calculadora que no hace todo, pero casi.

#### Trabajo de informática 2019-2020
#### Q103
#### Álvaro Mita Chungara 54093	
#### Ignacio Vegas García 54253

## ¿Qué es?
Es un programa informático capaz de realizar diversas operaciones matemáticas. También es capaz de registrar constantes numéricas y elementos de la tabla periódica. El objetivo de este trabajo era crear una herramienta útil en caso de no tener una calculadora a mano pero si el ordenador. 

## Funcionalidades

### Operaciones Básicas
En operaciones básicas se pueden llegar a realizar diversas operaciones. Las operaciones son las siguientes:
* Sumar 
* Restar	
* Multiplicar
* Dividir
* Media
* Desviación
* Ecuación de segundo grado

![](https://github.com/aigora/twQ103_1920-twq103-calculadora-cientifica/blob/master/Images/OpBasicas.PNG)


### Operaciones con Vectores
Se piden dimensiones de los vectores y su contenido y luego se ofrecen las opciones al usuario. Las opciones son estas:
* Sumar 
* Restar	
* Producto Escalar
* Producto Vectorial
* Ángulo
* Módulo

![](https://github.com/aigora/twQ103_1920-twq103-calculadora-cientifica/blob/master/Images/OpVectores.PNG)


### Operaciones con Números Complejos
* Sumar 
* Restar
* Multiplicar
* Dividir
* Paso de ejes cartesianos a coordenadas polares
* Paso de coordenadas polares a ejes cartesianos 

![](https://github.com/aigora/twQ103_1920-twq103-calculadora-cientifica/blob/master/Images/OpComplejos.PNG)


### Operaciones con matrices
Esta función pide los datos sobre las matrices y comprueba si las dimensiones son compatibles para la operación que luego se elige. Las opciones son estas:
* Sumar 
* Restar
* Multiplicar

![](https://github.com/aigora/twQ103_1920-twq103-calculadora-cientifica/blob/master/Images/OpMatrices.PNG)

	
### Tabla periódica
Una vez seleccionada esta opción el usuario tiene tres opciones:
* Registrar Elemento (Recomendado si nunca se ha usado el programa ya que el fichero donde están los datos estará vacío)
* Se pide Nombre, Símbolo, Numero atómico y masa atómica
* Mostrar tabla
* Muestra los datos registrados en el fichero
* Buscar Elemento
* Por numero atómico
* Por nombre
* Por símbolo
Al buscar un elemento el programa se mete en el fichero y compara o número o cadena de caracteres y da información sobre ese elemento o un mensaje informativo en función de si encuentra o no el elemento en el fichero.

![](https://github.com/aigora/twQ103_1920-twq103-calculadora-cientifica/blob/master/Images/TablaPeriodica.PNG)

### Constantes Numéricas
Hay dos opciones:
* Registrar
* Mostrar
Como en la tabla periódica se registran números muy usados y reconocidos como números constantes  en un fichero (Ej: Pi, numero de Avogadro, numero de Euler…).

![](https://github.com/aigora/twQ103_1920-twq103-calculadora-cientifica/blob/master/Images/CtesNum.PNG)


### Integrales
Se define primero el intervalo donde va a realizar la integral y luego se pide al usuario el tipo de función que quiere integrar.

### Sistemas de ecuaciones
Se pide al usuario los datos en forma de matriz y tras introducir los datos se da la opción de mostrar los datos o resolver por _Gauss_.

![](https://github.com/aigora/twQ103_1920-twq103-calculadora-cientifica/blob/master/Images/SistEc.PNG)


## Guía

Se comienza el programa en el menú donde existen 8 opciones:
* Operaciones Básicas
* Operaciones con Vectores
* Operaciones con Números Complejos
* Operaciones con Matrices
* Tabla periódica
* Constantes Numéricas
* Integrales
* Sistemas de Ecuaciones
* Apagar Sistema

![](https://github.com/aigora/twQ103_1920-twq103-calculadora-cientifica/blob/master/Images/Menu.PNG)

Se elige una de las opciones. En cada opción se pregunta si ha elegido bien la opción:
1.-Si  
2.-No
Si el usuario elige la opción 1 se ejecuta la función deseada. Si el usuario elige la opción 2 se sale del programa. Tras realizar la función se pregunta si quiere realizar la función de nuevo y se repite el proceso descrito anteriormente.




## Funciones
En este programa las funciones se han usado para simplificar el código usando cada opción del menú como una función; de esta manera las variables de cada opción no entran en conflicto.
* `int operacionesVectores();`
* `int operacionesMatrices();`
* `int datosTablaPeriodica();`
* `int operacionesBasicas();`
* `int operacionesComplejas();`
* `int operacionesIntegrales();`
* `int sistemasEcuaciones();`
   - void PideDatos(int *Dim, float Sist[][102]);
   - void EscribeDatos(int Dim, float Sist[][102]);
   - void ResuelveGauss(int Dim, float Sist[][102]);
* `int ConstantesNum();`

## Ficheros
### Explicación de los ficheros
Los ficheros se usan para registrar datos y mostrar los datos registrados.
* **Tabla periódica**: Se registran datos de los elementos de la tabla periódica para luego mostrárselos al usuario si los pide ya sea para buscar un elemento o mostrar todos los que están registrados. _NOTA_: _Se deben registrar antes los elementos si su fichero está en blanco. _
* **Ctes numéricas**: Se registran ctes para luego enseñárselas al usuario al igual que la tabla periódica.
Para acceder a un fichero y mostrar su contenido se usa un bucle que permite identificar, sabiendo ya el formato, los datos a mostrar.


### Formato

**Tabla Periódica**:
Nombre	Símbolo	Numero Atómico	Peso Molecular

**Ctes numéricas**
Nombre	Número


## Bibliografía
* http://cypascal.blogspot.com/2013/05/metodo-de-resolucion-de-ecuaciones-en-c.html
* Diego Rodriguez-Losada Gonzalez, Javier Muñoz Cano, Cecilia Garcia Cena. (2008). Libro: Introduccion a la programacion en C

