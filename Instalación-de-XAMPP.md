# Contenido
1. [Descripción](#descripción)
2. [Requisitos](#requisitos)
3. [Instalación](#instalación)
    * [Windows](#windows)
    * [Linux](#linux)
    * [MacOSX](#macosx)

***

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

2. Iniciar el instalador. Al comenzar, indicara que existe una política de control que implementa Windows la cual podría no permitirle escribir dentro de la carpeta de programas **C:\Program Files (x86)**. Para evitar que esto traiga problemas dentro del proceso de instalación, cuando se solicite la ruta de instalación se debe especificar **C:\xampp** debido a que es un directorio donde no hay restricciones de escritura por lo regular.

![](http://www.mclibre.org/consultar/php/img/xampp/xampp-instala-02.png)

3. Nos aparece la pantalla de bienvenida del instalador.

![](http://www.mclibre.org/consultar/php/img/xampp/xampp-instala-03.png)

4. En la selección de componentes a instalar mínimamente el servidor Apache, MySQL y PHP. Opcionalmente, se recomienda instalar **phpMyAdmin**, esta herramienta web permite visualizar el contenido de la base de datos y permite ejecutar consultas.

![](http://www.mclibre.org/consultar/php/img/xampp/xampp-instala-04.png)

5. Luego se especifica el directorio de instalación, para este caso (por lo dicho anteriormente) se utilizara **C:\xampp**.

![](http://www.mclibre.org/consultar/php/img/xampp/xampp-instala-05.png)

6. La siguiente pantalla propone informarse mas sobre el proyecto. Hay que desmarcar la opción y continuar.

![](http://www.mclibre.org/consultar/php/img/xampp/xampp-instala-06.png)

7. El instalador esta listo para realizar la instalación.

![](http://www.mclibre.org/consultar/php/img/xampp/xampp-instala-07.png)

8. A continuación realiza toda la copia de archivos.

![](http://www.mclibre.org/consultar/php/img/xampp/xampp-instala-08.png)

9. Durante el transcurso de la instalación, es probable que si la PC nunca realizo la instalación del servidor Apache, pida autorización para agregarlo a la excepciones del firewall de Windows. Lo mas seguro siempre es tildar la opción de "Redes privadas" pero en este caso utilizaremos "Redes publicas".

![](http://www.mclibre.org/consultar/php/img/xampp/xampp-instala-09.png)

10. Una vez que el proceso haya terminado le damos en Finalizar.

![](http://www.mclibre.org/consultar/php/img/xampp/xampp-instala-10.png)

### Linux

1. Descargar el [instalador para linux](https://www.apachefriends.org/xampp-files/7.1.20/xampp-linux-x64-7.1.20-0-installer.run).

2. Una vez descargado, ingresamos a la carpeta donde se encuentra el archivo. Para este ejemplo, la carpeta sera **Descargas**.

```bash
cd Descargas
```

3. Dentro de la carpeta del archivo, debemos agregarle permisos de ejecución para poder ejecutar el instalador.

```bash
sudo chmod +x xampp-linux-x64-7.1.20-0-installer.run
```

4. Por ultimo ejecutamos el instalador.

```bash
sudo ./xampp-linux-x64-7.1.20-0-installer.run
```

5. Al iniciar el instalador nos aparecera la pantalla de bienvenida del mismo.

![](https://i2.wp.com/www.ubuntizando.com/wp-content/uploads/2016/08/xampp1.png)

6. Al presionar en siguiente, nos aparece la pantalla de selección de componentes a instalar. Para este caso hay que seleccionar ambos items.

![](https://i0.wp.com/www.ubuntizando.com/wp-content/uploads/2016/08/xampp2.png)

7. Al presionar nuevamente en siguiente, se comenzara la copia de archivos correspondiente.

![](https://i0.wp.com/www.ubuntizando.com/wp-content/uploads/2016/08/xampp3.png)

8. Al concluir el instalador iniciara el panel de control de XAMPP.

![](https://i2.wp.com/www.ubuntizando.com/wp-content/uploads/2016/08/xampp-final.png)

9. Como dato adicional, si el panel de control no se iniciase o no se recuerda como accederlo. Existen tres comandos útiles para controlar XAMPP

```bash
sudo /opt/lampp/lampp start #Inicia los servicios.
sudo /opt/lampp/lampp stop #Detiene los servicios.
sudo /opt/lampp/lampp restart #Reinicia los servicios.
```

### MacOSX

1. Descargar el [instalador para OSX](https://www.apachefriends.org/xampp-files/7.1.20/xampp-osx-7.1.20-0-installer.dmg).

2. Iniciar el archivo descargado. Esto montara una unidad virtual que ejecutara una carpeta.

![](https://imacify.com/wp-content/uploads/2015/06/XAMPP_and_Software.png)

3. Al hacer doble click al archivo, nos abre el instalador.

![](https://imacify.com/wp-content/uploads/2015/06/Setup_and_XAMPP1.png)

4. Al pulsar en siguiente, nos muestra la pantalla de selección de componentes a instalar (hay que seleccionar ambos componentes).

![](https://imacify.com/wp-content/uploads/2015/06/Setup_and_XAMPP2.png)

5. En la pantalla siguiente, nos indicara que XAMPP sera instalado dentro de la carpeta de aplicaciones.

![](https://imacify.com/wp-content/uploads/2015/06/Setup_and_XAMPP3.png)

6. Dentro de la pantalla de confirmación, se puede desmarcar la casilla que nos llevara a un sitio web para darnos mas información sobre Bitnami.

![](https://imacify.com/wp-content/uploads/2015/06/Setup_and_XAMPP4.png)

7. Una vez finalizada la instalación, nos permitirá iniciar en panel de control de XAMPP.

![](https://imacify.com/wp-content/uploads/2015/06/Setup_and_XAMPP5.png)

8. Dentro del panel de control, en la segunda pestaña, encontraremos lo necesario para iniciar y detener los servicios de XAMPP.

![](https://imacify.com/wp-content/uploads/2015/06/XAMPP_5_6_3-0_and_XAMPP2.png)

Nota: Para saber sobre como utilizar el panel de control de XAMPP vaya a la pagina correspondiente dentro de esta guía.