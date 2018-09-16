## Requisitos

* PHP >= 7.1.3
* Extensiones de PHP:
    * OpenSSL
    * PDO
    * Mbstring
    * Tokenizer
    * XML
    * Ctype
    * JSON
* [Composer](https://getcomposer.org)

***

## Instalacion

Antes de instalar Laravel efectivamente, se debe realizar la descarga del instalador que funcionara a través del Composer para poder crear proyectos. Primero se debe descargar el instalador de manera global utilizando el Composer (**AVISO: NINGUN COMANDO EJECUTADO PARA EL COMPOSER DEBE SER CON PERMISOS DE ROOT**):

```bash
composer global require "laravel/installer"
```

Luego de tener el instalador ya cargado este quedara dentro de una carpeta alojada en los archivos del usuario. Para poder ejecutar Laravel y crear un proyecto nuevo, Laravel debe ser ejecutable desde un terminal. Para asegurar esto (dentro de los sistemas Unix) se deben tener las siguientes carpetas dentro de la variable de entorno **Path**.

* MacOSX: <pre>$HOME/.composer/vendor/bin</pre>
* GNU / Linux: <pre>$HOME/.config/composer/vendor/bin</pre>

Esto permitira ejecutar los pasos siguientes sin ningún tipo de complicación.

## Creación de un Proyecto

Como primera medida se debe ingresar dentro de la carpeta en la cual se situara el proyecto. En este ejemplo la carpeta sera **'C:\Users\user\Projects'**, suponiendo que el usuario es **'user'** y la carpeta donde ira el proyecto se llama **'Projects'**. Entonces ingresamos a la carpeta destino:

```bash
cd C:\Users\user\Projects
```

Luego se crea el proyecto, para dejar explícito que se trata de un proyecto de prueba se llamara **'TestLaravel'**:

```bash
laravel new TestLaravel
```

Si todo funciona correctamente se creara un directorio con el nombre del proyecto que contendrá todo el conjunto de archivos y carpetas de Laravel. Para realizar una prueba de funcionamiento, se utiliza el siguiente comando para ponerlo disponible para visualizarse en el navegador:

```bash
php artisan serve
```

Para poder visualizar el proyecto se debe ingresar a la dirección [http://localhost:8000](http://localhost:8000)