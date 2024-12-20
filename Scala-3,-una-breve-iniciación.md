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
sdk install java 11.0.20-tem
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

Esta vez se omitió el identificador (Columna Identifier), así SDKMAN instalará la última versión disponible.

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

Estoy seguro que si, las primeras, utilizan la palabra reservada *var*, mientras que la última utiliza *val*. Se podría decir que las primeras son las variables que conoce desde que escribió su primer programa, mientras que *limite* es una variable que una vez asignado su valor inicial, este no puede cambiar, es decir su valor es inmutable, esa característica, se utiliza mucho dentro del paradigma de programación funcional, para evitar los efectos colaterales. Es por ello que prefiero el nombre de **valores** antes que el de variables.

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

Fíjese como ahora aparece Int, es decir el tipo de dato que el compilador llegó a inferir en base al valor inicial. Se puede afirmar que la variable *edad* es de tipo *Int*

La tercera sentencia, produce una salida similar a la anterior, muestra *Int* como tipo de dato del valor *age*.

Los ejemplos correctos, muestran el trabajo de la inferencia de datos, se declaran variables y valores sin tipo de dato, pero el compilador identifica el tipo de dato, para ello usa el valor inicial de cada uno. Una vez inferido el tipo de dato se asigna a la variable o el valor.

En algunos casos, especificar explícitamente los tipos puede hacer que nuestro código sea más fácil de entender y menos propenso a errores.

A continuación estudiará los diferentes tipos datos que posee Scala, iniciará con los tipos de datos numéricos.


## Tipos de datos numéricos

Scala ofrece una rica variedad de tipos de datos, que incluyen números enteros, flotantes, booleanos, caracteres y cadenas de texto. Cada uno de estos tipos tiene su propio conjunto de operaciones y métodos, lo que permite manipular datos de manera efectiva y eficiente.

Los tipos de datos ayudan a garantizar la seguridad del tipo, esto significa que el compilador puede verificar que las operaciones que se realizan sean válidas para el tipo de dato que está utilizando.

Entre los tipos de datos numéricos, existen dos grandes categorías: los números enteros y los números reales o flotantes.

Los números enteros se pueden representar así:

|Tipo de dato|Bits|Rango        |Ejemplo|
|------------|---:|------------:|-----------|
|Byte        |8   |-128 - 127    |<code>val u: Byte = 10<code>|
|Short       |16  |-32768 - 32767|<code>val t: Short = 500<code>|
|**Int**     |32  |-2147483648 - 2147483647|<code>val p: Int = 1000<code>|
|Long        |64  |-9223372036854775808 - 9223372036854775807|<code>val l: Long = 10000000000L <code>|

Mientras que los reales se pueden resumir así:

|Tipo de dato|Bits|Ejemplo      |
|------------|---:|------------:|
|Float       |32  |<code>val u: Float = 1.23F<code>  |
|**Double**  |64  |<code>val t: Double = 3.14159<code>|

Para consultar la precisión de los tipos de datos, es necesario remitirse al estándar [IEEE754](https://es.wikipedia.org/wiki/IEEE_754).

Para ambos conjuntos, enteros y reales, se ha resaltado en negrita los tipos que se usan frecuentemente.

No olvide que para los dos grupos se utilizan los mismos operadores aritméticos. 

Pero, los tipos numéricos no son los únicos que existen dentro de Scala. En el próximo apartado revisará las cadenas de texto.

## Tipo de dato String

Este tipo de dato se utiliza para representar una serie o cadena de caracteres. Al igual que Java, una variable o valor declarada como  **String** es un objeto de la clase String.

Al igual que con los datos numéricos, los valores declarados como *String* son inmutables.

Cuando declare una variable o valor de tipo String tiene dos alternativas. Analice el siguiente código:

```Scala
val text = "Hola, bienvenido"
val multiline = """
     | Esto es un ejemplo de texto
     | dividido en
     | varias líneas
     |  (Además, incluye "tabulación")
     | """

```

Para el valor denominado **multiline**, las barras verticales son incluidas por REPL de Scala-cli (no fuero digitadas).

Ambos valores son de tipo String, aunque la segunda se declara utilizando tres comillas dobles de apertura y tres de cierre.

Además de la diferencia de sintaxis, hay que destacar que cuando se crea una valor o variable String multi-línea se puede evitar el uso de las secuencias de escape como \n para salto de línea, \t para tabulación hacia la derecha o \" para comillas dobles.

El valor de la variable multiline quedaría así:
```Shell
val multiline: String = "
Esto es un ejemplo de texto
dividido en
varias líneas
	(Además, incluye "tabulación")
"
```

Dentro de Scala el tipo de dato String posee otra característica denominada interpolación. La interpolación es una mecanismo que permite: a) convertir a una cadena de texto en una plantilla y b) sustituir ciertos elementos de esa plantilla con expresiones. Un ejemplo viene bien para comprender este concepto.

