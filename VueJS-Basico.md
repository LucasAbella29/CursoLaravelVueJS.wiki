## Inicialización

En primer lugar, se debe comenzar añadiendo VueJS al html para que pueda ser utilizado.

```html
<!DOCTYPE html>
<html>
<head>
    <title>EIP 2018 - VueJS</title>
</head>
<body>
    <script src="https://cdn.jsdelivr.net/npm/vue/dist/vue.js"></script>
</body>
</html>
```

Podemos guardar nuestra instancia de Vue en una variable, definiendo nuestro objeto como el valor de la misma.

```javascript
var vm = new Vue({
    el: '#app',
    data: {
        name: ''
    }
});
```
En este caso lo guardamos dentro de una variable llamada vm porque Vue implementa el patrón View Model. Es por esta razón que también nos referimos a nuestra instancia de Vue como objeto VM.

Al almacenar nuestra instancia de Vue en una variable, no solo podemos referirnos a esta desde la consola del navegador (de forma similar a como lo haríamos con `$vm0`), sino que también podemos hacerlo desde cualquier parte de nuestro código JavaScript.

Es importante declarar la propiedad data e inicializar nuestros datos, así sea con un valor vacío, dentro de nuestra instancia de Vue. No hacer esto generará un error que hará imposible ejecutar nuestro código.

A partir de Vue.js 2 no podemos enlazar directamente nuestro objeto VM a un elemento, por ejemplo, `<body>`.

```javascript
var vm = new Vue({
    el: 'body', // Esto NO es posible
    ...
});
```

Por otro lado, si tenemos dos o más elementos que implementen la misma clase y enlazamos nuestro objeto VM a esta clase, solo el primer elemento que coincida con el selector será enlazado.

Por esta razón, es preferible usar un id para la propiedad el, debido a que es importante que el elemento usado en esta propiedad sea único:

```javascript
var vm = new Vue({
    el: '#app', // Esto sí es posible
    ...
});
```

## Interpolaciones y Directivas

La forma más básica de enlazar datos en Vue.js es con el uso de interpolaciones de texto, usando la sintaxis de llaves. Internamente Vue lee y compila las plantillas haciendo uso de funciones render de algo llamado DOM virtual, esto permite a Vue enlazar de forma declarativa el DOM con los datos en la instancia de Vue, realizando el menor número posible de manipulaciones en el DOM cuando el estado de nuestra aplicación cambia.

La sintaxis para las interpolaciones es dobles llaves `{{ propiedad }}`

Vue nos permite usar expresiones de JavaScript dentro del código de las interpolaciones. Por ejemplo, podemos imprimir el valor de name en mayúscula de la siguiente forma:

```html
<h1>Bienvenido, {{ name.toUpperCase() }}</h1>
```

También podemos hacer uso de otras expresiones de JavaScript:

```html
<!-- Podemos concatenar -->
<h1>Bienvenido, {{ name + '!!!' }}</h1>

<!-- Realizar operaciones matemáticas -->
<p>{{ 2 + 7 }}</p>
```

Sin embargo, estamos limitados en el uso de estas expresiones, por ejemplo, debemos colocar solo una expresión por línea y no podemos realizar declaraciones de variables o colocar instrucciones de control de flujo.

A pesar de que no podemos realizar instrucciones de control de flujo en nuestras interpolaciones, si podemos hacer uso del operador ternario:

```html
{{ team ? 'Bienvenidos' : 'Bienvenido' }}
```

Con el uso de la directiva v-once podemos hacer que nuestros elementos se muestren una sola vez y no actúen de forma reactiva, esto es, que permanezcan de forma estática durante el resto de la ejecución de la página.

La directiva `v-text` nos permite mostrar contenido dentro de un elemento.

```html
<h1 v-text="name"></h1>
```

Vue.js escapa de forma automática los caracteres HTML que imprimamos dentro de interpolaciones o directivas `v-text`, esto nos ayuda a prevenirnos contra ataques XSS (Cross-site scripting). Sin embargo, puedes evitar este comportamiento e imprimir HTML con el uso de la directiva `v-html`.

## Mostrar u Ocultar Elementos

`$data` es una variable especial de Vue.js y con ella podemos examinar nuestra propiedad data de nuestro objeto VM.

En nuestro ejemplo indicamos a Vue que queremos que el valor de nuestro radio sea un boleano y no una cadena de texto haciendo uso de la directiva `v-bind`.

```html
<input type="radio" v-model="vue.exp" v-bind:value="true"> <!-- true será almacenado como un boleano. -->
```

Recordemos que también podemos usar la sintaxis corta para la directiva `v-bind`.

