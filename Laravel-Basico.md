# Laravel Básico

> Basado en [Curso de Laravel 5.5 desde cero](https://styde.net/laravel-5/) por Duilio Palacios

1. [Creación de un Proyecto](#creacion-de-un-proyecto)
2. [Rutas](#rutas)
3. [Controladores](#controladores)
4. [Vistas](#vistas)
5. [Plantillas](#plantillas)

## Creación de un Proyecto

```bash
composer create-project laravel/laravel nombre-proyecto "5.5.*"
```

Laravel utiliza el patrón de diseño **Front Controller**, que consiste en que un solo componente de la aplicación es el responsable de manejar de todas las peticiones HTTP que ésta recibe. Es decir, hay un solo punto de acceso para todas las peticiones.

En Laravel esta función la cumple el archivo `index.php` que se encuentra en el directorio `public`. junto con el archivo `.htaccess`. Pues que -cuando usas el servidor web Apache- este último archivo se encarga de redirigir todas las peticiones a index.php

El directorio `public` contiene además, las imágenes, archivos CSS y de Javascript que será públicos para los usuarios y visitantes de la aplicación, el resto de archivos donde se encuentra la lógica de la aplicación es inaccesible para ellos, es decir, son privados.

## Rutas

El sistema de Rutas de Laravel es bastante intuitivo y fácil de manejar, pero a la vez muy potente, con éste podemos crear todo tipo de rutas en la aplicación: sencillas o complejas.

Las rutas son una capa muy importante en Laravel, es por ello que el Framework destina un directorio en la carpeta raíz, llamado routes, para ubicar todas las rutas de la aplicación.  Por defecto, tiene 2 archivos de rutas web.php y api.php. Como sus nombres lo expresan en web.php se definen las rutas para la web y en api.php las rutas para crear APIs para la aplicación.

### Creación

Podemos definir rutas de varias maneras, aquí se hará mediante una función anónima, que sigue el siguiente formato:


```php
Route::get('/esta-es-la-url', function () {
    return 'Hola mundo';
});
```
Se escribe la clase Route que llama al método relacionado con el verbo HTTP, en este caso, get que acepta dos parámetros: el primero es la URL que se llamará desde el navegador y el segundo es una función anónima que devuelve lo que queremos mostrar.

### Rutas con parámetros
También con el sistema de rutas de Laravel puedes crear rutas más complejas que necesiten de parámetros dinámicos.  Se pueden definir de la siguiente forma:

```php
Route::get('/usuarios/detalles/{id}', function ($id) {
    return "Detalles del usuario: {$id}";
});
```

En este caso Laravel se encarga de capturar el segmento de la ruta que es dinámico (lo identifica porque está encerrado entre llaves). Por tanto, en la URL pasamos la identificación del parámetro encerrado entre llaves y en la función anónima lo pasamos como argumento para que pueda ser accedido y usado dentro de dicha función.

Se pueden usar tantos parámetros como sean necesarios, solo es importante que estén encerrados entre llaves {} y los nombres pueden ser alfanuméricos pero no está permitido usar el guión - pero sí el subrayado \_. Además, importa el orden de los parámetros pasados a la función anónima, pero no los nombres que se les de. Por ejemplo:

```php
Route::get('posts/{post_id}/comments/{comment_id}', function ($postId, $commentId) {
    return "Este el comentario {$commentId} del post {$postId}";
});
```

### Precedencia y Restricciones en las rutas

Cuando un usuario hace una petición HTTP, Laravel busca en los archivos de rutas una definición que coincida con el patrón de la URL según el método HTTP usado y en la primera coincidencia le muestra el resultado al usuario. Por tanto **el orden de precedencia de las definiciones de rutas es muy importante**.

Para solucionar los posibles conflictos con el parecido en la URL de distintas rutas hay dos maneras:

* Usando el método `where` para agregar condiciones de expresiones regulares a la ruta. 
* Ordenando las rutas de tal manera que las más específicas estén al principio y las más generales al final del archivo de rutas.

### Rutas con parámetros opcionales

Cuando el uso de un parámetro no es obligatorio, podemos usar el carácter ? después del nombre del parámetro para indicar que es opcional.  Sin embargo, debe añadirse un valor por defecto al parámetro cuando lo colocamos en la función, por ejemplo:
```php
Route::get('saludo/{name}/{nickname?}', function ($name, $nickname = null) {
    if ($nickname) {
        return "Bienvenido {$name}, tu apodo es {$nickname}";
    } else {
        return "Bienvenido {$name}, no tienes apodo";
    }
});
```

## Controladores
Los controladores son un mecanismo que nos permite agrupar la lógica de peticiones HTTP relacionadas y de esta forma organizar mejor nuestro código.

### Creación de un controlador
Generamos un nuevo controlador con el comando de Artisan `make:controller` pasándole el nombre que queremos darle. En el ejemplo el nombre es `UserController`:
```bash
php artisan make:controller UserController
```
Hecho esto, en el directorio app/Http/Controllers tendremos nuestro controlador UserController.

### Métodos en el controlador
Un controlador no es más que un archivo .php con una clase que extiende de la clase `App\Http\Controllers\Controller`

Dentro de esta clase (en nuestro caso `UserController`) agregamos nuestros métodos públicos (llamados acciones), que después podemos enlazar a una ruta:
```php
public function index()
{
    return 'Usuarios';
}
```

### Enlazar una ruta a un controlador

Para enlazar una ruta a un controlador pasamos como argumento el nombre del controlador y del método que queremos enlazar, separados por un @. En este caso queremos enlazar la ruta /usuarios al método index del controlador UserController:
```php
Route::get('/usuarios', 'UserController@index');
```

### Controlador de un solo método
Si quieres tener un controlador que solo tenga una acción, puedes hacerlo llamando al método `__invoke`, por ejemplo:

```php
public function __invoke($name, $nickname = null)
{
    // ...
}
```

## Vistas

Laravel también nos permite separar la lógica de presentación (es decir cómo vamos a “presentar” el contenido al usuario) de la lógica de nuestra aplicación (por ejemplo cómo vamos a obtener el contenido de la base de datos, validar datos de la petición, etc.) a través de la capa de “vistas”.

### Crear una vista
Las vistas generalmente se encuentran en el directorio `/resources/views` de la carpeta principal de nuestro proyecto. Crear una vista con Laravel es muy sencillo, simplemente necesitamos crear un archivo `.php` (o `.blade.php`) en el directorio  `/views`. Dentro de este archivo escribimos el HTML de la vista.

### Retornar una vista
Para retornar una vista retornamos el llamado a la función helper `view` pasando como argumento el nombre de la vista. El nombre del archivo es relativo a la carpeta `resources/views` y no es necesario indicar la extensión del archivo:
```php
public function index()
{
    return view('users');
}
```

### Pasar datos a la vista
Podemos pasar datos a la vista mediante un arreglo asociativo, donde las llaves son el nombre de las variables que queremos pasar a la vista y el valor son los datos que queremos asociar:
```php
$users = [
    'Joel',
    'Ellie',
    'Tess',
    //...
];

return view('users', [
    'users' => $users
]);
```
También podemos usar el método `with` encadenándolo al llamado a la función `view` para pasar datos a la vista en formato de array asociativo:
```php
return view('users')->with([
    'users' => $users
]);
```

Con `with` también podemos pasar las variables de forma individual:
```php
return view('users')
    ->with('users', $users)
    ->with('title', 'Listado de usuarios');
```

Si los datos que queremos pasar a la vista se encuentran dentro de variables locales podemos utilizar la función `compact`,  la cual acepta como argumentos los nombres de las variables y las convierte en un array asociativo:

```php
$users = [
    ...
];

$title = 'Listado de usuarios';

return view('users', compact('users', 'title'));
```

#### Escapar código HTML
Laravel nos ofrece un helper llamado e que nos permite escapar HTML que podría ser insertado por los usuarios de nuestra aplicación, de manera de prevenir posibles ataques XSS:
```php
<li><?php echo e($user) ?></li>
```

## Plantillas

Blade, el sistema de plantillas de Laravel, provee de muchas características que deberíamos tener en un lenguaje de plantillas, como por ejemplo la capacidad de escapar los datos de forma automática.

> Para utilizar el sistema de plantillas de Laravel debemos renombrar nuestras vistas para que tengan la extensión `.blade.php`

### Imprimir variables
Si queremos imprimir una variable, podemos hacerlo utilizando la sintaxis de dobles llaves `{{ }}`
```php
<li>{{ $user }}</li>
```

### Ciclos y estructuras
Si queremos utilizar ciclos y estructuras condicionales, podemos utilizar directivas. Las directivas de Blade van precedidas por un arroba (`@`) y luego el nombre de la directiva:
```php
@foreach ($users as $user)
    <li>{{ $user }}</li>
@endforeach
```

```php
@if (! empty($users))
    ...
@elseif ($users < 3)
    <p>Hay menos de 3 usuarios registrados.</p>
@else
    <p>No hay usuarios registrados.</p>
@endif
```

Blade también tiene la directiva `@unless`, que funciona como un condicional inverso:
```php
@unless (empty($users))
    <ul>
        @foreach ($users as $user)
            <li>{{ $user }}</li>
        @endforeach
    </ul>
@else
    <p>No hay usuarios registrados.</p>
@endunless
```

Además de `@foreach`, también podemos utilizar `@for`:
```php
@for ($i = 0; $i < 10; $i++)
    El valor actual es {{ $i }}
@endfor
```
Con la directiva `@forelse` podemos asignar una opción por defecto a un ciclo foreach sin utilizar bloques anidados:
```php
@forelse ($users as $user)
    <li>{{ $user }}</li>
@empty
    <li>No hay usuarios registrados.</li>
@endforelse
```

> Cuando utilizamos la sintaxis de dobles llaves Blade nos protege automáticamente de ataques XSS.

### Vistas en caché
Laravel compila y guarda en caché nuestras vistas, por lo que usar el motor de plantillas Blade no afecta el rendimiento de nuestra aplicación. Puedes ver estas vistas compiladas en el directorio `/storage/framework/views`.

Utilizando el comando `view:clear` podemos eliminar desde la terminal la vistas en caché.

### Layouts

A medida que un proyecto crece las plantillas se vuelven más complejas y es inevitable encontrarse con que estamos repitiendo etiquetas y estructuras que podríamos compartir entre multiples vistas. 

> Cuando trabajas con Laravel puedes utilizar Bootstrap, Materialize, Bulma o cualquier framework de CSS o diseño personalizado que quieras.

#### Directiva `@include`

Blade incluye una directiva llamada @include. Para usarla solamente tenemos que pasarle el nombre del archivo que queremos incluir:

```php
@include('header')
    <h1>{{ $title }}</h1>
    ...
@include('footer')
```

> Se pueden usar múltiples directivas `@include` dentro de una misma plantilla de Blade.

#### Helper `asset()`

El helper asset nos dará la ruta absoluta al archivo indicado:


```php
<link href="{{ asset('css/style.css') }}" rel="stylesheet">
```

Utilizando este helper podemos evitar que la ruta del archivo cambie dependiendo de la URL.

#### Layout principal

En lugar de separar nuestra plantilla en diferentes archivos, podemos crear una sola plantilla que tendrá toda la estructura de nuestro diseño. Podemos llamar a esta plantilla `layout.blade.php`, por ejemplo, y colocar todo el código de nuestro diseño allí.

Utilizando la directiva `@yield` dentro de esta plantilla podemos indicar secciones (pasando como argumento el nombre de la sección) y luego en plantillas individuales podemos colocar el contenido de dichas secciones:
```php
<main role="main" class="container">
    @yield('content')
</main>
```
Puedes agregar tantas directivas `@yield` como quieras a tu layout.

#### Extender de una plantilla
En cada una de nuestras plantillas individuales en lugar de incluir el header o footer le indicamos a Laravel que la vista debe extender de `layout.blade.php`. No es necesario colocar la extensión del archivo. Tampoco es necesario colocar la ruta completa, ya que Laravel por defecto buscará el archivo dentro del directorio `resources/views`:
```php
@extends('layout')
```
Hecho esto, debemos definir las secciones. Para ello utilizamos la directiva `@section`, pasando como argumento el nombre de la sección:
```php
@section('title') Usuario {{ $id }} @endsection

@section('content')
    <!-- Contenido de la sección -->
@endsection
```
> La directiva `@section` define una sección de contenido, mientras que la directiva `@yield` es usada para mostrar el contenido de una sección específica.

Dado que el titulo es una sola línea, podemos pasar el contenido como el segundo argumento de @section:
```php
@section('title', "Usuario {$id}")
```
El código que se encuentra entre comillas es PHP y no Blade, por lo que en lugar de utilizar la sintaxis de dobles llaves `{{ $id }}`utilizaremos `{$id}` o simplemente `$id`.



