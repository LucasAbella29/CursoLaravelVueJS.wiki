> Basado en [W3School](https://www.w3schools.com/pHP/)

## Contenido
1. [Introducción Rápida a PHP](#introduccion-rapida-a-php)
2. [Sintaxis](#sintaxis)
3. [Variables](#variables)
4. [Constantes](#constantes)
5. [Condicionales](#condicionales)
6. [Ciclos](#ciclos)
7. [Funciones](#funciones)
8. [Arreglos](#arreglos)
9. [Formularios](#formularios)
10. [Base de Datos](#conexión-a-una-base-de-datos)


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

```php
<?php
// PHP code goes here
?>
```

La extensión de archivo por defecto para archivos PHP es ".php".

Un archivo PHP normalmente contiene etiquetas HTML, y un código de programación PHP.

A continuación, tenemos un ejemplo de un archivo PHP simple, con un script PHP que utiliza una función integrada en PHP "echo" para generar el texto "Hello World!" como salida en una página web:

**Ejemplo**
```php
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

```php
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

```php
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

```php
<?php
$txt = "W3Schools.com";
echo "I love $txt!";
?>
```

```php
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
```php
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
```php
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

```php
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
```php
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
```php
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


```php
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

```php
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

```php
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

```php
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
```php
<?php
$x = 1;

while($x <= 5) {
    echo "The number is: $x <br>";
    $x++;
}
?>
```
**2.**
```php
<?php
$x = 1;

do {
    echo "The number is: $x <br>";
    $x++;
} while ($x <= 5);
?>
```
**3.**
```php
<?php
for ($x = 0; $x <= 10; $x++) {
    echo "The number is: $x <br>";
}
?>
```
**4.**
```php
<?php
$colors = array("red", "green", "blue", "yellow");

foreach ($colors as $value) {
    echo "$value <br>";
}
?>
```

# Funciones

### Sin argumentos
```php
<?php
function writeMsg() {
    echo "Hello world!";
}

writeMsg(); // call the function
?>
```

### Con argumentos
```php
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
```php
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
```php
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
# Arreglos

Un arreglo almacena varios valores en una sola variable. Un arreglo puede contener muchos valores bajo un único nombre, y uno puede acceder a los valores individuales referenciando a un número índice del mismo.

En PHP, hay tres tipos de arreglos:

* Arrays indexados - cadenas con un índice numérico
* Arrays asociativos - cadenas con claves nombradas
* Arrays multidimensionales - Los arreglos que contienen uno o más arreglos

## Arreglos indexados

Hay dos maneras de crear arreglos indexados:

El índice se puede asignar de forma automática (índice siempre empieza en 0), así:
```php
$cars = array("Volvo", "BMW", "Toyota");
```
o el índice se puede asignar de forma manual:
```php
$cars[0] = "Volvo";
$cars[1] = "BMW";
$cars[2] = "Toyota";
```
Ejemplo de recorrido de un arreglo indexado.
```php
<?php
$cars = array("Volvo", "BMW", "Toyota");
$arrlength = count($cars);

for($x = 0; $x < $arrlength; $x++) {
    echo $cars[$x];
    echo "<br>";
}
?>
```
## Arreglos asociativos

Los arreglos asociativos son arreglos que utilizan como claves nombres que referencian a los elementos.

Hay dos maneras de crear un arreglo asociativo:
```php
$age = array("Peter"=>"35", "Ben"=>"37", "Joe"=>"43");
```
o:
```php
$age['Peter'] = "35";
$age['Ben'] = "37";
$age['Joe'] = "43";
```
Ejemplo de recorrido de un arreglo asociativo
```php
<?php
$age = array("Peter"=>"35", "Ben"=>"37", "Joe"=>"43");

foreach($age as $x => $x_value) {
    echo "Key=" . $x . ", Value=" . $x_value;
    echo "<br>";
}
?>
```
## Arreglos multidimensionales (matrices)

Una matriz bidimensional es un arreglo de arreglos (una matriz tridimensional es una matriz de matrices de arreglos).
```php
<?php
$cars = array
  (
  array("Volvo",22,18),
  array("BMW",15,13),
  array("Saab",5,2),
  array("Land Rover",17,15)
  );

  for ($row = 0; $row < 4; $row++) {
    echo "<p><b>Row number $row</b></p>";
    echo "<ul>";
    for ($col = 0; $col < 3; $col++) {
      echo "<li>".$cars[$row][$col]."</li>";
    }
    echo "</ul>";
  }
?>
```
# Superglobales
Varias variables predefinidas en PHP son "superglobales", lo que significa que siempre son accesibles, independientemente del alcance -y se puede acceder a ellos desde cualquier función, clase o archivo sin tener que hacer nada especial.

* $GLOBALS
* $\_SERVER
* $\_REQUEST
* $\_POST
* $\_GET
* $\_FILES
* $\_ENV
* $\_COOKIE
* $\_SESSION

# Formularios
```php
<html>
<body>

<form action="welcome.php" method="post">
Name: <input type="text" name="name"><br>
E-mail: <input type="text" name="email"><br>
<input type="submit">
</form>

</body>
</html>
```
Cuando el usuario rellena el formulario de arriba y hace clic en el botón de envío, los datos del formulario se envían para su procesamiento en un archivo PHP llamado "welcome.php". Los datos del formulario se envían mediante el método POST HTTP.

Para visualizar los datos presentados que podría simplemente eco de todas las variables. El script "welcome.php" se ve así:
```php
<html>
<body>

Welcome <?php echo $_POST["name"]; ?><br>
Your email address is: <?php echo $_POST["email"]; ?>

</body>
</html>
```
La salida podría ser algo como esto:
> Welcome John
>
> Your email address is john.doe@example.com

## GET vs. POST
Tanto GET y POST crean una matriz (por ejemplo `array (clave => valor, clave2 => valor2, key3 => valor3, ...)`). Esta matriz tiene pares clave / valor, donde las claves son los nombres de los controles de formulario y los valores son los datos de entrada del usuario.

Tanto GET como POST son tratados como `$_GET` y `$_POST`. Estos son superglobales, lo que significa que siempre son accesibles, independientemente del alcance -y se puede acceder a ellos desde cualquier función, clase o archivo sin tener que hacer nada especial.

`$_GET` es un conjunto de variables pasadas al script actual a través de los parámetros de URL.

`$_POST` es un conjunto de variables pasadas al script actual mediante el método HTTP POST.

### ¿Cuándo a usar GET?
La información enviada desde un formulario con el método GET es visible para todos (todos los nombres y valores de las variables se muestran en la URL). GET también tiene límites en la cantidad de información a enviar. La limitación es de unos 2.000 caracteres. Sin embargo, ya que las variables se muestran en la URL, es posible marcar la página. Esto puede ser útil en algunos casos.

GET pueden ser utilizados para el envío de datos no sensibles.

**Nota**: GET **nunca** debe ser utilizado para el envío de contraseñas u otra información **sensible**!

### ¿Cuándo utilizar POST?
La información enviada desde un formulario con el método POST es invisible para los demás (todos los nombres / valores están incrustados dentro del cuerpo de la petición HTTP) y no hay límites en la cantidad de información a enviar.

Por otra parte, POST soporta funciones avanzadas como el soporte para la entrada binaria de varias partes, mientras se suben archivos al servidor.

Sin embargo, debido a que las variables no se muestran en la URL, no es posible marcar la página.

## Validación
```php
<!DOCTYPE HTML>  
<html>
<head>
</head>
<body>  

<?php
// define variables and set to empty values
$name = $email = $gender = $comment = $website = "";

if ($_SERVER["REQUEST_METHOD"] == "POST") {
  $name = test_input($_POST["name"]);
  $email = test_input($_POST["email"]);
  $website = test_input($_POST["website"]);
  $comment = test_input($_POST["comment"]);
  $gender = test_input($_POST["gender"]);
}

function test_input($data) {
  $data = trim($data);
  $data = stripslashes($data);
  $data = htmlspecialchars($data);
  return $data;
}
?>

<h2>PHP Form Validation Example</h2>
<form method="post" action="<?php echo htmlspecialchars($_SERVER["PHP_SELF"]);?>">  
  Name: <input type="text" name="name">
  <br><br>
  E-mail: <input type="text" name="email">
  <br><br>
  Website: <input type="text" name="website">
  <br><br>
  Comment: <textarea name="comment" rows="5" cols="40"></textarea>
  <br><br>
  Gender:
  <input type="radio" name="gender" value="female">Female
  <input type="radio" name="gender" value="male">Male
  <input type="radio" name="gender" value="other">Other
  <br><br>
  <input type="submit" name="submit" value="Submit">  
</form>

<?php
echo "<h2>Your Input:</h2>";
echo $name;
echo "<br>";
echo $email;
echo "<br>";
echo $website;
echo "<br>";
echo $comment;
echo "<br>";
echo $gender;
?>

</body>
</html>
```

> **¿Qué significa la variable**  `$\_SERVER["PHP_SELF"]` **?**

> `$\_SERVER["PHP_SELF"]` es una variable super global que devuelve el nombre de archivo del script que se está ejecutando.

Por lo tanto, `$\_SERVER["PHP_SELF"]` envía los datos del formulario a la misma página, en lugar de pasar a una página diferente. De esta manera, el usuario recibirá mensajes de error en la misma página que el formulario.

> **¿Qué hace la función** `htmlspecialchars()`**?**

> La función `htmlspecialchars()` convierte los caracteres especiales a entidades HTML. Esto significa que va a reemplazar caracteres HTML, como '<' y '>' a `&lt;` y `&gt;`. Esto evita que los atacantes exploten el código mediante la inyección de código HTML o Javascript (Cross-site scripting ataques, XSS) en formas.

### Ejercicio

Analizar el siguiente script.
```php
<!DOCTYPE HTML>  
<html>
<head>
<style>
.error {color: #FF0000;}
</style>
</head>
<body>  

<?php
// define variables and set to empty values
$nameErr = $emailErr = $genderErr = $websiteErr = "";
$name = $email = $gender = $comment = $website = "";

if ($_SERVER["REQUEST_METHOD"] == "POST") {
  if (empty($_POST["name"])) {
    $nameErr = "Name is required";
  } else {
    $name = test_input($_POST["name"]);
  }

  if (empty($_POST["email"])) {
    $emailErr = "Email is required";
  } else {
    $email = test_input($_POST["email"]);
  }

  if (empty($_POST["website"])) {
    $website = "";
  } else {
    $website = test_input($_POST["website"]);
  }

  if (empty($_POST["comment"])) {
    $comment = "";
  } else {
    $comment = test_input($_POST["comment"]);
  }

  if (empty($_POST["gender"])) {
    $genderErr = "Gender is required";
  } else {
    $gender = test_input($_POST["gender"]);
  }
}

function test_input($data) {
  $data = trim($data);
  $data = stripslashes($data);
  $data = htmlspecialchars($data);
  return $data;
}
?>

<h2>PHP Form Validation Example</h2>
<p><span class="error">* required field</span></p>
<form method="post" action="<?php echo htmlspecialchars($_SERVER["PHP_SELF"]);?>">  
  Name: <input type="text" name="name">
  <span class="error">* <?php echo $nameErr;?></span>
  <br><br>
  E-mail: <input type="text" name="email">
  <span class="error">* <?php echo $emailErr;?></span>
  <br><br>
  Website: <input type="text" name="website">
  <span class="error"><?php echo $websiteErr;?></span>
  <br><br>
  Comment: <textarea name="comment" rows="5" cols="40"></textarea>
  <br><br>
  Gender:
  <input type="radio" name="gender" value="female">Female
  <input type="radio" name="gender" value="male">Male
  <input type="radio" name="gender" value="other">Other
  <span class="error">* <?php echo $genderErr;?></span>
  <br><br>
  <input type="submit" name="submit" value="Submit">  
</form>

<?php
echo "<h2>Your Input:</h2>";
echo $name;
echo "<br>";
echo $email;
echo "<br>";
echo $website;
echo "<br>";
echo $comment;
echo "<br>";
echo $gender;
?>

</body>
</html>
```
### Ejercicio

Analizar el siguiente script.

```php
<!DOCTYPE HTML>  
<html>
<head>
<style>
.error {color: #FF0000;}
</style>
</head>
<body>  

<?php
// define variables and set to empty values
$nameErr = $emailErr = $genderErr = $websiteErr = "";
$name = $email = $gender = $comment = $website = "";

if ($_SERVER["REQUEST_METHOD"] == "POST") {
  if (empty($_POST["name"])) {
    $nameErr = "Name is required";
  } else {
    $name = test_input($_POST["name"]);
    // check if name only contains letters and whitespace
    if (!preg_match("/^[a-zA-Z ]*$/",$name)) {
      $nameErr = "Only letters and white space allowed";
    }
  }

  if (empty($_POST["email"])) {
    $emailErr = "Email is required";
  } else {
    $email = test_input($_POST["email"]);
    // check if e-mail address is well-formed
    if (!filter_var($email, FILTER_VALIDATE_EMAIL)) {
      $emailErr = "Invalid email format";
    }
  }

  if (empty($_POST["website"])) {
    $website = "";
  } else {
    $website = test_input($_POST["website"]);
    // check if URL address syntax is valid (this regular expression also allows dashes in the URL)
    if (!preg_match("/\b(?:(?:https?|ftp):\/\/|www\.)[-a-z0-9+&@#\/%?=~_|!:,.;]*[-a-z0-9+&@#\/%=~_|]/i",$website)) {
      $websiteErr = "Invalid URL";
    }
  }

  if (empty($_POST["comment"])) {
    $comment = "";
  } else {
    $comment = test_input($_POST["comment"]);
  }

  if (empty($_POST["gender"])) {
    $genderErr = "Gender is required";
  } else {
    $gender = test_input($_POST["gender"]);
  }
}

function test_input($data) {
  $data = trim($data);
  $data = stripslashes($data);
  $data = htmlspecialchars($data);
  return $data;
}
?>

<h2>PHP Form Validation Example</h2>
<p><span class="error">* required field</span></p>
<form method="post" action="<?php echo htmlspecialchars($_SERVER["PHP_SELF"]);?>">  
  Name: <input type="text" name="name" value="<?php echo $name;?>">
  <span class="error">* <?php echo $nameErr;?></span>
  <br><br>
  E-mail: <input type="text" name="email" value="<?php echo $email;?>">
  <span class="error">* <?php echo $emailErr;?></span>
  <br><br>
  Website: <input type="text" name="website" value="<?php echo $website;?>">
  <span class="error"><?php echo $websiteErr;?></span>
  <br><br>
  Comment: <textarea name="comment" rows="5" cols="40"><?php echo $comment;?></textarea>
  <br><br>
  Gender:
  <input type="radio" name="gender" <?php if (isset($gender) && $gender=="female") echo "checked";?> value="female">Female
  <input type="radio" name="gender" <?php if (isset($gender) && $gender=="male") echo "checked";?> value="male">Male
  <input type="radio" name="gender" <?php if (isset($gender) && $gender=="other") echo "checked";?> value="other">Other  
  <span class="error">* <?php echo $genderErr;?></span>
  <br><br>
  <input type="submit" name="submit" value="Submit">  
</form>

<?php
echo "<h2>Your Input:</h2>";
echo $name;
echo "<br>";
echo $email;
echo "<br>";
echo $website;
echo "<br>";
echo $comment;
echo "<br>";
echo $gender;
?>

</body>
</html>
```
# Conexión a una Base de datos

Con PHP se puede conectar y manipular una bases de datos. MySQL es el sistema de base de datos más popular utilizado con PHP.

### ¿Qué es MySQL?
* MySQL es un sistema de base de datos utilizada en la web
* MySQL es un sistema de base de datos que se ejecuta en un servidor
* MySQL es ideal tanto para aplicaciones pequeñas y grandes
* MySQL es muy rápido, fiable y fácil de usar
* MySQL utiliza el estándar SQL
* MySQL se compila en una serie de plataformas
* MySQL se puede descargar y utilizar gratis
* MySQL se desarrolla, distribuye y es apoyado por Oracle Corporation

Los datos de una base de datos MySQL se almacenan en tablas. Una tabla es una colección de datos relacionados, y consiste en columnas y filas. Las bases de datos son útiles para almacenar información de forma categórica. Una empresa puede tener una base de datos con las siguientes tablas:

* Empleados
* Productos
* Clientes
* Pedidos

## Conectarse a MySQL con PDO

```php
<?php
$servername = "localhost";
$username = "username";
$password = "password";

try {
    $conn = new PDO("mysql:host=$servername;dbname=myDB", $username, $password);
    // set the PDO error mode to exception
    $conn->setAttribute(PDO::ATTR_ERRMODE, PDO::ERRMODE_EXCEPTION);
    echo "Connected successfully"; 
    }
catch(PDOException $e)
    {
    echo "Connection failed: " . $e->getMessage();
    }
?>
```

### Cerrar la conexión
```php
$conn = null;
```
## Crear una Base de Datos
```php
<?php
$servername = "localhost";
$username = "username";
$password = "password";

try {
    $conn = new PDO("mysql:host=$servername", $username, $password);
    // set the PDO error mode to exception
    $conn->setAttribute(PDO::ATTR_ERRMODE, PDO::ERRMODE_EXCEPTION);
    $sql = "CREATE DATABASE myDBPDO";
    // use exec() because no results are returned
    $conn->exec($sql);
    echo "Database created successfully<br>";
    }
catch(PDOException $e)
    {
    echo $sql . "<br>" . $e->getMessage();
    }

$conn = null;
?>
```
## Crear una Tabla en la Base de Datos
```php
<?php
$servername = "localhost";
$username = "username";
$password = "password";
$dbname = "myDBPDO";

try {
    $conn = new PDO("mysql:host=$servername;dbname=$dbname", $username, $password);
    // set the PDO error mode to exception
    $conn->setAttribute(PDO::ATTR_ERRMODE, PDO::ERRMODE_EXCEPTION);

    // sql to create table
    $sql = "CREATE TABLE MyGuests (
    id INT(6) UNSIGNED AUTO_INCREMENT PRIMARY KEY, 
    firstname VARCHAR(30) NOT NULL,
    lastname VARCHAR(30) NOT NULL,
    email VARCHAR(50),
    reg_date TIMESTAMP
    )";

    // use exec() because no results are returned
    $conn->exec($sql);
    echo "Table MyGuests created successfully";
    }
catch(PDOException $e)
    {
    echo $sql . "<br>" . $e->getMessage();
    }

$conn = null;
?>
```
## Insertar datos en una Tabla en una Base de Datos
```php
<?php
$servername = "localhost";
$username = "username";
$password = "password";
$dbname = "myDBPDO";

try {
    $conn = new PDO("mysql:host=$servername;dbname=$dbname", $username, $password);
    // set the PDO error mode to exception
    $conn->setAttribute(PDO::ATTR_ERRMODE, PDO::ERRMODE_EXCEPTION);
    $sql = "INSERT INTO MyGuests (firstname, lastname, email)
    VALUES ('John', 'Doe', 'john@example.com')";
    // use exec() because no results are returned
    $conn->exec($sql);
    echo "New record created successfully";
    }
catch(PDOException $e)
    {
    echo $sql . "<br>" . $e->getMessage();
    }

$conn = null;
?>
```
## Obtener ID del último registro insertado

Si realizamos un INSERT o UPDATE en una tabla con un campo AUTO_INCREMENT, podemos obtener el ID del último registro insertado / modificada inmediatamente.
```php
<?php
$servername = "localhost";
$username = "username";
$password = "password";
$dbname = "myDBPDO";

try {
    $conn = new PDO("mysql:host=$servername;dbname=$dbname", $username, $password);
    // set the PDO error mode to exception
    $conn->setAttribute(PDO::ATTR_ERRMODE, PDO::ERRMODE_EXCEPTION);
    $sql = "INSERT INTO MyGuests (firstname, lastname, email)
    VALUES ('John', 'Doe', 'john@example.com')";
    // use exec() because no results are returned
    $conn->exec($sql);
    $last_id = $conn->lastInsertId();
    echo "New record created successfully. Last inserted ID is: " . $last_id;
    }
catch(PDOException $e)
    {
    echo $sql . "<br>" . $e->getMessage();
    }

$conn = null;
?>
```
## Seleccionar (obtener) datos de una base de datos

El ejemplo siguiente utiliza declaraciones preparadas. Se selecciona el ID, nombre y apellidos columnas de la tabla MyGuests y lo muestra en una tabla HTML
```php
<?php
echo "<table style='border: solid 1px black;'>";
echo "<tr><th>Id</th><th>Firstname</th><th>Lastname</th></tr>";

class TableRows extends RecursiveIteratorIterator { 
    function __construct($it) { 
        parent::__construct($it, self::LEAVES_ONLY); 
    }

    function current() {
        return "<td style='width:150px;border:1px solid black;'>" . parent::current(). "</td>";
    }

    function beginChildren() { 
        echo "<tr>"; 
    } 

    function endChildren() { 
        echo "</tr>" . "\n";
    } 
} 

$servername = "localhost";
$username = "username";
$password = "password";
$dbname = "myDBPDO";

try {
    $conn = new PDO("mysql:host=$servername;dbname=$dbname", $username, $password);
    $conn->setAttribute(PDO::ATTR_ERRMODE, PDO::ERRMODE_EXCEPTION);
    $stmt = $conn->prepare("SELECT id, firstname, lastname FROM MyGuests"); 
    $stmt->execute();

    // set the resulting array to associative
    $result = $stmt->setFetchMode(PDO::FETCH_ASSOC); 
    foreach(new TableRows(new RecursiveArrayIterator($stmt->fetchAll())) as $k=>$v) { 
        echo $v;
    }
}
catch(PDOException $e) {
    echo "Error: " . $e->getMessage();
}
$conn = null;
echo "</table>";
?>
```
## Eliminar datos de una tabla
```php
<?php
$servername = "localhost";
$username = "username";
$password = "password";
$dbname = "myDBPDO";

try {
    $conn = new PDO("mysql:host=$servername;dbname=$dbname", $username, $password);
    // set the PDO error mode to exception
    $conn->setAttribute(PDO::ATTR_ERRMODE, PDO::ERRMODE_EXCEPTION);

    // sql to delete a record
    $sql = "DELETE FROM MyGuests WHERE id=3";

    // use exec() because no results are returned
    $conn->exec($sql);
    echo "Record deleted successfully";
    }
catch(PDOException $e)
    {
    echo $sql . "<br>" . $e->getMessage();
    }

$conn = null;
?>
```
## Actualizar datos en una tabla
```phpphp
<?php
$servername = "localhost";
$username = "username";
$password = "password";
$dbname = "myDBPDO";

try {
    $conn = new PDO("mysql:host=$servername;dbname=$dbname", $username, $password);
    // set the PDO error mode to exception
    $conn->setAttribute(PDO::ATTR_ERRMODE, PDO::ERRMODE_EXCEPTION);

    $sql = "UPDATE MyGuests SET lastname='Doe' WHERE id=2";

    // Prepare statement
    $stmt = $conn->prepare($sql);

    // execute the query
    $stmt->execute();

    // echo a message to say the UPDATE succeeded
    echo $stmt->rowCount() . " records UPDATED successfully";
    }
catch(PDOException $e)
    {
    echo $sql . "<br>" . $e->getMessage();
    }

$conn = null;
?>
```