```html
<!-- Esto funcionará igual que si usaramos v-bind:value="true" -->
<input type="radio" v-model="vue.exp" :value="true">
```

`<template>` nos permite agrupar una serie de elementos para luego ser mostrados de forma condicional sin necesidad de añadir una capa o div extra a nuestra página.

```html
<template v-if="vue.exp">
    <div class="form-group">
        ...
    </div>
    <div class="form-group">
        ...
    </div>
    <div class="form-group">
        ...
    </div>
</template>
```

En Vue.js también podemos hacer uso de la directiva `v-else-if`.

```html
<div v-if="vue.years < 2">
    ...
</div>
<div v-else-if="vue.years >= 2">
    ...
</div>
```

Alterar el DOM es un proceso pesado, por lo tanto Vue.js trata de optimizar este proceso realizando la menor cantidad de cambios en el DOM. Sin embargo, si queremos alterar este comportamiento por defecto, debemos especificarlo con el uso de la propiedad key en los elementos que no queremos que Vue reutilice.

La directiva `v-show` también nos permite mostrar y ocultar elementos en nuestra página, de forma similar a `v-if` y `v-else`. La diferencia es que `v-if` no solamente oculta los elementos del DOM si no que los elimina por completo.

Es importante destacar que la directiva `v-show` no funciona con la etiqueta template.

```html
<!-- Esto no funcionará -->
<template v-show="vue.exp">
    <div class="form-group">
    ...
    </div>
    ...
```

Por tanto, si queremos agrupar una serie de elementos y hacer uso de `v-show` debemos usar otra etiqueta, por ejemplo `<div>`.

Un aspecto importante al decidir si usar `v-if` o `v-show` es que la directiva `v-show` es mucho más rápida ya que no elimina por completo los elementos del DOM al ocultarlos. Sin embargo, si queremos hacer uso de la directiva `v-else` debemos utilizar `v-if` ya que `v-else` tampoco funciona con `v-show`.

```html
<!-- Esto no funcionará -->
<div v-show="vue.years < 2">
    ...
</div>
<div v-else>
    ...
</div>
```

## Listado de Elementos

Podemos iterar sobre arrays de datos en nuestro objeto VM y mostrar sus valores en nuestro HTML usando la directiva `v-for`:

```javascript
// Nuestro array dentro de el objeto VM
...
data: {
    tasks: [
        'Aprender Vue.js',
        'Inscribirse en Styde',
        'Seguir a @Stydenet en Twitter'
    ]
}
```

Usamos la directiva `v-for` especificando un alias (en nuestro caso task), la palabra clave in y nuestro array (tasks). Luego dentro de una etiqueta (en nuestro ejemplo `<li>`) podemos mostrar los valores de nuestro array.

```html
<ul>
    <li v-for="task in tasks">{{ task }}</li>
</ul>
```

Vue también nos permite usar of al iterar sobre un array, esto dará el mismo resultado que usar in.

```html
<li v-for="task of tasks">{{ task }}</li>
```

En caso de que queramos obtener los indices de nuestra iteración, lo podemos hacer pasando el indice como argumento a `v-for` (en este caso index):

```html
<li v-for="(task, index) of tasks">
    {{ index }}: {{ task }}
</li>
```

No estamos obligados a usar ningún alias en concreto, dentro de `v-for` podemos asignar los alias que nosotros queramos:

```html
<li v-for="(tarea, indice) of tasks">
    {{ indice }}: {{ tarea }}
</li>
```

Al realizar una iteración podemos mostrar multiples elementos HTML usando la directiva `v-for` en conjunto con la etiqueta `<template>`.

```html
<template v-for="(tarea, indice) in tasks">
    <p>{{ indice + 1}}: {{ tarea }}</p>
    <hr>
</template>
```

Vue.js también nos permtie iterar sobre un array de objetos:

```javascript
// Nuestro array de objetos
...
data: {
    tasks: [
        {
            title: 'Aprender Vue.js',
            pending: false
        },
        { 
            title: 'Inscribirse en Styde',
            pending: true
        },
        ...
    ]
}
```

Luego en nuestro HTML, haciendo uso de `v-for`, podemos acceder a las propiedades de nuestro objeto:


```html
<li v-for="(task, indice) of tasks">
    <del v-if="!task.pending">{{ task.title }}</del>
    <template v-else>{{ task.title }}</template>
</li>
```

Podemos hacer uso de las directivas `v-for` y `v-if` en conjunto.

```html
<li v-for="(task, indice) of tasks" v-if="task.pending">
    {{ task.title }}
</li>
```

En nuestro ejemplo solo se imprimirán las tareas donde la propiedad pending sea verdadera.