```Scala
val city = "Loja"
val population = 170280
println(s"La ciudad de $city tiene una población de $population") //[1]
```

La salida que genera el código anterior:

```Shell
La ciudad de Loja tiene una población de 170280
```

Regresando al código anterior, en [1] encuentra una cadena de texto precedida por la letra s y que dentro de las comillas dobles encuentra el signo de $ que antecede a el nombre de un valor. Esta es la forma que permite señalar que la cadena de texto debe ser interpolada (reemplazar la combinación $<nombre_valor> por el valor que este posee).

La interpolación no solamente se puede usar con el método println, sino que también con valores, así:

```Scala
val canton = "Quito"
val poblacion = 2781641
val template = s"En el 2020 $canton será el cantón más poblado del país con $poblacion personas."
```

Salida:
```Shell
val canton: String = Quito
val poblacion: Int = 2781641
val template: String = En el 2020 Quito será el cantón más poblado del país con 2781641 personas.
```

Así como se mencionó, es posible usar expresiones, un ejemplo:

```Scala
println(s"2 + 2 = ${2 + 2}")
val output = s"2 + 2 = ${2 + 2}"
println(output)
```
Salida:

```Shell
2 + 2 = 4
2 + 2 = 4
```

Existen otros interpoladores, pero que quedan fuera de esta breve introducción. Es momento de avanzar y estudiar las estructuras de control.

# Estructuras de control

Al igual que otros lenguajes de programación, Scala tiene un grupo de estructuras que permiten controlar el flujo de ejecución secuencial de un programa, pero con una diferencia, esas estructuras de control devuelven un valor.

Inicie la revisión de las estructuras de control con las estructuras de selección.

## If/then/else

Tradicionalmente, ha empleado las estructura de control así:

```Scala
val edad = 18
if edad >= 18 then
   println("Mayor de edad")
else
   println("Menor de edad")
```

Pero, en Scala puede usar cualquier estructura de control para asignar valores ya que son expresiones.

```Scala
val edad = 18
val resultado = if edad >= 18 then "Mayor de edad" else "Menor de edad"
println(resultado)
```
El valor *resultado* obtendrá su valor dependiendo del valor *edad*, es decir, se usa el if then else para asignar un valor.

Una variante de esta estructura de control sería if/then/else if. Analice el siguiente ejemplo:

```Scala
val edad = 9
if edad < 10 then
   println("Niña(o)")
else if edad >= 10 && edad < 18 then
   println("Adolescente")
else if edad >= 18 && edad < 65 then
   println("Adulto")
else
   println("Adulto mayor")
```

Como pudo observar se trata de una concatenación de *if then* + *else*. Si compara esta concatenación, le resultará similar a una *switch*, aunque se pueden utilizar otras operadores relacionales y no sólo la igualdad. Además, el último *else* se similar al caso por defecto (*default*) del *switch*.

## Ciclo for

En el programa se se presentó al inicio, se utilizó un ciclo *for* se podría decir de la forma tradicional, aquí el código:

```Scala
...
for i <- 1 to limite do
   ...
```

En realidad, el *for* anterior no tiene mucho de tradicional, ya que <code>1 to limite</code> en realidad genera una colección de valores denominada rango (Range).


Otra forma de usar este ciclo repetitivo es usarlo para iterar una estructura de datos o como se dice en Scala, una colección de elementos (este tema se hablará más adelante).

```Scala
val notas = List(10, 8, 6, 7, 9) //[1]
for i <- notas do
   println(i)
```

La salida:

10

8

6

7

9

