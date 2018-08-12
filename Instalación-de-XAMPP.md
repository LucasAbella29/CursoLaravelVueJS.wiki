## Descripción
[XAMPP](https://www.apachefriends.org/es/index.html) es conjunto de herramientas disponibles para desarrollos web. Esta compuesto por un servidor Apache, una base de datos MySQL (por lo general MariaDB), un interprete de PHP (dependiendo de la version de XAMPP es la version de PHP que posee) y por ultimo un interprete de Perl. La combinación de siglas de estos componentes le dan su nombre. La primer sigla corresponde a su disponibilidad dentro de cualquiera de las plataformas populares (Windows, Linux o Mac OSX). El objetivo de este paquete de herramientas es evitar los multiples pasos de instalación que requerirían todos estos componentes por separado.

***

## Requisitos

- Sistema operativo: Windows 7 o superior (x86 o x64), Linux (x64) o Mac OS X 10.6 o superior (x64).

***

## Instalación

La version a utilizar de XAMPP es la 7.1.20

### Windows

1. Descargar el [instalador para windows](https://www.apachefriends.org/xampp-files/7.1.20/xampp-win32-7.1.20-0-VC14-installer.exe).

1. Iniciar el instalador. Al comenzar, indicara que existe una política de control que implementa Windows la cual podría no permitirle escribir dentro de la carpeta de programas **C:\Program Files (x86)**. Para evitar que esto traiga problemas dentro del proceso de instalación, cuando se solicite la ruta de instalación se debe especificar **C:\xampp** debido a que es un directorio donde no hay restricciones de escritura por lo regular.

![](http://www.mclibre.org/consultar/php/img/xampp/xampp-instala-02.png)

1. Nos aparece la pantalla de bienvenida del instalador.

![](http://www.mclibre.org/consultar/php/img/xampp/xampp-instala-03.png)

1. En la selección de componentes a instalar mínimamente el servidor Apache, MySQL y PHP. Opcionalmente, se recomienda instalar **phpMyAdmin**, esta herramienta web permite visualizar el contenido de la base de datos y permite ejecutar consultas.

![](http://www.mclibre.org/consultar/php/img/xampp/xampp-instala-04.png)

1. Luego se especifica el directorio de instalación, para este caso (por lo dicho anteriormente) se utilizara **C:\xampp**.

![](http://www.mclibre.org/consultar/php/img/xampp/xampp-instala-05.png)

1. La siguiente pantalla propone informarse mas sobre el proyecto. Hay que desmarcar la opción y continuar.

![](http://www.mclibre.org/consultar/php/img/xampp/xampp-instala-06.png)

1. El instalador esta listo para realizar la instalación.

![](http://www.mclibre.org/consultar/php/img/xampp/xampp-instala-07.png)

1. A continuación realiza toda la copia de archivos.

![](http://www.mclibre.org/consultar/php/img/xampp/xampp-instala-08.png)

1. Durante el transcurso de la instalación, es probable que si la PC nunca realizo la instalación del servidor Apache, pida autorización para agregarlo a la excepciones del firewall de Windows. Lo mas seguro siempre es tildar la opción de "Redes privadas" pero en este caso utilizaremos "Redes publicas".

![](http://www.mclibre.org/consultar/php/img/xampp/xampp-instala-09.png)

1. Una vez que el proceso haya terminado le damos en Finalizar.

![](http://www.mclibre.org/consultar/php/img/xampp/xampp-instala-10.png)

Nota: Para saber sobre como utilizar el panel de control de XAMPP vaya a la pagina correspondiente dentro de esta guía.