También podemos iterar en base a un listado de números, por ejemplo, si quisieramos imprimir los números del 1 al 10 lo podemos hacer de la siguiente forma:

```html
<li v-for="i in 10">
    {{ i }}
</li>
```

Vue.js también nos permite iterar sobre las propiedades de un objeto:

```javascript
...
data: {
    user: {
        firstName: 'Lucas',
        lastName: 'Abella',
        username: 'Silence',
        website: 'styde.net',
        description: 'vue.js teacher'
    }
}
```

Luego con el uso de `v-for` podemos mostrar las propiedades de nuestro objeto:

```html
<li v-for="value in user">{{ value }}</li>
```

También podemos imprimir el nombre de las propiedades de nuestro objeto, de forma similiar a como imprimimos los indices:

```html
<li v-for="(value, key) in user">{{ key }}: {{ value }}</li>
```

Si quisieramos obtener el indice, lo podemos lograr pasando un tercer argumento a `v-for`.

```html
<li v-for="(value, key, index) in user">{{ index }}: {{ key }}: {{ value }}</li>
```

## Manejo de Eventos

Asociamos nuestros elementos HTML a un evento con el uso de la directiva `v-on` seguida de dos puntos y el evento que esperamos, además del método a ejecutar. En nuestro ejemplo es el evento click el que esperamos que suceda y createTask el nombre del método:

```html
<button class="btn btn-primary" v-on:click="createTask">Crear tarea</button>
```

El método createTask debemos declararlo en nuestra instancia de Vue, especificamente dentro del objeto methods.

```javascript
...
methods: {
    createTask: function () {
        //...
    }
}
```

Dentro de methods, el objeto que almacena nuestros métodos, creamos la propiedad createTask y le asignamos una función. Esta función contiene la lógica para agregar una nueva tarea:

```javascript
...
createTask: function () {
    this.tasks.push({
        title: this.new_task, 
        pending: true
    });
}
```

```html
<!-- El evento click solo podrá ser activado una sola vez -->
<button class="btn btn-primary" v-on:click.once="createTask">Crear tarea</button>
```

También, podemos asociar eventos a campos de texto, por ejemplo, si quisiéramos añadir una nueva tarea al presionar Enter.

```html
<input type="text"
       v-model="task"
       class="form-control"
       v-on:keyup.13="createTask">
```

Vue.js nos provee de diferentes alias para las teclas más usadas, entre ellas .enter para Enter, .tab para Tab, .esc para escape, entre otras, puedes ver una lista completa en la documentación. Podemos cambiar nuestro código para hacer uso del modificador .enter en lugar de .13:

```html
<input type="text"
       ...
       v-on:keyup.enter="createTask">
```

También podemos asignar modificadores personalizados mediante el objeto config.keyCodes. Por ejemplo, si en nuestro código queremos hacer uso de .f1, podemos asignar esta tecla, o cualquier otra, de la siguiente forma:

```javascript
// Habilitamos un modificador personalizado para la tecla f1
Vue.config.keyCodes.f1 = 112
```

Podemos usar modificadores para activar un evento solo cuando una determinada tecla ha sido presionada, por ejemplo Alt + c o Ctrl + Click. Podemos usar: .ctrl, .alt, .shift y .meta.

```html
<!-- Alt + C -->
<input type="text"
       ...
       @keyup.alt.67="createTask">

<!-- Ctrl + Click -->
<button class="btn btn-primary" @click.ctrl="createTask">Crear tarea</button>
```

Es importante pasar el modificador, ya sea .enter u otro, para especificarle a Vue que queremos que el evento se ejecute al presionar y soltar determinada tecla. De no asignar un modificador y dejar solo `v-on:keyup` nuestro evento se ejecutara cada vez que cualquier tecla sea presionada.

También podemos asociar un evento a un formulario. En nuestro ejemplo el método createTask será ejecutado cuando el usuario envíe el formulario:

```html
<form v-on:submit="createTask">
    ...
</form>
```

Al igual que la directiva `v-bind`, v-on también posee un alias. En lugar de usar `v-on` podemos usar una arroba `@` seguido del evento que esperamos:

```html
<form @submit="createTask">
    ...
</form>
```

Al usar la directiva v-on con submit debemos evitar que el formulario trate de enviar una petición y recargue nuestra página. Para ello, en nuestro método createTask, debemos prevenir el comportamiento por defecto del formulario, recibiendo nuestro evento como argumento y luego ejecutando el metodo preventDefault() de este.

```javascript
...
createTask: function(event) {
    event.preventDefault(); // Evitamos el comportamiento por defecto del formulario
    ...
}
```