[1] Se declara una colección de elementos, denominada lista.

Ese ciclo *for* se puede comprar con el *foreach* que poseen otros lenguajes de programación, como por ejemplo Java; sin embargo, existen marcadas diferencias en sus sintaxis.

En Scala este ciclo repetitivo tiene varias opciones, como por ejemplo:

- Múltiples generadores y
- *Guards*

Un ejemplo:

```Scala
for
   i <- 1 to 3
   j <- 2 to 6
   if  i == j
do
   println(i)
```

Salida:

2

3

Le sugiero que use ChatGPT para aprender sobre multiples generadores y *Guards*, aunque este último agrega una condición que se debe cumplir, por ejemplo: para  llegar a la sentencia <code>println</code> en el código anterior.

¿Y cómo podemos usar un ciclo for como una expresión? La respuesta a esta pregunta, se puede ver en el siguiente código:

```Scala
val provincias = List("Loja", "El Oro", "Zamora")
val provMayusculas = for name <- provincias yield name.toUpperCase
```

En este caso se usa la palabra reservada *yield* para señalar el valor a devolver. Para el ejemplo sería el nombre de cada provincia en mayúsculas. El resultado que genera la última expresión es una nueva lista.

# Estructuras de datos

Cuando revisó el tema del ciclo *for*, usted usó ciertas estructuras de datos o como se dice en la documentación de Scala colecciones de datos, concretamente se usaron listas y rangos.

Las listas (*List*) y los rangos (*Range*) ambos son un subtipo de secuencias, la primera una secuencia lineal, mientras que la segunda un secuencia indexada.

Por ahora se concentrará en las listas.

## Listas

Una lista es una clase inmutable que representa una colección ordenada de elementos de un mismo tipo de dato; además, se trata de una lista enlazada.

A continuación se muestran algunos ejemplos de declaración de listas

```Scala
val edades = List(10, 20, 30)
val notas = List(8.9, 5.3, 7.1, 8.9)
val nombres = List("Paltas", "Catamayo", "Pindal", "Espíndola" )
```

Las listas anteriores también se pueden declarar indicando explícitamente sus tipos de datos

```Scala
val edades:List[Int] = List(10, 20, 30)
val notas: List[Double] = List(8.9, 5.3, 7.1, 8.9)
val nombres: List[String] = List("Paltas", "Catamayo", "Pindal", "Espíndola" )
```

Para acceder a sus elementos se debe usar un índice que señala la posición del elemento que se quiere obtener, así por ejemplo:

```Scala
nombres(0)
edades(2)
```

No olvide que en Scala, al igual que en otros lenguajes el índice o posición inicia en 0.

Por temas de desempeño se recomienda utilizar una lista, con un grupo pequeño de elementos, cuando necesite trabajar con muchos elementos se recomienda usar la clase *Vector*.

A continuación se presentan algunos ejemplos del trabajo que se puede realizar con las listas:

```Scala
val edades = List(10, 20, 30)
val edades2 = edades :+ 40 //[1]
val edades3 = edades :++ List(40, 50, 60) //[2]
```

Recuerde que una lista es inmutable, es decir que no puede cambiar su valor, razón por la cual las sentencias [1] y [2] crean una nueva lista. En el caso de [1], en esa nueva lista tiene los valores 10, 20, 30 y 40; mientras que, en [2] la nueva lista tendrá los valores 10, 20, 30, 40, 50 y 60.

En resumen:

- :+ se usa cuando se trata de agregar un elemento.
- :++ se usa para agregar varios elementos, una lista.

Ambos métodos agregan los valores al final de la lista, pero como se trata de una lista enlazada se puede agregar antes, para ello debe usar el operador ::, así:

```Scala
val edades = List(10, 20, 30)
val edades2 =  40 :: edades //[1]
val edades3 = List(40, 50, 60) ::: edades //[2]
```

La lógica es la misma que en el ejemplo anterior, agregar un nuevo elemento o un grupo de elementos. Note la diferencia para un elemento se usa *::*, para varios *:::*.

Antes de terminar una pregunta ¿qué resultado se obtiene al ejecutar <code>List(40, 50, 60) :: edades</code>?

