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
    imagen: ""
  }
})
```