## Preparación del Repositorio (Fork)

Para poder realizar la entrega, primero se debe realizar el **Fork** del repositorio presionando el botón provisto por la interfaz de GitHub.

![](https://upload.wikimedia.org/wikipedia/commons/3/38/GitHub_Fork_Button.png)

Por ejemplo, el usuario `leo-23` quiere realizar el `fork` del repositorio entonces luego de presionar el botón se encuentra con la siguiente pantalla:

![](https://i.imgur.com/R5kRc1u.png)

Esta acción, crea un nuevo repositorio a partir de este que sera propiedad de `leo-23` y, en el cual, podrá subir sus cambios para el trabajo final. Este nuevo repositorio es visible para el dueño del repositorio original por lo que servirá para poder evaluar el trabajo realizado sin necesidad de solicitar acceso.

## Clonado

Para poder trabajar con el repositorio de manera local, se deberá realizar el `clonado`. Esto consiste en descargarlo para poder realizar modificaciones en sus archivos y carpetas para, posteriormente, modificar la version que se encuentra en el repositorio.

```bash
git clone url_del_repositorio
```

Al realizar esta acción, se va a crear una carpeta con el nombre del repositorio que contendrá la version local del mismo.

## Trabajo Dentro del Proyecto

Luego de tener preparado el directorio donde fue clonado el repositorio, se debe ingresar y crear el nuevo proyecto Laravel (o copiar un proyecto existente). 

### Omisión de Archivos

El proyecto Laravel en si mismo posee archivos que describen los archivos que no deberán ser subidos al repositorio (`.gitignore`). Si se desea omitir algún archivo o carpeta deberá ser agregada a este archivo que puede tener multiples instancias en diferentes carpetas para no tener todo concentrado en un único archivo en la raíz.

### Guardado de Cambios

Cada vez que se termine algún cambio y se desee subirlo a repositorio, se deben realizar los siguientes pasos:

Nota: NO OLVIDAR UBICARSE DENTRO DE LA CARPETA RESULTANTE DEL CLONADO DEL REPOSITORIO ANTES DE REALIZAR ESTOS PASOS.

1. Agregar todos los cambios al `stash`. Esto significa que los cambios realizados fueron agregados y están listos para ser confirmados (`commit`).

```bash
git add .
```

Nota: El modificador `.` indica que todos los archivos de la carpeta actual y las subcarpetas seran agregados (si es que hay archivos con cambios).

2. Los archivos agregados deberán ser commiteados, esto significa prepararlos para subirlos al repositorio en conjunto con un mensaje descriptivo de los cambios realizados.

```bash
git commit -m "mensaje"
```

3. Una vez confirmados solo resta subirlos al repositorio (`push`), esto se hace ingresando el comando para subir los cambios seguido de origen y destino para el mismo. Para el origen se escribe `origin` y el destino sera `master` que es la rama principal del repositorio (si se desea utilizar otra rama se debe especificar como destino).

```bash
git push origin master
```