Una respuesta corta: una nueva estructura de datos que puede contener números enteros y otra lista. Esto se puede observar al revisar el tipo de dato que se genera al ejecutar la expresión anterior:

```Scala
val res0: List[Int | List[Int]] = List(List(40, 50, 60), 10, 20, 30)
```

Para comprender mejor el resultado anterior, se sugiere buscar información *Union Types*.

Hasta aquí esta primera presentación de las listas en donde se presentó algunas de las características y funciones de esta estructura de datos. Considere que aún no aprende a trabajar con listas y programación funcional.

## Tuples

Las tuplas son otra estructura de datos que permite representar un grupo *reducido* de datos **heterogéneos**.

Un ejemplo: suponga que necesita representar, como una única estructura de datos a los nombres de un estudiante y su edad. Aquí se podría usar una tupla de 2 elementos así:

```Scala
val data: Tuple2[String, Int] = ("Jorge", 46)
```

Note como se crea la tupla, y la forma en la que se especifica los tipos de datos que contendrá. La tupla se denomina data y tiene dos valores, representados como una misma estructura, que tiene los valores Jorge y 46.

Para acceder a los valores puede hacerlo así:

```Scala
println(data(0))
println(data(1))
```

Se usa la posición del valor que se necesita consultar. Otra forma de acceso es la siguiente:

```Scala
println(data._1)
println(data._2)
```

Se utilizan métodos identificados por *_1* y *_2*.

Es posible que ahora mismo esté cuestionando la utilidad de esta estructura de datos. Pero, si se ubica en el mundo de la orientación a objetos, para hacer lo mismo, tendría que hacer:

1. Crear una clase
2. Crear dos atributos
3. Agregar un constructor
4. Agregar los métodos de acceso (get y set)
5. Usar el constructor para crear un objeto
6. Usar los métodos get para obtener los valores.

¿Ahora le queda más claro la utilidad de las tuplas?

