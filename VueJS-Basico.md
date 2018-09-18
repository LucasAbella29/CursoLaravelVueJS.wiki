## Inicialización de Vue

Para poder empezar a trabajar con Vue, tenemos que crear una nueva instancia y pasar ciertas propiedades al objeto de configuración, entre ellas el elemento del DOM dónde vamos a renderizar o hacer uso de Vue. En este caso sería el `<div>` con el ID `app`:

```javascript
var app = new Vue({
  el: '#app'
})
```

Algo tan simple como eso es lo que se necesita para inicializar Vue en un proyecto web.

## Mostrar Datos

Tomando el HTML anterior y colocando lo siguiente dentro del bloque `<div>`:

```html
<div id="app">
    {{ mensaje }}
</div>
```

Estamos indicando que nuestra instancia de Vue va a tener un tipo de dato llamado mensaje y que podemos manipular desde el código.

Para ello simplemente añadimos una nueva propiedad-objeto llamada data donde estarán todos las propiedades y/o modelos de datos que queramos utilizar en la vista

```javascript
var app = new Vue({
  el: '#app',
  data: {
    mensaje: "Hola Vue!"
  }
})
```

Esto mostrará en el navegador el texto: Hola Vue!

Si los datos se tienen que utilizar dentro de un elemento del DOM como propiedad, no podemos utilizar la sintaxis de las dobles llaves para mostrar el valor. Necesitamos hacer uso de la directiva v-bind para ello.

Por ejemplo una imagen:

```javascript
var app = new Vue({
  el: '#app',
  data: {
    mensaje: "Hola Vue!",
    imagen: "https://laravelacademy.org/wp-content/uploads/2016/08/00-featured-vuejs-logo-simple-256x128.jpg"
  }
})
```

El dato **imagen** contiene la URL de una imagen jpg. Para poder mostrarla en la vista utilizando un elemento `<img>` se debe pasar al atributo `src` el nombre de la variable, entre comillas, y utilizar la directiva de Vue `v-bind` para enlazar el modelo:

```html
<div id="app">
    {{ mensaje }}
    <img v-bind:src="imagen" />
</div>
```

De esta forma se podrá ver la imagen en el navegador.

También se puede usar la forma abreviada que ofrece Vue, y es que cuando se trate de un atributo, podemos prescindir del texto v-bind y utilizar únicamente dos puntos :

```html
<div id="app">
    {{ mensaje }}
    <img :src="imagen" />
</div>
```

Existe un gran número de directivas, por ejemplo si queremos mostrar algo o no dependiendo de un dato, podemos utilizar v-if o v-show y v-hide:

```javascript
var app = new Vue({
  el: '#app',
  data: {
    mostrar: false,
    mensaje: "Hola Vue!",
    imagen: "http://laravelacademy.org/wp-content/uploads/2016/08/00-featured-vuejs-logo-simple-256x128.jpg"
  }
})
```

```html
<div id="app">
    <div v-if="mostrar">
      {{ mensaje }}
      <img :src="imagen" />
    </div>
</div>
```

## Eventos y Métodos

El objetivo de desarrollar una SPA (Single Page Application) es que haya cambios de forma dinámica en el proyecto. Esto se puede lograr utilizando métodos que realizan cambios y eventos que disparen estos métodos.

Los métodos se indican al igual que los datos en un objeto-propiedad llamado methods.

En el siguiente ejemplo, se intenta añadir un elemento <button> que escuche un evento de click y dispare un metodo `toggleMostrar` que lo único que hará es cambiar el valor del dato `mostrar` al contrario para mostrar los elementos anteriores o no.

```html
<div id="app">
    <div v-if="mostrar">
      {{ mensaje }}
      <img :src="imagen" />
    </div>
    <button v-on:click="toggleMostrar">Mostrar/Ocultar</button>
</div>
```

El evento se añade con la directiva `v-on:click` para el caso de responder ante un click del botón. Hay multitud de eventos: `hover`, `submit`, `change`, etc...

También podemos utilizar la forma abreviada que propone Vue que es `@click`, es decir se sustituye `v-on` por un `@`:

```html
<div id="app">
    <div v-if="mostrar">
      {{ mensaje }}
      <img :src="imagen" />
    </div>
    <button @click="toggleMostrar">Mostrar/Ocultar</button>
</div>
```

Ahora el código JavaScript sería el siguiente:

```javascript
var app = new Vue({
  el: '#app',
  data: {
    mostrar: true,
    mensaje: "Hola Vue!",
    imagen: "http://laravelacademy.org/wp-content/uploads/2016/08/00-featured-vuejs-logo-simple-256x128.jpg"
  },
  methods: {
    toggleMostrar: function () {
      this.mostrar = !this.mostrar
    }
  }
})
```

Darse cuenta que para hacer uso del dato `mostrar` dentro de los métodos, hay que utilizar el objeto `this` si no no podríamos referenciarlo y utilizarlo.

Ahora, cada vez que hagamos click en el botón, en el navegador se mostrará u ocultará la información.

## Templates

También se puede trabajar con templates, es decir, tener el código HTML en la instancia de Vue. No es la mejor práctica, pero para algo puntual puede ser muy útil. Así, por ejemplo, se trabajaba con Angular v1 en sus inicios.

Es posible reducir el código anterior al siguiente HTML y JavaScript

```html
<div id="app"></div>
```

```javascript
var app = new Vue({
  el: '#app',
  template: `
    <div>
      <div v-if="mostrar">
        {{ mensaje }}
        <img :src="imagen" />
      </div>
      <button @click="toggleMostrar">Mostrar/Ocultar</button>
    </div>
  `,
  data: {
    mostrar: true,
    mensaje: "Hola Vue!",
    imagen: "http://laravelacademy.org/wp-content/uploads/2016/08/00-featured-vuejs-logo-simple-256x128.jpg"
  },
  methods: {
    toggleMostrar: function () {
      this.mostrar = !this.mostrar
    }
  }
})
```

En el ejemplo anterior se utilizo la propiedad template de Vue para añadir el HTML. Hay que tener en cuenta que al igual que en React, debe ir siempre incluido todo en un único elemento del DOM.

Como alternativa a lo anterior, se puede utilizar el elemento <template> de HTML5 y referenciarlo dentro de la instancia de Vue de la siguiente forma:

```html
<div id="app"></div>
  
<template id="ejemplo">
    <div>
      <div v-if="mostrar">
        {{ mensaje }}
        <img :src="imagen" />
      </div>
      <button @click="toggleMostrar">Mostrar/Ocultar</button>
    </div>
</template>
```

```javascript
var app = new Vue({
  el: '#app',
  template: '#ejemplo',
  data: {
    mostrar: true,
    mensaje: "Hola Vue!",
    imagen: "http://laravelacademy.org/wp-content/uploads/2016/08/00-featured-vuejs-logo-simple-256x128.jpg"
  },
  methods: {
    toggleMostrar: function () {
      this.mostrar = !this.mostrar
    }
  }
}
```

## Recorrer listados de datos

Una de las cosas que más se utilizan en proyectos es recorrer un listado de items para mostrarlos en la pantalla. En Vue es muy sencillo con la directiva `v-for` y se hace de una forma muy similar a cómo se hace en Angular.

Por ejemplo, se tiene un dato en el modelo, que es un array de objetos llamado `cursos`:

```javascript
const app = new Vue({
  el: '#app',
  data: {
    cursos: [
      { name: "Fundamentos de React", url: 'http://cursos.carlosazaustre.es/p/react-js' },
      { name: "Redux con React", url: 'http://cursos.carlosazaustre.es/p/curso-profesional-de-redux-y-react' },
      { name: "React Native", url: 'http://cursos.carlosazaustre.es/p/react-native' },
    ]
  }
})
```

Para mostrar la información en la vista HTML, con una lista por ejemplo y que cada item `<li>` sea un enlace hacia el curso, se debería hacer lo siguiente. (Hay que tener en cuenta que el `bind` de datos se realiza utilizando la sintaxis abreviada de `:` en lugar de `v-bind` en las directivas `key` y `href`):

```html
<div id="app">
    <ul>
      <li v-for="(curso, index) in cursos" :key="index">
        <a :href="curso.url">{{ curso.name }}</a>
      </li>
    </ul>
</div>
```