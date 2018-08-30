> Basado en [W3School](https://www.w3schools.com/pHP/)

## Contenido
1. [Introducción Rápida a PHP](#introduccion-rapida-a-php)
2. [Sintaxis](#sintaxis)
3. [Variables](#variables)
4. [Constantes](#constantes)
5. [Condicionales](#condicionales)
6. [Ciclos](#ciclos)
7. [Funciones](#funciones)


# Introducción Rápida a PHP

PHP es un lenguaje de script del servidor, y una herramienta poderosa para hacer páginas web dinámicas e interactivas.

Los scripts de PHP se ejecutan en el servidor.

## ¿Qué es PHP?
* PHP es un acrónimo de "PHP: Hypertext Preprocessor"
* PHP es un lenguaje de programación de código abierto ampliamente utilizado.
* Los scripts PHP se ejecutan en el servidor
* PHP se puede descargar y utilizar gratis

## ¿Qué es un archivo PHP?
* Los archivos PHP pueden contener texto, HTML, CSS, JavaScript y código PHP
* El código PHP se ejecutan en el servidor, y el resultado se devuelve al navegador como HTML plano
* Los archivos PHP tienen extensión ".php"

## Lo que se puede hacer con PHP
* PHP puede generar páginas con contenidos dinámicos
* PHP puede crear, abrir, leer, escribir, borrar y cerrar archivos en el servidor
* PHP puede recopilar datos de formularios
* PHP puede enviar y recibir cookies
* PHP puede añadir, borrar, modificar los datos de una base de datos
* PHP se puede utilizar para controlar de acceso de usuario
* PHP puede cifrar los datos

# Sintaxis

Un script PHP se puede colocar en cualquier parte del documento.

Un script PHP comienza con `<?php` Y termina con `?>`

```
<?php
// PHP code goes here
?>
```

La extensión de archivo por defecto para archivos PHP es ".php".

Un archivo PHP normalmente contiene etiquetas HTML, y un código de programación PHP.

A continuación, tenemos un ejemplo de un archivo PHP simple, con un script PHP que utiliza una función integrada en PHP "echo" para generar el texto "Hello World!" como salida en una página web:

**Ejemplo**
```
<!DOCTYPE html>
<html>
<body>

<h1>My first PHP page</h1>

<?php
echo "Hello World!";
?>

</body>
</html>
```

## Los comentarios en PHP

Un comentario en el código PHP es una línea que no se ejecuta como parte del programa. Su único propósito es ser leído por alguien que está accediendo al código.

```
<?php
// This is a single-line comment

# This is also a single-line comment

/*
This is a multiple-lines comment block
that spans over multiple
lines
*/

// You can also use comments to leave out parts of a code line
$x = 5 /* + 15 */ + 5;
echo $x;
?>
```

## PHP Sensibilidad a mayúsculas

En PHP, todas las palabras clave (por ejemplo, `if`, `else`, `while`, `for`, etc.), clases, funciones, y funciones definidos por el usuario no distinguen entre mayúsculas y minúsculas.

# Variables

En PHP, una variable comienza con el signo $, seguido del nombre de la variable.

Cuando se asigna un valor a una variable de texto, poner comillas alrededor del valor.

A diferencia de otros lenguajes de programación, PHP tiene ningún mandato para declarar una variable. Se creó el primer momento en que se asigna un valor a la misma.

```
<?php
$txt = "Hello world!";
$x = 5;
$y = 10.5;
?>
```
Una variable puede tener un nombre corto (como X e Y) o un nombre más descriptivo (edad, carname, total_volume).

## Reglas para las variables de PHP

* Una variable comienza con el signo $, seguido del nombre de la variable
* Un nombre de variable debe comenzar con una letra o el carácter de subrayado
* Un nombre de variable no puede comenzar con un número
* Un nombre de variable sólo puede contener caracteres y guiones alfanuméricos (AZ, 0-9 y \_)
* Los nombres de variables entre mayúsculas y minúsculas (`$edad` y `$EDAD` son dos variables diferentes)

## Mostrar variables

```
<?php
$txt = "W3Schools.com";
echo "I love $txt!";
?>
```

```
<?php
$x = 5;
$y = 4;
echo $x + $y;
?>
```

### PHP es un lenguaje débilmente tipeado

En los ejemplos anteriores, no teníamos que decirle a PHP de qué tipo de datos son las variables. PHP convierte automáticamente la variable para el tipo de datos correcto, en función de su valor.

## Alcance de las variables

En PHP, las variables se pueden declarar en cualquier parte del código. El alcance de una variable es la parte de la secuencia de código, donde se puede hacer referencia / usar la variable. PHP tiene tres ámbitos variables diferentes:
* local
* global
* estático

Una variable declarada fuera de una función tiene un alcance global y sólo se puede acceder fuera de una función:
```
<?php
$x = 5; // global scope

function myTest() {
    // using x inside this function will generate an error
    echo "<p>Variable x inside function is: $x</p>";
}
myTest();

echo "<p>Variable x outside function is: $x</p>";
?>
```
Una variable declarada dentro de una función tiene un alcance local y sólo se puede acceder dentro de esa función:
```
<?php
function myTest() {
    $x = 5; // local scope
    echo "<p>Variable x inside function is: $x</p>";
}
myTest();

// using x outside the function will generate an error
echo "<p>Variable x outside function is: $x</p>";
?>
```
>Puede tener variables locales con el mismo nombre en diferentes funciones, ya que las variables locales sólo son reconocidos por la función en la que se declaran.

La palabra clave `global` se utiliza para acceder a una variable global dentro de una función. Para ello, se utiliza la palabra clave `global` antes de las variables (dentro de la función):

```
<?php
$x = 5;
$y = 10;

function myTest() {
    global $x, $y;
    $y = $x + $y;
}

myTest();
echo $y; // outputs 15
?>
```
PHP también almacena todas las variables globales en una matriz llamada `$GLOBALS[Índice]`. El índice contiene el nombre de la variable. Esta matriz también se puede acceder desde dentro de las funciones y se puede utilizar para actualizar las variables globales directamente.

El ejemplo anterior se puede reescribir como esto:
```
<?php
$x = 5;
$y = 10;

function myTest() {
    $GLOBALS['y'] = $GLOBALS['x'] + $GLOBALS['y'];
}

myTest();
echo $y; // outputs 15
?>
```
Normalmente, cuando se ha completado/ejecutado una función, todas sus variables se eliminan. Sin embargo, a veces queremos que una variable local no se elimine. Lo necesitamos para un trabajo más.

Para ello, utilice la palabra clave `static` cuando se declara la variable:
```
<?php
function myTest() {
    static $x = 0;
    echo $x;
    $x++;
}

myTest();
myTest();
myTest();
?>
```
**Nota**: La variable sigue siendo local a la función.

## Tipos de datos
PHP soporta los siguientes tipos de datos:

* String
* Integer
* Float
* Boolean
* Array
* Object
* Null
* Resource


```
<?php
// String
$x = "Hello world!";
$y = 'Hello world!';

echo $x;
echo "<br>";
echo $y;

// Integer
$x = 5985;
var_dump($x);

// Float
$x = 10.365;
var_dump($x);

// Array
$cars = array("Volvo","BMW","Toyota");
var_dump($cars);

// Object
class Car {
    function Car() {
        $this->model = "VW";
    }
}

// create an object
$herbie = new Car();

// show object properties
echo $herbie->model;

// Null
$x = "Hello world!";
$x = null;
var_dump($x);


?>
```

# Constantes

Una constante es un identificador (nombre) para un valor simple. El valor no se puede cambiar durante la ejecución del código.

Un nombre válido constante comienza con una letra o un guión bajo (sin signo $ antes del nombre de constante).

**Nota**: A diferencia de las variables, las constantes son automáticamente globales a través de todo el código.

```
<?php
define("SALUDO", "Bienvenidos a Webapps de atrás para adelante!");
echo SALUDO;
?>
```
# Operadores

* Operadores aritméticos
* Operadores de Asignación
* Operadores de comparación
* Operadores de incremento / decremento
* Operadores logicos
* Operadores de cadenas
* Operadores de matriz

### [Ejemplos](https://www.w3schools.com/pHP/php_operators.asp)

# Condicionales

* `if` declaración - Ejecuta código si una condición es verdadera
* `if...else` declaración - Ejecuta código si una condición es verdadera y otro código si esa condición es falsa
* `if...elseif....else` declaración - ejecuta códigos diferentes por más de dos condiciones
* `switch` declaración - selecciona uno de los muchos bloques de código para ser ejecutado

```
<?php
$t = date("H");

if ($t < "10") {
    echo "Have a good morning!";
} elseif ($t < "20") {
    echo "Have a good day!";
} else {
    echo "Have a good night!";
}
?>
```

```
<?php
$favcolor = "red";

switch ($favcolor) {
    case "red":
        echo "Your favorite color is red!";
        break;
    case "blue":
        echo "Your favorite color is blue!";
        break;
    case "green":
        echo "Your favorite color is green!";
        break;
    default:
        echo "Your favorite color is neither red, blue, nor green!";
}
?>
```

# Ciclos

1. `while` - bucles a través de un bloque de código, siempre y cuando la condición especificada es verdadera
2. `do...while` - los bucles a través de un bloque de código una vez, y luego se repite el bucle siempre que la condición especificada es cierto
3. `for` - bucles a través de un bloque de código un número determinado de veces
4. `foreach` - los bucles a través de un bloque de código para cada elemento de una matriz

**1.**
```
<?php
$x = 1;

while($x <= 5) {
    echo "The number is: $x <br>";
    $x++;
}
?>
```
**2.**
```
<?php
$x = 1;

do {
    echo "The number is: $x <br>";
    $x++;
} while ($x <= 5);
?>
```
**3.**
```
<?php
for ($x = 0; $x <= 10; $x++) {
    echo "The number is: $x <br>";
}
?>
```
**4.**
```
<?php
$colors = array("red", "green", "blue", "yellow");

foreach ($colors as $value) {
    echo "$value <br>";
}
?>
```

# Funciones

### Sin argumentos
```
<?php
function writeMsg() {
    echo "Hello world!";
}

writeMsg(); // call the function
?>
```

### Con argumentos
```
<?php
function familyName($fname, $year) {
    echo "$fname Refsnes. Born in $year <br>";
}

familyName("Hege", "1975");
familyName("Stale", "1978");
familyName("Kai Jim", "1983");
?>
```

### Con valor por defecto
```
<?php
function setHeight($minheight = 50) {
    echo "The height is : $minheight <br>";
}

setHeight(350);
setHeight(); // will use the default value of 50
setHeight(135);
setHeight(80);
?>
```

### Con retorno de valores
```
<?php
function sum($x, $y) {
    $z = $x + $y;
    return $z;
}

echo "5 + 10 = " . sum(5, 10) . "<br>";
echo "7 + 13 = " . sum(7, 13) . "<br>";
echo "2 + 4 = " . sum(2, 4);
?>
```