Vue.js nos da una forma más corta de evitar este comportamiento, utilizando el modificador .prevent en nuestra directiva submit. Esto hará que no sea necesario llamar a event.preventDefault() desde nuestro método createTask.

```html
<form @submit.prevent="createTask">
    ...
</form>
```

Cuando llamamos a un método podemos especificar o no argumentos. Estos argumentos luego pueden ser usados en nuestro método:

```html
<!-- Pasamos argumentos a createTask -->
<button class="btn btn-primary" @click="createTask(true)">
    Crear tarea pendiente
</button>

// Recibimos nuestro argumento y definimos el estado de la tarea dependiendo del valor de este
createTask: function (pending) {
    this.tasks.push({
        title: this.new_task, 
        pending: pending
    });
    ...
}
```

Para prevenir el comportamiento por defecto en `@click` podemos usar el modificador .prevent. Pero si quieres hacer esto directamente en el método createTask debemos pasar nuestro evento como argumento usando la variable especial `$event`, debido a que ya estamos especificando un primer argumento.

```html
...
<button class="btn btn-primary" @click="createTask(true, $event)">
    Crear tarea pendiente
</button>
```

```javascript
// Recibimos el evento como segundo argumento
createTask: function (pending, event) {
    event.preventDefault();
    ...
}
```

## Uso de Filtros en Interpolaciones de Texto

Los filtros pueden ser usados dentro de las interpolaciones, separando nuestra expresión con el carácter pipe y luego el filtro que queremos usar:

```html
Bienvenido {{ name | upper }}
```

Los filtros no son más que funciones de JavaScript que definimos dentro de nuestro objeto VM:

```javascript
var vm = new Vue({
    //...
    filters: {
        upper: function (value) {
            return value.toUpperCase();
        }
    }
});
```

Es posible utilizar varios filtros a la vez. Por ejemplo, agregamos otro para concatener una cadena de texto a una expresión:

```javascript
filters: { 
    //... 
    title: function (value) { 
        return 'Mr. ' + value; 
    } 
}
```

Luego lo usamos junto con el filtro upper dentro de la interpolación:

```html
Bienvenido {{ name | upper | title }}
```

Hay que tener en cuenta el orden de los filtros y colocarlos dependiendo del resultado que busquemos. En nuestro ejemplo anterior primero se convierte nuestra cadena de texto a mayúscula y luego se concatena la cadena Mr. Podemos cambiar el orden de los filtros para alterar esto:

```html
Bienvenido {{ name | title | upper }}
```

Al ser funciones o métodos los filtros también aceptan argumentos. Por ejemplo podemos pasar Mr. como argumento al método title:

```html
Bienvenido {{ name | title('Mr') | upper }}
```

Luego podemos recibir este argumento y concatenarlo, teniendo de esta forma un filtro dinámico:

```javascript
filters: {
    //...
    title: function (value, title) {
        return title + '. ' + value;
    }
}
```

Podemos definir los filtros de forma global o de forma local. Si queremos definir un filtro de forma global lo hacemos con el uso de `Vue.filter()`, pasando como primer argumento el nombre de nuestro filtro y luego la función anónima con su lógica:

```javascript
Vue.filter('title', function (value, title) {
     return title + '. ' + value;
});
```

Al definir un filtro de forma global este puede ser usado dentro de cualquier instancia de Vue que definamos.

Es importante tener en cuenta que Vue.js no viene con ningún filtro por defecto, estos deben ser definidos por nosotros mismos. Esto es debido a que JavaScript ya posee demasiadas librerías que nos permiten formatear cadenas de texto o números, como por ejemplo, Numeral.js.

Podemos incluir Numeral.js directamente en nuestra página haciendo uso del CDN:


```html
<script src="//cdnjs.cloudflare.com/ajax/libs/numeral.js/2.0.4/numeral.min.js"></script>
```

Luego podemos definir un filtro y dentro de este hacer uso de Numeral.js.

```javascript
Vue.filter('money', function (value) {
    return numeral(value).format('0,0');
});
```

Este filtro estará disponible para ser usado en nuestras interpolaciones:

```html
{{ 9.99 | money }}
```

Filtros con `v-bind`
A partir de Vue 2.1.0, es posible usar filtros con `v-bind`:

```html
<!-- en interpolacion -->
{{ name | upper }}

<!-- con v-bind -->
<img v-bind:title="name | upper">

<!-- o con la sintaxis corta: -->

<img :title="name | upper">
```

Sin embargo el uso de filtros en Vue 2 es más limitado que los métodos o computed properties, puesto que ahora sólo funcionan en interpolaciones y con la directiva `v-bind`.