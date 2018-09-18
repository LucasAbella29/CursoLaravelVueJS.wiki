# Bases de Datos con Laravel

1. [Migraciones](#migraciones)
2. [Modificar tablas con migraciones](#modificar-tablas-con-migraciones)
3. [Crear y asociar tablas](#crear-y-asociar-tablas)
4. [Seeders](#seeders)
5. [SQL](#sql)
6. [Manejo de Atributos](#manejo-de-atributos)
7. [Relaciones con Eloquent](#relaciones-con-eloquent)
8. [Model Factories](#model-factories)


## Migraciones

Las bases de datos son uno de los aspectos más importantes de un proyecto. Sin embargo el proceso de tener que diseñar, crear y llevar el control de la misma puede resultar bastante tedioso. Afortunadamente Laravel nos proporciona un mecanismo llamado Migraciones con el cual podremos diseñar la estructura de nuestra base de datos y mantener su historial de cambios a lo largo del desarrollo del proyecto.

### ¿Qué son las migraciones

Las migraciones son un mecanismo proporcionado por Laravel con el que podemos tener una especie de control de versiones sobre los cambios en la estructura de nuestra base de datos. Con las migraciones podemos diseñar esta estructura utilizando PHP y programación orientada a objetos, sin necesidad de escribir código SQL.

Las migraciones son agnósticas al motor de base de datos que tu proyecto use. Al crear un esquema, las migraciones crearán las tablas para el motor de base de datos que tengamos configurado, pero estas mismas migraciones las podemos usar con otros motores de bases de datos diferentes. Es decir, podemos usar el mismo esquema en múltiples motores de bases de datos (siempre que el motor sea soportado por Laravel).

Por defecto las migraciones se encuentran en el directorio `database/migrations`. Cada migración es un archivo `.php` que incluye en el nombre del archivo la fecha y la hora en que fue creada la migración (en formato timestamp) y el nombre de la migración.

> Los motores de base de datos soportados por defecto son MySQL, PostgreSQL, SQLite y SQL Server. Además hay componentes de terceros que soportan otros tipos.

### Migraciones por defecto

Al crear un nuevo proyecto, Laravel incluye por defecto dos migraciones:

* `2014_10_12_000000_create_users_table.php`
* `2014_10_12_100000_create_password_resets_table.php`

Una migración no es más que una clase de PHP que extiende de la clase Migration. El nombre de la clase corresponde al nombre del archivo, en el caso de 2014_10_12_000000_create_users_table.php, encontramos, pero con formato “studly case” (la primera letra de cada palabra en mayúscula, comenzando con mayúscula) en lugar de separado por guiones.

### Métodos de una migración

Dentro de la clase de la migración encontramos dos métodos, `up()` y `down()`:
```php
class CreateUsersTable extends Migration
{
    public function up()
    {
        // ... 
    }

    public function down()
    {
        // ...
    }
}
```
En el método `up()` vamos a especificar qué queremos que haga nuestra migración. Por decirlo de alguna forma, en qué manera queremos que “evolucione” nuestra base de datos cuando se ejecute dicha migración. Típicamente agregaremos tablas a la base de datos, pero también podemos agregar columnas a una tabla ya existente, o incluso podemos generar una migración para eliminar una tabla o columna que ya no necesitemos.

Para crear una tabla llamamos al método `create` del Facade `Schema`, pasando como primer argumento el nombre de la tabla que queremos crear (en este caso `users`) y como segundo argumento una función anónima que recibe como argumento un objeto de la clase `Blueprint`. Con los métodos que nos provee este objeto diseñaremos la estructura de la tabla:

```php
public function up()
{
    Schema::create('users', function (Blueprint $table) {
        $table->increments('id');
        $table->string('name');
        $table->string('email')->unique();
        $table->string('password');
        $table->rememberToken();
        $table->timestamps();
    });
}
```

>Es una buena practica que el nombre del archivo de la migración coincida con lo que estamos haciendo dentro de la clase.

El método `down()` nos permite revertir o “devolver” la operación realizada en el método `up()`. En el caso de `CreateUsersTable`, `down()` nos permitirá eliminar la tabla `users` (utlizando el método `dropIfExists` del Facade `Schema`):

```php
public function down()
{
    Schema::dropIfExists('users');
}
```

### Constructor de Esquemas (Schema Builder)

La clase `Blueprint` nos permite construir nuestras tablas con una interfaz orientada a objetos, a través de diferentes métodos, por ejemplo:

* `$table->string('nombre_de_la_columna')` permite crear una columna de tipo `VARCHAR` (cadena de texto).
* `$table->integer('nombre_de_la_columna')` permite crear una columna de tipo `INTEGER` (entero).

Podemos encadenar métodos para especificar características adicionales, por ejemplo:

* `$table->integer('nombre_de_la_columna')->unsigned()->default(0);` crea una columna de tipo entero sin signo y cuyo valor por defecto será 0.

> Los métodos disponibles para crear columnas en la documentación oficial de [Laravel](https://laravel.com/docs/5.5/migrations).

### Métodos Helpers

Una de las tantas ventajas de usar el constructor de esquemas de Laravel, es que este incluye métodos helpers que facilitan tareas comunes y evitan la necesidad de duplicar código, por ejemplo el método: `$table->timestamps();` agregará 2 columnas: `created_at` y `updated_at` de tipo timestamp (marca de tiempo) a la tabla en cuestión. Estas columnas son bastante típicas para almacenar el momento en que un registro fue creado o actualizado.

> En programación un Helper no es más que una función de apoyo que permite resolver tareas genéricas / comunes.

### Configurar la base de datos

La configuración de la base de datos la hacemos en el archivo `.env` que está dentro del directorio principal de nuestro proyecto:
```php
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=curso_styde
DB_USERNAME=root
DB_PASSWORD=root
```
En `DB_DATABASE` colocamos el nombre de nuestra base de datos, en `DB_USERNAME` el usuario de la base de datos y en `DB_PASSWORD` la contraseña de la base de datos.

### Ejecutar las migraciones

Con el comando de Artisan `migrate` podemos ejecutar todas las migraciones.

Al hacer esto Laravel automáticamente creará nuestras tablas en la base de datos. Al ejecutar nuestras migraciones por primera vez, Laravel creará una tabla llamada `migrations` donde va a guardar la información de las migraciones que han sido ejecutadas.

### Facades

Anteriormente, se mencionó que `Schema` y `Route` son Facades. En Laravel los Facades son una manera de acceder a las clases internas del framework con una interfaz estática y fácil de usar. Pero esto no quiere decir que Laravel esté conformado sólo de clases estáticas, al contrario, Laravel utiliza muy buenas prácticas de la programación orientada a objetos como la inyección de dependencias, mientras que además incluye Facades y funciones helpers para que sea sencillo interactuar con las clases del framework.

## Modificar tablas con migraciones

Aquí veremos cómo modificar tablas ya existentes a través del sistema de migraciones de Laravel de dos formas: modificando una migración ya existente o creando una migración nueva. Para lograr esto utilizaremos varios comandos de Artisan como `migrate:refresh`, `migrate:reset` y `migrate:rollback` y por supuesto crearemos la nueva migración con el comando `make:migration`.

### Modificar una tabla

Para agregar una columna a una tabla, modificamos la migración ya existente. En el ejemplo añadimos un campo profession con un límite de 100 caracteres a la tabla users:
```php
<?php
//...
Schema::create('users', function (Blueprint $table) {
    $table->increments('id');
    $table->string('name');
    $table->string('email')->unique();  
    $table->string('profession', 100)->nullable(); // Agregamos una nueva columna
    $table->string('password');
    $table->rememberToken();
    $table->timestamps();
});
```

> Encadenando `nullable()` indicamos que la columna puede contener valores nulos, es decir que su valor es opcional.

### Comando reset

El comando de Artisan `migrate:reset` va a hacer un retroceso (roll back) de las migraciones ejecutadas previamente.

### Comando `migrate:refresh`

El comando `migrate:refresh` primero va a ejecutar un reset de todas las migraciones (llamando al método `down()`) y luego volverá a ejecutar las migraciones (llamando al método `up()`).

### Modificar migraciones

Al realizar una modificación en la migración original tenemos el problema de que los comandos reset y refresh eliminaran el contenido de las tablas en la base de datos. Para evitar esto podemos (utilizando el comando `make:migration`) crear una nueva migración y agregar desde ahí las modificaciones que necesitamos:

```bash
php artisan make:migration add_profession_to_users
```

> Es una buena practica que el nombre de la migración sea descriptivo y haga referencia a lo que vamos a hacer. En este caso `add_profession_to_users` indica que queremos agregar el campo `profession` a la tabla `users`.

Dentro del método `up()` de la migración en lugar de usar el método `create` del facade `Schema` utilizaremos `table` y pasaremos como primer argumento el nombre de la tabla que queremos modificar:

```php
<?php
//...
Schema::table('users', function (Blueprint $table) {
    $table->string('profession', 50)->nullable();
});
```
Dentro de la función indicamos el campo que queremos agregar.

En el método `down()` especificamos la acción inversa, en este caso eliminar la columna que agregamos en el método `up()`:
```php
<?php
//...
Schema::table('users', function (Blueprint $table) {
    $table->dropColumn('profession');
});
```

### Indicar la posición de una columna

Al modificar una migración utilizando `Schema::table` y agregar una columna, esta se va añadir al final de la tabla. Podemos lograr que la columna se cree en la posición que indiquemos utilizando el método `after`:
```php
<?php
//...
Schema::table('users', function (Blueprint $table) {
    $table->string('profession', 50)->nullable()->after('password');
});
```
En este caso indicamos que queremos agregar la columna `profession` después del campo `password`.

### Comando rollback

Utilizando el camando de Artisan `migrate:rollback` Laravel regresará el último lote de migraciones ejecutado.

## Crear y asociar tablas

Veremos cómo crear nuevas tablas y cómo crear asociaciones entre una tabla y otra utilizando claves foráneas. 

### Convenciones al ejecutar migraciones

Al generar una migración con el comando `php artisan make:migration` si utilizamos el siguiente formato para el nombre: `create_NOMBRE DE LA TABLA_table`, Laravel automáticamente generará el código requerido para crear dicha tabla
```bash
php artisan make:migration create_professions_table
```
Producirá el siguiente código boilerplate
```php
public function up()
{
    Schema::create('professions', function (Blueprint $table) {
        $table->increments('id');
        $table->timestamps();
    });
}
```

Ahora sólo tenemos que definir las columnas.

También podemos pasar la opción `--create` en caso de que no queramos usar la convención
```bash
php artisan make:migration new_professions_table --create=professions
```
A la opción create pasamos como valor el nombre de la tabla.

### Restricción de clave foránea

Podemos añadir una restricción de clave foranea a nuestro campo utilizando el método `foreign()`:
```php
Schema::create('users', function (Blueprint $table) {
    // ...
    $table->unsignedInteger('profession_id'); 
    $table->foreign('profession_id')->references('id')->on('professions');
    // ...
});
```
En este caso indicamos que el campo `profession_id` va a hacer referencia al campo `id` en la tabla `professions`.

Aquí es importante que el tipo del campo `profession_id` coincida con el campo `id` en la tabla `professions`. Es decir el campo `profession_id` debe ser definido como un entero positivo, para ello usamos el método:

`$table->unsignedInteger('nombre_del_campo_aqui');` o 

`$table->integer('nombre_del_campo')->unsigned();`

### Claves primarias

Cuando diseñamos una base de datos, suele ser importante tener un campo (o combinación de campos) que pueda identificar de manera única a cada fila. Así como tienes un número de pasaporte que es único, cada usuario o profesión va a tener un identificador (id) único. En esta base de datos usaremos identificadores de tipo auto-incremento, es decir la primera fila obtendrá el identificador 1, la segunda 2, y así sucesivamente. Estos identificadores serán generados por el motor de la base de datos.

### Claves Foráneas

Para asociar una tabla con otra, vamos a utilizar una clave foránea. Por ejemplo en la tabla de usuarios, utilizaremos el campo `profession_id`, cuyo valor va a ser un identificador (id) válido de uno de los registros de la tabla de profesiones. De esta manera asociaremos un registro (fila) la tabla usuarios con un registro (fila) de la tabla de profesiones. En este tipo de relaciones solemos decir que un Usuario pertenece a una Profesión. También podemos decir que una Profesión tiene muchos Usuarios. Puesto que pueden existir 100 usuarios que sean desarrolladores back-end o 50 usuarios que sean desarrolladores front-end, cada profesión va a tener asignada muchos usuarios. 

### ¿Crear migraciones o modificar las ya existentes?

Para evitar que el número de migraciones crezca sin control, puedes modificar las migraciones ya existentes. Ten en cuenta que esto suele ser posible en etapas tempranas del desarrollo donde la base de datos no existe en producción y todos los datos son de prueba (no importa destruir y reconstruir la base de datos cada vez). Si luego de 3 meses de lanzar tu proyecto debes agregar un campo a la tabla de usuarios, en este caso te recomendaría crear una migración nueva. Porque así no solo podrás modificar la tabla de usuarios (sin eliminarla y recrearla) sino que además mantendrás un historial de los cambios que se han producido en diferentes versiones de tu aplicación.

### Cambié una migración y ya nada funciona…

En casos donde ejecutar `php artisan migrate:refresh` y comandos similares, siempre produzca un error, puedes solucionarlo borrando todas las tablas de tu base de datos o ejecutando `php artisan migrate:fresh`.

> Ten en cuenta que ejecutar `php artisan migrate:fresh` va a eliminar todas las tablas. Hazlo solamente si no te importa perder los datos (porque solo son de prueba, etc).

## Seeders

### Generar un seeder

Para generar un seeder utilizamos el comando de Artisan `make:seeder` seguido del nombre del seeder:
```bash
php artisan make:seeder ProfessionSeeder
```

Al ejecutar este comando se generará un archivo `ProfessionSeeder.php` dentro del directorio `database/seeds`.

### Código del seeder

Dentro del método `run()` del archivo `ProfessionSeeder.php` escribimos el código de nuestro seeder:
```php
class ProfessionSeeder extends Seeder
{
    public function run()
    {
        DB::table('professions')->insert([
            'title' => 'Desarrollador back-end',
        ]);
    }
}
```
Para insertar datos, utilizaremos el constructor de consultas SQL de Laravel. Que incluye una interfaz fluida para construir y ejecutar consultas a la base de datos. Para ello llamaremos al método `table` del Facade `DB` pasando como argumento el nombre de la tabla con la que queremos interactuar. El método `insert` acepta un array asociativo que reprensentará las columnas y valores que queremos guardar en la tabla.

> Para utilizar el facade `DB::` debemos importar `\Illuminate\Support\Facades\DB` al principio del archivo:

```php
<?php

// (namespace opcional aqui)

use Illuminate\Support\Facades\DB;
```

### Registrar seeder

Los seeders son registrados en la clase DatabaseSeeder dentro de `database/seeds/DatabaseSeeder.php`. Dentro del método `run` llamamos al método `call` pasando como argumento el nombre de la clase de nuestro seeder
class DatabaseSeeder extends Seeder
```php
{
    public function run()
    {
        $this->call(ProfessionSeeder::class);
    }
}
```
En este caso `ProfessionSeeder::class` devolverá el nombre de la clase. En lugar de utilizar `::class` también podemos pasar el nombre de la clase como una cadena de texto `'ProfessionalSeeder'`.

### Eliminar registros

Es posible que antes de ejecutar un seeder necesitemos eliminar el contenido existente. Para realizar esto podemos utilizar el método `truncate`, que se encarga de vaciar la tabla:
```php
class ProfessionSeeder extends Seeder
{
    public function run()
    {
        DB::table('professions')->truncate();

        // ..
    }
}
```

### Ejecutar un seeder

Para ejecutar los seeders utilizamos el comando `db:seed` desde la terminal:
```bash
php artisan db:seed
```

En caso de que tengas múltiples seeders, puedes pasar la opción `--class` que te permite ejecutar solamente el seeder pasado como argumento:
```bash
php artisan db:seed --class=ProfessionSeeder
```

También puedes ejecutar el comando `migrate:fresh` o `migrate:refresh` junto con los seeders pasando la opción `--seed`:
```bash
php artisan migrate:fresh --seed
```

### Desactivar revisión de claves foráneas

Si una tabla tiene una referencia de clave foránea, necesitarás desactivar la revisión de claves foráneas utilizando un sentencia antes de vaciar dicha tabla (por ejemplo usando el método `truncate`).

Esto podemos lograrlo con la sentencia `SQL SET FOREIGN_KEY_CHECKS=[0|1]`. En Laravel podemos ejecutar dicha sentencia usando el método `DB::statement` de esta manera:
```php
class ProfessionSeeder extends Seeder
{
    public function run()
    {
        DB::statement('SET FOREIGN_KEY_CHECKS = 0;'); // Desactivamos la revisión de claves foráneas
        DB::table('professions')->truncate();
        DB::statement('SET FOREIGN_KEY_CHECKS = 1;'); // Reactivamos la revisión de claves foráneas

        // ..
    }
}
```
Utilizando la misma sentencia pero con el valor 1 reactivamos la revisión de claves foráneas luego de ejecutar nuestro seeder.

En caso de que quieras vaciar varias tablas a la vez, puedes utilizar el siguiente código dentro de la clase `DatabaseSeeder`:
```php
class DatabaseSeeder extends Seeder
{
    public function run()
    {
        $this->truncateTables([
            'nombre_de_la_tabla_aqui',
            'nombre_de_otra_tabla',
        ]);
  
        // Ejecutar los seeders:
        $this->call(ProfessionSeeder::class);
    }

    public function truncateTables(array $tables)
    {
        DB::statement('SET FOREIGN_KEY_CHECKS = 0;');

        foreach ($tables as $table) {
            DB::table($table)->truncate();
        }

        DB::statement('SET FOREIGN_KEY_CHECKS = 1;');
    }
}
```
Ahora podrás llamar al método `truncateTables` pasando un arreglo con los nombres de las tablas que quieras vaciar.

### Contraseñas dentro de un seeder

En caso de que quieras insertar usuarios de esta manera, recuerda encriptar las contraseñas utilizando el helper `bcrypt`:
```php
DB::table('users')->insert([
    // ..
    'password' => bcrypt('laravel')
]);
```

## Consultas SQL

### Método `insert`

Con el método `DB::insert` podemos escribir consultas SQL de forma manual para insertar contenido dentro de nuestra base de datos. Por ejemplo, el código del seeder `ProfessionSeeder.php` que utiliza el método `DB::table`
```php
DB::table('professions')->insert([
 'title' => 'Desarrollador back-end',
]);
```
Puede ser re-escrito utilizando el método DB::insert, directamente con código SQL:
```php
DB::insert('INSERT INTO professions (title) VALUES ("Desarrollador back-end")');
```
> Aunque `DB::insert` nos da el mismo resultado que `DB::table`, cuando realizamos consultas de este tipo y recibimos datos ingresados por un usuario debemos tener mucho cuidado, ya que nos exponemos a ataques de inyección de SQL.

### Inyección de SQL

Nuestro código es vulnerable a inyecciones de SQL cuando insertamos variables dentro de una solicitud de SQL. Por ejemplo, si tuvieras una consulta donde seleccionas una serie de artículos dependiendo de un autor:
```php
$sql = "SELECT * FROM articles WHERE id_author = $id";
```
Esta consulta trae todos los artículos escritos por un determinado autor. Sin embargo, dentro de esta consulta estamos insertando contenido de forma directa al colocar la variable `$id`.

Supongamos que se ingresan los artículos del autor desde una URL, pasando como argumento el `id` del autor (`?id=1` o `articulos/{id}`), en este caso retornaríamos todos los artículos escritos por el autor cuyo `id` sea igual a 1. Sin embargo, como nuestro código es vulnerable, un usuario malintencionado podría cambiar la URL por `?id=1 UNION SELECT password FROM users`. La consulta realmente se estaría realizando de esta forma:
```sql
SELECT * FROM articles WHERE id_author = 1 UNION SELECT password FROM users;
```
Esta consulta selecciona todos los artículos y luego selecciona todas las contraseñas almacenadas en la tabla users.

> Al almacenar contraseñas en una base de datos asegurate de siempre encriptarlas.

### Parametros dinámicos

Para evitar ataques de inyección de SQL podemos utilizar parámetros dinámicos. Laravel utiliza internamente el componente PDO de PHP y debido a esto podemos colocar marcadores en nuestra consulta. Laravel nos permite pasar sus valores en un array como segundo argumento del método:
```php
DB::insert('INSERT INTO professions (title) VALUES (?)', ['Desarrollador back-end']);
```
Otra forma de pasar los parametros es usando como marcador un parametro de sustitución con nombre y como segundo argumento pasamos un array asociativo de los respectivos parámetros con sus valores:
```php
DB::insert('INSERT INTO professions (title) VALUES (:title)', ['title' => 'Desarrollador back-end']);
```
Al hacer esto estaremos protegidos de ataques de inyección de SQL puesto que los parámetros dinámicos serán escapados de forma automática y segura.

###Método select

Utilizando el método `DB::select` podemos construir una consulta `SELECT` de SQL de forma manual:
```php
DB::select('SELECT id FROM professions WHERE title = ?', ['Desarrollador back-end']);
```

Por otro lado, utilizando el constructor de consultas podemos realizar una consulta SQL de tipo SELECT, de la siguiente forma:
```php
$professions = DB::table('professions')->select('id')->take(1)->get();
```
El resultado de esta consulta es un objeto de la clase `Illuminate\Support\Collection` que encapsula el array de datos y esto nos trae algunas ventajas extras: una interfaz orientada a objetos con la cual trabajar y muchas funciones extras. Por ejemplo, podemos utilizar el método `first` para obtener el primer resultado de la consulta (en el caso de este ejemplo, la primera profesión):
```php
$professions->first(); // en vez de $professions[0]
```

### Consultas con condicionales (WHERE)

El constructor de consultas también nos permite realizar consultas condicionales utilizando where:
```php
$profession = DB::table('professions')->select('id')->where('title', '=', 'Desarrollador back-end')->first();
```
El operador `=` dentro del método `where` es opcional. Pasando el nombre de la columna junto con el valor, Laravel asumirá que quieres usar el operador de comparación de igualdad (=):
```php
where('title', 'Desarrollador back-end')
```
El método `where` también acepta un array asociativo, donde indicamos el nombre de la columna y el valor que esperamos encontrar:
```php
where(['title' => 'Desarrollador back-end'])
```

### Métodos dinámicos

También podemos utilizar métodos dinámicos:
```php
$profession = DB::table('professions')->whereTitle('Desarrollador back-end')->first();
```

En este caso `whereTitle` es lo equivalente a escribir `where('title', '=', 'Desarrollador back-end')`.

### Omitir el método `select` de `DB::table`

Omitiendo el método `select` al utilizar `DB::table` podemos retornar todas las columnas:
```php
$profession = DB::table('professions')->where('title', '=', 'Desarrollador back-end')->first();
```

## ORM Eloquent

Para trabajar con bases de datos en Laravel no necesitamos escribir SQL de forma manual, ni siquiera utilizar el constructor de consultas. Laravel nos permite interactuar con la base de datos a un nivel mucho más alto a través del **ORM Eloquent**. Utilizando Eloquent podemos trabajar con modelos, que son clases que representan nuestras tablas en la base de datos y nos proveen de métodos con los que podemos interactuar en una interfaz más “elocuente” y orientada a objetos.

### Generar un modelo
Los modelos los podemos generar desde la consola utilizando el comando `make:model` de Artisan:
```bash
php artisan make:model Profession
```
La convención es nombrar al modelo con su primera letra en mayúsculas y escribirlo en singular (por ejemplo: “Profession” en vez de “professions”). Si queremos agregar dos palabras en el nombre, la convención es colocar la primera letra de cada palabra en mayúscula:
```bash
php artisan make:model ProfessionCategory
```
> Este formato es conocido como “Studly Caps”.

Por defecto los modelos serán generados en el directorio `app` de nuestra aplicación, con su nombre más la extensión `.php`. En nuestra caso `Profession.php` o `ProfessionCategory.php`. También podemos generar el modelo dentro de otro directorio, especificando el nombre del directorio antes del modelo:
```bash
php artisan make:model Models/Profession
```
En este caso el modelo `Profession.php` se encontrará en `app/Models/`. De no existir el directorio especificado, Laravel lo va a crear por nosotros.

### Especificar la tabla relacionada al modelo manualmente
Al utilizar un modelo no es obligatorio especificar el nombre de la tabla si seguimos las convenciones de Eloquent. Por ejemplo si utilizamos como nombre de modelo `Profession` Laravel hará las consultas a la tabla `professions`. Si utilizamos `User` Laravel hará las consultas a la tabla `users`. Por último si nuestro modelo fuese `ProfessionCategory` la tabla por defecto sería `profession_categories`.

En caso de que el nombre de la tabla no sea igual al nombre del modelo, debemos especificarlo en el modelo definiendo la propiedad `$table`:
```php
class Profession extends Model
{
    protected $table = 'my_professions';
}
```

### Insertar datos utilizando un modelo

Podemos insertar datos llamando al método `create` del modelo:
```php
\App\Profession::create([
    'title' => 'Desarrollador back-end',
]);
```

Importando el modelo al principio del archivo, evitamos tener que hacer referencia a `\App\Profession` cada vez que trabajemos con el modelo:
```php
use App\Profession;
```

Luego de importar el modelo, podemos hacerle referencia directamente:
```php
Profession::create([
    'title' => 'Desarrollador back-end',
]);
```

### Eliminar campos timestamps

Al insertar datos utilizando un modelo, Eloquent se encargará de cargar los valores de los campos `created_at` y `updated_at` de la tabla. Si no queremos utilizar estos campos, dentro de nuestro modelo debemos agregar la propiedad pública `$timestamps` y darle el valor de `false`:
```php
public $timestamps = false;
```

### Realizar consultas
Podemos utilizar los modelos para hacer consultas a la base de datos. Utilizando el método `all()` obtenemos todo el contenido de la tabla:
```php
$professions = Profession::all();
```
También podemos encadenar métodos del constructor de consultas para obtener resultados más específicos:
```php
$professionId = Profession::where('title', 'desarrollador back-end')->value('id');
```
Podemos retonar un resultado dependiendo de su id mediante el método `find()`:
```php
$profession = Profession::find(1);
```

## Manejo de Atributos

La asignación de atributos la haremos utilizando asignación masiva e individual, y veremos de qué se trata el error `MassAssignmentException`, cómo solucionarlo y cual es la protección que nos ofrece Laravel para evitar la inyección de atributos no deseados cuando cargamos datos provenientes de la petición de un usuario (por ejemplo a través de un formulario o API). 

### Leer y asignar atributos
Cuando trabajamos con Eloquent, todos los atributos de un modelo (o columnas de un registro) son tratados como si fueran propiedades públicas de la clase. Por ejemplo si quieres obtener el nombre de un usuario almacenado en la variable `$user`, puedes escribir: 
```php
$user->name; // obtiene el nombre del usuario.
```

Para re-asignar otro nombre puedes escribir `$user->name = 'Leo';`

Estos cambios no serán guardados automáticamente en la tabla de usuarios en la base de datos, sino que necesitas ejecutar el método `save` para hacer esto:
```php
$user->save(); //inserta o actualiza el usuario en la base de datos
```

Eloquent es lo suficientemente inteligente para saber si debe ejecutar un `INSERT` o un `UPDATE` dependiendo si el usuario existe o no, respectivamente.

> La propiedad `exists` de Eloquent, nos permite averiguar si un modelo existe o no, ejemplo: `$user->exists`, devuelve `TRUE` si el usuario ya existe en la base de datos, `FALSE` de lo contrario.

### Evitar fallos de seguridad por asignación masiva de datos

La excepción `MassAssignmentException` es una forma en la que el ORM nos protege. Una vulnerabilidad de asignación masiva ocurre cuando un usuario envía un parametro inesperado mediante una solicitud y dicho parametro realiza un cambio en la base de datos que no esperabas. Por ejemplo, un usuario podría, utilizando Chrome Developer Tools o herramientas similares, agregar un campo oculto llamado `is_admin` con el valor `1` y enviar la solicitud de registro de esta manera. Si no tienes cuidado con esto entonces cualquier usuario podría convertirse en administrador de tu aplicación, con consecuencias nefastas para tu sistema.

Para evitar esto, dentro del modelo agregamos la propiedad `$fillable` y asignamos como valor un array con las columnas que queremos permitir que puedan ser cargadas de forma masiva:
```php
class User extends Model
{
    protected $fillable = ['name', 'password', 'email'];
}
```
También tenemos disponible la propiedad `$guarded`. Al igual que `$fillable`, esta propiedad tendrá como valor un array, pero en este caso las columnas que indicamos son las que no queremos que puedan ser cargadas de forma masiva:
```php
class User extends Model
{
    protected $guarded = ['is_admin'];
}
```

### Asignar un campo no fillable

Para asignar un valor a un campo que no está dentro de `$fillable`, podemos asignar una nueva instancia de un modelo en una variable y luego asignar el campo de forma manual:
```php
$user = new User(['name' => 'Duilio', 'password' => bcrypt('123')]);

$user->is_admin = true;

$user->save();
```

> Nota que `new User($datos)` solo crea un nuevo modelo sin persistirlo en la base de datos mientras que `User::create($datos)` crea un nuevo modelo y lo inserta en la base de datos en un solo paso.

### Convertir atributos

La propiedad `$casts` nos permite convertir atributos a diferentes tipos de datos dentro de un modelo. `$casts` recibe como valor un array donde la llave es el nombre del atributo que será convertido y el valor el tipo al que lo queremos convertir:
```php
protected $casts = [
    'is_admin' => 'boolean'
];
```
En este caso convertimos la propiedad is_admin a boolean.

## Relaciones con Eloquent

Las tablas de una base de datos a menudo están relacionadas unas con otras. Por ejemplo, un usuario puede estar asociado a una profesión y una profesión puede tener muchos usuarios asociados. Utilizando el ORM Eloquent podemos hacer que este proceso sea mucho más fácil, trabajando con las relaciones directamente dentro de nuestros modelos (usando Programación Orientada a Objetos) y creando métodos personalizados que nos evitarán tener que construir consultas de forma manual.

### Relaciones *“Pertenece a”*

El método `belongsTo` nos permite trabajar con relaciones donde un registro pertenece a otro registro. Este método acepta como primer argumento el nombre de la clase que queremos vincular. Eloquent determina el nombre de la llave foránea a partir del nombre del método (en este caso `profession`) y agregando el sufijo `_id` a este:
```php
public function profession()
{
    return $this->belongsTo(Profession::class);
}
```
Si en tu base de datos el nombre de la llave foránea no sigue esta convención puedes pasar el nombre de la columna como segundo argumento:
```php
public function profession()
{
    return $this->belongsTo(Profession::class, 'id_profession');
}
```
Por otro lado, si el modelo padre no usa una columna id como su llave primaria o quieres relacionar el modelo a una columna diferente, puedes pasar un tercer argumento especificando el nombre de la columna que actuaría como llave del modelo padre:
```php
public function profession()
{
    return $this->belongsTo(Profession::class, 'profession_name', 'name');
}
```
En este caso Eloquent buscará la relación entre la columna `profession_name` del modelo `Users` y la columna `name` del modelo `Profession`.

Hecho esto, utilizando cualquiera de las formas anteriores, podemos obtener la profesión del usuario:
```php
$user = User::first();
$user->profession;
```

### Relaciones uno a muchos con *hasMany*

Una relación uno a muchos es utilizada cuando un modelo puede tener muchos otros modelos relacionados. Por ejemplo, una profesión puede tener un número indeterminado de usuarios asociados a ésta. Dentro del modelo Profession podemos decir que una profesión tiene muchos usuarios:

```php
public function users()
{
    return $this->hasMany(User::class);
}
```
Ahora podemos obtener todos los usuarios de una profesión:
```php
$profession = Profession:first();
$profession->users;
```
> Los métodos que nos permiten relacionar un modelo con muchos otros siempre van a retornar una colección, así esté vacía y los métodos que nos permiten relacionar un modelo con otro van a retornar el modelo o null.

### Construir consultas

Podemos construir una consulta llamando al método de una relación. Por ejemplo, encadenando el método `where()` a `users()` podemos obtener todos los usuarios asociados a una profesión pero que tengan la columna `is_admin` como `true`:
```php
$profession->users()->where('is_admin', true)->get();
```

## Model Factories

Los Model Factories nos permiten crear registros de prueba, ya sea para cargar nuestra base de datos con “información falsa” o “información de prueba” o para crear las condiciones necesarias para ejecutar pruebas automatizadas.

### Generar un Model Factory

Para poder utilizar un Model Factory necesitamos generarlo primero con el comando `make:factory`. El Model Factory será generado en el directorio `database/factories`.
```bash
php artisan make:factory ProfessionFactory
```
Dentro de nuestro Model Factory especificamos el atributo o los atributos que queremos generar de forma aleatoria:
```php
$factory->define(\App\Profession::class, function (Faker $faker) {
    return [
        'title' => $faker->sentence
    ];
});
```
Además es importante que indiquemos el nombre del modelo que queremos enlazar a dicho Model Factory (en este caso ` \App\Profession::class`).

Para no tener que agregar el nombre del modelo de forma manual podemos pasar la opción `--model` al comando `make:factory`:
```bash
php artisan make:factory ProfessionFactory --model=Profession
```
Al generar un modelo con el comando `make:model` también podemos generar un Model Factory y/o una migración pasando las opciones `-f` y/o `-m` por ejemplo:
```bash
php artisan make:model Skill -mf
```
Utilizando el componente de PHP Faker indicamos que el valor de title será una oración aleatoria:
```php
$factory->define(\App\Profession::class, function (Faker $faker) {
    return [
        'title' => $faker->sentence
    ];
});
```
Pasando un número como primer argumento a `sentence` podemos indicar el número de palabras que queremos que contenga la oración: `$faker->sentence(3)`. Esto devolverá oraciones con 2, 3 o 4 palabras, o si queremos estrictamente que sean 3 palabras podemos llamar al método de esta forma: `$faker->sentence(3, false)`

### Componente Faker
El componente Faker es una librería de PHP que genera datos de prueba por nosotros. Por ejemplo, podemos generar un nombre:
```php
$faker->name;
// 'Jazmyne Romaguera'
```
O un texto aleatorio:
```php
$faker->text;
// Dolores sit sint laboriosam dolorem culpa et autem. Beatae nam sunt fugit
// et sit et mollitia sed.
```
Incluso números de teléfono:
```php
$faker->cellphone;
// 9432-5656
```

### Utilizar un Model Factory
Para utilizar un Model Factory debemos llamar al helper `factory`, especificando el nombre del modelo como argumento y finalmente encadenando el llamado al método create.
```php
factory(User::class())->create();
```
Esto va a crear un usuario en la base de datos y va a retornar el modelo en cuestión, en este caso un objeto de la clase `User`:
```php
App\User {
    name: "Jazmyne Romaguera",
    email: "ciara.willms@example.com",
    updated_at: "2017-11-24 15:55:32",
    created_at: "2017-11-24 15:55:32",
    id: 4,
}
```
Cada vez que ejecutamos el método `create()` creamos un nuevo registro aleatorio. Si pasamos un array asociativo al método `create()` podemos sobrescribir o asignar propiedades extras:
```php
factory(User::class)->create([
    'profession_id' => $professionId
]);
```
Para cargar un determinado número de registros pasamos como segundo argumento la cantidad que queremos crear:
```php
factory(User::class, 48)->create();
```
También podemos lograrlo utilizando el método `times()`:
```php
factory(User::class)->times(48)->create();
```