En versiones anteriores a la 3, en Scala, únicamente podía crear tuplas de 22 elementos (Tuple22). Aunque esa restricción fue [eliminada](https://docs.scala-lang.org/scala3/reference/dropped-features/limit22.html) y se ha creado una clase denominada [TupleXXL](https://scala-lang.org/api/3.x/scala/runtime/TupleXXL.html).

También es posible combinar ambas estructuras de datos y trabajar por ejemplo con una lista de tuplas o con una tupla con un elemento que sea una lista. Aquí los ejemplos:

```Scala
val students : List[(String, Int, Double)] = List(("Gaudí", 4, 1.77), ("Picaso", 10, 1.90), ("Dalí", 11, 1.82), ("Botero", 8, 2.0))
val freq: (String, List[String]) = ("Scala", List("http://...", "https://..."))
```


## **1. Introducción a `Map` en Scala 3**
Un `Map` es una **colección inmutable** que almacena pares clave-valor. Es similar a un diccionario en otros lenguajes como Python o JavaScript.

En Scala, el tipo más común es **`scala.collection.immutable.Map`**, que es inmutable por defecto.

**Ejemplo básico**:
```scala
val myMap = Map("Alice" -> 30, "Bob" -> 25, "Charlie" -> 40)
println(myMap) // Map(Alice -> 30, Bob -> 25, Charlie -> 40)
```

---

## **2. Creación de Map**
Hay varias formas de crear un `Map` en Scala:

### a) **Uso de pares clave-valor con `->`**
```scala
val ages = Map("Alice" -> 30, "Bob" -> 25)
```

### b) **Uso de tuplas**
```scala
val ages = Map(("Alice", 30), ("Bob", 25))
```

---

## **3. Acceso a valores en un Map**
Puedes acceder a un valor usando la **clave**. Si la clave no existe, obtendrás una excepción `NoSuchElementException`.

### a) **Acceso con `()`**
```scala
val ages = Map("Alice" -> 30, "Bob" -> 25)
println(ages("Alice")) // 30
```

### b) **Método `get` (devuelve una `Option`)**
El método `get` devuelve un `Some(valor)` si la clave existe o `None` si no existe. Es más seguro que usar `()`.

```scala
val ages = Map("Alice" -> 30, "Bob" -> 25)
println(ages.get("Alice")) // Some(30)
println(ages.get("Tom"))   // None
```

### c) **Uso de `getOrElse`**
Si quieres un valor predeterminado cuando la clave no existe, usa `getOrElse`.

```scala
println(ages.getOrElse("Tom", 0)) // 0
```

---

## **4. Iterar sobre un Map**
Puedes recorrer un `Map` usando un bucle `for` o métodos funcionales como `foreach` y `map`.

### a) **Iterar con un `for`**
```scala
val ages = Map("Alice" -> 30, "Bob" -> 25)

for ((name, age) <- ages) {
  println(s"$name tiene $age años")
}
```

### b) **Usar `foreach`**
```scala
ages.foreach { case (name, age) => println(s"$name tiene $age años") }
```

---

## **5. Operaciones comunes en Map**

### a) **Agregar elementos**
Puedes agregar elementos usando el operador `+` o `updated`.

```scala
val ages = Map("Alice" -> 30)
val newAges = ages + ("Bob" -> 25) // Agrega un elemento
println(newAges) // Map(Alice -> 30, Bob -> 25)
```

### b) **Eliminar elementos**
Usa el operador `-` para eliminar un elemento.

```scala
val ages = Map("Alice" -> 30, "Bob" -> 25)
val updatedAges = ages - "Bob"
println(updatedAges) // Map(Alice -> 30)
```

### c) **Filtrar elementos**
Usa el método `filter` para quedarte con las claves o valores que cumplan una condición.

```scala
val ages = Map("Alice" -> 30, "Bob" -> 25, "Charlie" -> 40)
val filteredAges = ages.filter { case (_, age) => age > 30 }
println(filteredAges) // Map(Charlie -> 40)
```

### d) **Transformar elementos**
Usa `map` para aplicar una función a cada par clave-valor.

```scala
val ages = Map("Alice" -> 30, "Bob" -> 25)
val updatedAges = ages.map { case (name, age) => (name, age + 1) }
println(updatedAges) // Map(Alice -> 31, Bob -> 26)
```

---

## **6. Map mutable vs inmutable**
Por defecto, `Map` en Scala es **inmutable**. Si necesitas mutabilidad, puedes usar `scala.collection.mutable.Map`.

### Ejemplo de `mutable.Map`
```scala
import scala.collection.mutable

val mutableMap = mutable.Map("Alice" -> 30, "Bob" -> 25)
mutableMap("Alice") = 35 // Actualiza el valor
mutableMap += ("Charlie" -> 40) // Agrega un elemento
println(mutableMap) // Map(Alice -> 35, Bob -> 25, Charlie -> 40)
```

---

## **7. Operaciones adicionales**

- **`keys`**: Devuelve todas las claves del `Map`.
- **`values`**: Devuelve todos los valores del `Map`.
- **`isEmpty`** y `nonEmpty`: Comprueba si un `Map` está vacío.

```scala
val ages = Map("Alice" -> 30, "Bob" -> 25)

println(ages.keys)   // Set(Alice, Bob)
println(ages.values) // Iterable(30, 25)
println(ages.nonEmpty) // true
```

---

## **Resumen: Principales Métodos de Map**
| Método         | Descripción                           |
|----------------|---------------------------------------|
| `get(key)`     | Devuelve `Some(valor)` o `None`.      |
| `getOrElse`    | Devuelve un valor predeterminado.     |
| `+`            | Agrega un elemento.                  |
| `-`            | Elimina un elemento.                 |
| `filter`       | Filtra elementos según una condición.|
| `map`          | Transforma claves y valores.         |
| `keys`         | Devuelve las claves del Map.         |
| `values`       | Devuelve los valores del Map.        |

---

### **Ejercicio Práctico**
Dado el siguiente `Map` de productos y precios:

```scala
val products = Map("Manzana" -> 2.5, "Banana" -> 1.0, "Naranja" -> 3.0)
```

1. Encuentra el precio de la "Manzana".
2. Agrega un nuevo producto, "Pera" con precio 2.0.
3. Incrementa todos los precios en un 10%.
4. Filtra los productos que cuestan más de 2.5.
De esta forma ha cubierto los conceptos mínimos fundamentales de Scala en su versión 3. Queda de lado muchos otros elementos y conceptos, pero, que ahora mismo no son esenciales.

Espero que este material sea de su utilidad.