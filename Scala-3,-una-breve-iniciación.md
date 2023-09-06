Este documento es un resumen sobre la sintaxis y algunas características del lenguaje de programación Scala en su versión 3 (concretamente 3.3.0), de ninguna forma pretende convertirse en una guía para aprender a programar, es más, este documento está dirigido para lectores con conocimientos de programación en lenguajes orientados a objetos o estructurados, tales como: C, C++, Java, Python, etc..

Mi propósito es académico y busca dar una primera y breve visión de ese lenguaje de programación, haciendo énfasis en algunos conceptos esenciales que le permitan iniciar en la programación utilizando Scala.

Si tiene alguna comentario no dude en enviarlo a mi correo electrónico jorgaf@gmail.com.

## Conceptos básicos

[Scala](https://www.scala-lang.org) es un lenguaje de programación de alto nivel multipropósito y multiparadigma, es decir, se puede utilizar para desarrollar todo tipo de proyectos en diferentes plataformas, tales como: escritorio o Web. Dentro de los paradigmas que soporta, se encuentran la orientación a objetos (POO) y la programación funcional.

Scala se ejecuta utilizando la Máquina Virtual de Java (*JVM* por sus siglas en Inglés), esto le permite tener muchas características bastante interesantes, así por ejemplo: ser un lenguaje compilado e interpretado, multiplataforma, basado en bytecodes. Además, le permite integrarse y utilizar muchas de las librerías desarrolladas para otros lenguajes de programación como Java.

Entre otras de sus características que se pueden destacar se encuentran:

- Sintaxis concisa y legible, esta característica se puede ver más adelante cuando se mencione algunas estructuras de datos.
- Fuertemente tipeado, es decir, es un lenguaje en el que debe especificar el tipo de dato de cada uno de sus elementos que usará, aunque gracias a la inferencia de datos, se siente como un lenguaje dinámico.

Una de las principales aplicaciones de Scala está en el mundo de los datos, concretamente en BigData, ya que una de las herramientas utilizadas para el trabajo con grandes volúmenes de datos se ha construido utilizando ese lenguaje de programación. La herramienta se denomina [Apache Spark](https://spark.apache.org).

Hasta aquí este breve resumen, más adelante encontrará algunas otras características. 

Es momento de avanzar y empezar a preparar el entorno de desarrollo para Scala.

 
## Instalación

Para instalar Scala existen diferentes [opciones](https://www.scala-lang.org/download/3.3.0.html), muchas de ellas se basan en otras herramientas, tales como: [Coursier](https://get-coursier.io), [SDKMAN](https://sdkman.io) o [Homebrew](https://brew.sh/index_es), pero también existe la posibilidad de una instalación [directa](https://github.com/lampepfl/dotty/releases/tag/3.3.0).

Uno de los requisitos para su instalación es la máquina virtual de Java, se recomienda que para Scala 3 se instale JDK 11, si bien es el entorno de desarrollo (Java Development Kit), este incluye la JVM.

Un tema a considerar antes de la instalación es el Sistema Operativo que utiliza. La regla del pulgar sería la siguiente: *En sistemas operativos Windows, la mejor alternativa es la instalación directa, mientras que para sistemas operativos basados en *nix (Unix o Linux) puede seleccionar alguna de las herramientas anteriormente mencionadas*.

A continuación se presenta las instrucciones a seguir para realizar la instalación del entorno de desarrollo para Scala utilizando la herramienta SDKMAN, para un sistema operativo basado en Unix.

Una vez instalado SDKMAN, abrir un terminal y ejecutar los siguientes comandos:

Para la instalación de JDK 11, es necesario listar las versiones disponibles a través del siguiente comando:

```shell
sdk list java
```

Según la arquitectura de su computador se listarán varias opciones. Supondré que se encuentra en un equipo con arquitectura x64, es decir una arquitectura de 64 bits.

Luego de listar las opciones busque la fila que inicia por Temurin, ahora ubique la fila con la versión 11.0.20, finalmente, copie el texto que se encuentra en la última columna, en mi caso es *11.0.20-tem*. Algo así como se muestra en la siguiente tabla, que fue adaptada únicamente con fines didácticos:


|Vendor |Use   |Version |Dist|Status   |Identifier |
|-------|------|--------|----|---------|-----------|
|Temurin|>>>   |20.0.2  |tem |installed|20.0.2-tem |
|...    |...   |...     |... |...      |...        |
|       |      |11.0.20 |tem |         |11.0.20-tem|
|...    |...   |...     |... |...      |...        |


Para salir del listado debe presionar la letra q. 

El comando a ejecutar sería:

```shell
sdk install scala 11.0.20-tem
```

Como puede ver se utiliza el identificador para realizar la instalación de la versión seleccionada.

Es momento de instalar Scala, el proceso es similar, listar, seleccionar versión e instalar.

Lista las versiones de Scala

```shell
sdk list scala
```

El comando anterior generar más o menos lo siguiente salida:


Available Scala Versions

3.3.0

3.2.2

3.2.1

3.2.0

...

Seleccione la primera opción, al momento de escribir este documento 3.3.0. Para salir del listado presione q.

Instalar

```shell
sdk install scala 3.3.0
```

Una vez completado ambas instalaciones, usted ya cuenta con el entorno básico para empezar a crear programas Scala.

Adicionalmente, le sugiero instalar [Scala CLI](https://scala-cli.virtuslab.org) que es una herramienta para interactuar con el lenguaje de programación Scala que  permite compilar, ejecutar, probar y empaquetar código Scala. Además, combina todas las características que necesita para aprender este lenguaje de programación.

Scala CLI, también se puede instalar usando SDKMAN utilizando los comandos anteriormente mencionados:

Listar:

```shell
sdk list scalacli
``` 

Instalar

```shell
sdk install scalacli
```

Esta vez se omitió el identificador, así SDKMAN instalar la última versión disponible.

Una sugerencia final, puede usar un entorno de desarrollo integrado o IDE por sus siglas en Inglés, que soporte Scala. Uno de estos IDEs es [IntelliJ](https://www.jetbrains.com/es-es/idea/) que a través de un plugin da soporte para la programación en Scala. Descargue la versión Community Edition. El proceso de instalación de esta herramienta es visual y debe seguir los pasos que el instalador le señale.




# Sintaxis

Para el estudio de la sintaxis de Scala se usará una estrategia que se basa en la comparación entre el código de dos programas que resuelven el mismo problema. El primer programa está escrito en Java, mientras que el segundo se escribe en Scala. Ambos programas serán escritos en las herramientas REPL de cada lenguaje. El problema propuesto es presentar en pantalla los n primeros términos de la sucesión de Fibonacci.


El código Java que se usó fue el siguiente:

```Java
var primero = 0 //[1]
var segundo = 1 //[1]
var limite = 10 //[2]
int fibo
for( var i = 0; i < limite; i ++ ) {
    System.out.println(primero);
    fibo = primero + segundo;
    primero = segundo;
    segundo = fibo;
}
```


Recuerde que la herramienta REPL de Java se conoce como *JShell* y se puede invocar utilizando el comando *jshell* en una ventana terminal o de comandos.

- [1] Se utilizó inferencia de tipos de datos, por tal razón las variables deben tener un valor inicial
- [2] La variable se usa para determinar el número de elementos a generar

Es momento del código escrito para Scala

```Scala
var primero = 0
var segundo = 1
val limite = 10
var fibo = 0
for i <- 1 to limite do
   println(primero)
   fibo = primero + segundo
   primero = segundo
   segundo = fibo
```

Finalmente el código, pero esta vez escrito en Python

```Python
primero, segundo = 0, 1
limite = 10
fibo = 0
for i in range(limite): //[1]
    print(primero)
    fibo = primero + segundo
    primero = segundo
    segundo = fibo
```

- [1] range genera una secuencia de valores comprendidos entre 0 y 10.

Los tres programas generan la siguiente salida:


0

1

1

2

3

5

8

13

21

34

Las diferencias de sintaxis son bastante obvias, pero, también existen diferencias entre el significado de las palabras reservadas que son comunes en las versiones Java y Scala, por ejemplo, el uso de *var* en Java es diferente al de Scala, el primero lo emplea para señalar la inferencia de los tipos de datos, mientras que el segundo para señalar que son variables que pueden cambiar de valor, esto se lo ampliará más adelante.

Entre las versiones Scala y Python puede encontrar varias similitudes, pero, lo que más destaca es que ambas versiones utilizan indentación para definir bloques de código. Otra similitud es el uso secuencias en el ciclo for, Scala usa *to* y Python *range*.


## Valores y variables

Tomando como referencia el código anterior, dirija su atención a una de las variables *primero*, *segundo* o *fibo*, ahora observe la variable *limite* ¿encontró alguna diferencia?

Estoy seguro que si, las primeras en ser mencionadas utilizan la palabra reservada *var*, mientras que la última utiliza *val*. Se podría decir que las primeras son las variables que conoce desde que escribió su primer programa, mientras que *limite* es una variable que una vez asignado su valor inicial, este no puede cambiar, es decir su valor es inmutable, esa característica, se utiliza mucho dentro del paradigma de programación funcional, para evitar los efectos colaterales. Es por ello que prefiero el nombre de **valores** antes que el de variables.

Resumiendo:

- **val**, se usará para declarar valores, es decir variables inmutables (que no pueden cambiar su valor). Para diferenciarlas, use el nombre de valores.
- **var**, variables que pueden cambiar su valor, las variables de toda la vida.


## Inferencia tipo de datos

Revise nuevamente la versión del programa en Scala y responda a la pregunta ¿cuáles son los tipos de datos de las variables y del valor?

Como de seguro constató, los tipos de datos no fueron declarado, sin embargo, eso de ninguna manera significa que no tienen un tipo de dato, todo lo contrario, el tipo de dato fue inferido por el compilador de Scala.

Para la inferencia de los tipos de datos, es necesario que cada valor y variable tenga un valor inicial, sin el mismo es imposible que el compilador llegue a inferir el tipo de dato.

Le propongo el siguiente ejercicio: Use la herramienta repl de scala-cli para declarar una variable que represente la edad de una persona.

Para realizar el ejercicio propuesto debe realizar lo siguiente:

Ejecutar el repl, use el comando:

```shell
scala-cli repl
```

Ingrese las siguientes sentencias:

```Scala
var edad
```

```Scala
var edad = 10
```

```Scala
val age = 45
```

¿Cuál de las tres sentencias produce error?

La respuesta es la primera, de hecho repl espera el ingreso de algo más (para salir, borre con backspace todo el código)

Cuando ejecuta la segunda sentencia, repl le mostrará algo así:

```Scala
var edad: Int = 10
```

Fíjese como ahora aparece Int, es decir el tipo de dato que el compilador llegó a inferir en base al valor inicial. Se puede afirmar que la variable *edad* es de tipo Int

La tercera sentencia, produce una salida similar a la anterior, muestra Int como tipo de dato del valor *age*.


## Tipos de datos numéricos
## Tipo de dato String

# Estructuras de control
## If/then/else
## for loops

## Estructuras de datos
## Tuples
## Listas