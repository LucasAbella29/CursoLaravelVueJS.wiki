## Requisitos Previos

Para realizar el proceso se necesita tener instalado el gestor de dependencias de **Node.js**, **npm**. El instalador puede ser obtenido desde el [sitio de descarga](https://nodejs.org/es/download/) eligiendo según corresponda.

## Preparacion

Para comenzar se debe crear un proyecto Laravel vacío:

```bash
laravel new TrabajoFinal
```

## Creación de la API en Laravel

El modelo de trabajo sera el de una **Vianda** la cual posee cuatro atributos:

1. El **nombre**.
2. Una **descripcion**.
3. Un **precio**.
4. Un atributo que indique si es **vegetariana**.

### Creación de la migración y el modelo

Para crear el modelo y su migración correspondiente puede usarse el comando básico de creación de un modelo con el modificador `-m` para que también cree la migración.

```bash
php artisan make:model Vianda -m
```

La migración quedara de la siguiente manera:

```php
<?php

use Illuminate\Support\Facades\Schema;
use Illuminate\Database\Schema\Blueprint;
use Illuminate\Database\Migrations\Migration;

class CreateViandasTable extends Migration
{
    /**
     * Run the migrations.
     *
     * @return void
     */
    public function up()
    {
        Schema::create('viandas', function (Blueprint $table) {
            $table->increments('id');
            $table->string('nombre');
            $table->string('descripcion');
            $table->boolean('vegetariana');
            $table->integer('precio');
            $table->timestamps();
        });
    }

    /**
     * Reverse the migrations.
     *
     * @return void
     */
    public function down()
    {
        Schema::dropIfExists('viandas');
    }
}
```

Nota: El precio se encontrara expresado de manera entera.

Luego se realiza la migración:

```bash
php artisan migrate
```

El modelo quedara de la siguiente manera:

```php
<?php

namespace App;

use Illuminate\Database\Eloquent\Model;

class Vianda extends Model
{
	protected $fillable = ['nombre', 'descripcion', 'vegetariana', 'precio'];
}
```

### Definición de rutas

Las rutas quedaran definidas de la siguiente manera:

* GET `api/viandas`: Retornara el listado de viandas.
* GET `api/vianda/:id`: Retornara una vianda en particular obtenida por su ID.
* POST `api/viandas`: Almacenara una nueva vianda.

Dentro del archivo `routes/api.php` se debe agregar lo siguiente:

```php
Route::resource('viandas', 'Api\ViandaController');
```

### Creación del controlador

Para el manejo del CRUD se utilizara un único controlador y sea creara de la siguiente manera:

```bash
php artisan make:controller Api/ViandaController
```

Y contendrá el siguiente codigo:

```php
<?php

namespace App\Http\Controllers\Api;

use App\Vianda;
use Illuminate\Http\Request;
use App\Http\Controllers\Controller;
use App\Http\Resources\ViandaResource;

class ViandaController extends Controller
{

    public function index()
    {
        $viandas = Vianda::orderBy('id','DESC')
            ->paginate(20);

        return ViandaResource::collection($viandas);
    }

    public function show(Vianda $vianda)
    {
        return new ViandaResource($vianda);
    }


    public function store(Request $request)
    {
        $vianda = $this->validate($request, [
            'nombre'=>'required', 
        	'descripcion'=>'required', 
        	'precio'=>'required', 
        	'vegetariana'=>'required'
        ]);

        $vianda = Vianda::create($vianda);

        return new ViandaResource($vianda);
    }

        public function update(Request $request, $id)    {
        //
        $this->validate($request,[ 
        	'nombre'=>'required', 
        	'descripcion'=>'required', 
        	'precio'=>'required',
        	'vegetariana' => 'required'
        ]);

        $vianda = Vianda::find($id);
        
        $vianda->update($request->all());
        
        return new ViandaResource($vianda);
    }
}
```

### Creación del recurso de transformación

Estos recursos sirven para serializar objetos y transformarlos a un formato clave/valor a utilizarse para el JSON de respuesta que brindara la API.

Para crear el recurso, se hace de la siguiente manera:

```bash
php artisan make:resource ViandaResource
```

El código del recurso quedara de la siguiente manera:

```php
<?php

namespace App\Http\Resources;

use Illuminate\Http\Resources\Json\JsonResource;

class ViandaResource extends JsonResource
{
    /**
     * Transform the resource into an array.
     *
     * @param  \Illuminate\Http\Request  $request
     * @return array
     */
    public function toArray($request)
    {
        return [
            'id' => $this->id,
            'nombre' => $this->nombre,
            'descripcion' => $this->descripcion,
            'vegetariana' => $this->vegetariana,
            'precio' => $this->precio
        ];
    }
}
```

En este punto se puede realizar una prueba de la API realizando una petición de tipo GET para obtener el listado de viandas y así comprobar que efectivamente el servicio responde.

## Creación del Frontend

Las rutas definidas para el frontend serán las siguientes:

* GET `/viandas`: Vista del listado de viandas cargadas.
* GET `/vianda`: Creación de una vianda.

### Creación de rutas

Dentro del archivo `routes/web.php` se deberán agregar la siguiente lineas:

```php
Route::get('/viandas', 'ViandasController@index')->name('viandas');
Route::get('/vianda', 'ViandasController@edit')->name('vianda');
```

### Creación de controlador para la vista

El controlador de la vista se crea de la siguiente manera:

```bash
php artisan make:controller ViandasController
```

Y quedara de la siguiente manera:

```php
<?php

namespace App\Http\Controllers;

use Illuminate\Http\Request;

class ViandasController extends Controller
{
    public function index()
    {
        return view('viandas.index');
    }

    public function edit()
    {
        return view('viandas.edit');
    }
}
```

### Creación de los templates

Para poder mantener los elementos comunes a todos las pantallas evitando repetición de código, se utilizara la herencia que propone Blade.

Dentro de la carpeta `resources/views/` se creara un archivo con el nombre `master.blade.php` y que contendrá el siguiente código:

```php
<!doctype html>
<html lang="{{ app()->getLocale() }}">
<head>
    <meta charset="utf-8">
    <meta http-equiv="X-UA-Compatible" content="IE=edge">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <title>WebApps de Atras Para Adelante</title>
    <meta name="csrf-token" content="{{ csrf_token() }}">
    <link href="{{ mix('css/app.css') }}" rel="stylesheet" type="text/css">
</head>
<body>
    <div id="app">
        <nav class="navbar navbar-expand-lg navbar-light bg-light">
              <a class="navbar-brand" href="#">EIP 2018</a>
              <button class="navbar-toggler" type="button" data-toggle="collapse" data-target="#navbarSupportedContent" aria-controls="navbarSupportedContent" aria-expanded="false" aria-label="Toggle navigation">
                <span class="navbar-toggler-icon"></span>
              </button>

              <div class="collapse navbar-collapse" id="navbarSupportedContent">
                <ul class="navbar-nav mr-auto">
                  <li class="nav-item active">
                    <a class="nav-link" href="/viandas">Viandas <span class="sr-only">(current)</span></a>
                  </li>
                </ul>
              </div>
            </nav>
        @yield('content')
    </div>
    <script src="{{ mix('js/app.js') }}"></script>
</body>
</html>
```

Para las pantallas correspondientes al CRUD de las viandas, se creara la carpeta `viandas` dentro de `resources/views/`. Una vez creada se crearan dos archivos, uno sera `index.blade.php` el cual mostrara el listado de viandas:

```php
@extends('master')

@section('content')
    <div class="container">
        <div class="row">
            <div class="col-md-12">
                <viandas></viandas>
            </div>
        </div>
    </div>
@endsection
```

Luego se creara el archivo `edit.blade.php` que se encargara de la creación (y edición) de las viandas.

```php
@extends('master')

@section('content')
    <div class="container">
        <div class="row">
            <div class="col-md-12">
                <vianda-form></vianda-form>
            </div>
        </div>
    </div>
@endsection
```

### Presets de Laravel

Laravel incluye múltiples tipos de presets que permiten incluir frameworks de frontend para utilizar sin necesidad de preocuparse por su inclusión en el proyecto. Para este caso en particular, vamos a añadir Bootstrap para poder trabajar con sus estilos. Este preset se incluye mediante el siguiente comando:

```bash
php artisan preset bootstrap
```

Luego de utilizar el preset de Bootstrap se debe realizar la instalacion de dependencias para que todo quede instalado:

```bash
npm install
```

Esto invocara al gestor de dependencias de **Node.js** para instalar todo lo necesario para el funcionamiento.

Para realizar la compilacion de todos los componentes del frontend de debe utilizar el siguiente comando:

```bash
npm run dev
```

Este comando realiza la integración de todos los frameworks en un único archivo de JavaScript y también compila un único archivo de estilos CSS.

## Implementación de las pantallas con VueJS

Dentro de las vistas anteriormente creadas, habia dos componentes incluidos

```php
<viandas></viandas>
<vianda-form></vianda-form>
```

Vue reemplazara estas marcas por el template correspondiente provisto por un archivo de tipo `.vue`.

Dentro de la carpeta `resources/js/components/` se deberán crear dos archivos correspondientes a los componentes para visualizar el listado y la edición respectivamente. Primeramente, el listado (`Viandas.vue`):

```vue
<template>
    <div>
        <div class="panel panel-default">
            <div class="panel-heading">
                <div class="float-left">
                    <h1>Viandas</h1>
                </div>
                <div class="float-right">
                    <div class="btn-group">
                        <a class="btn btn-outline-info" href="/vianda" role="button">Crear Vianda</a>
                    </div>
                </div>
            </div>
            <div class="panel-body">
                <div class="table-container">
                  <table id="mytable" class="table table-bordred table-striped">
                     <thead>
                       <th>Nombre</th>
                       <th>Descripción</th>
                       <th>Precio</th>
                       <th>Vegetariana</th>
                   </thead>
                   <tbody>
                    <tr v-for="vianda in viandas" v-if="viandas">
                      <td>{{vianda.nombre}}</td>
                      <td>{{vianda.descripcion}}</td>
                      <td>{{vianda.precio}}</td>
                      <td>{{vianda.vegetariana == 0 ? 'No' : 'Si'}}</td>
                  </tr>
                  <tr v-if="!viandas">
                      <td colspan="8">No hay registro !!</td>
                  </tr>
              </tbody>
          </table>
      </div>
  </div>
</div>
</div>
</template>

<script>
export default {

    data() {
        return {
            viandas: [],
            pageCount: 1,
            endpoint: 'api/viandas?page='
        };
    },

    created() {
        this.fetch();
    },

    methods: {
        fetch(page = 1) {
            axios.get(this.endpoint + page)
            .then(({data}) => {
                this.viandas = data.data;
                this.pageCount = data.meta.last_page;
            });
        },

        removeVianda(id) {
            this.viandas = _.remove(this.viandas, function (vianda) {
                return vianda.id !== id;
            });
        }
    }
}
</script>
```

El archivo de edicion (`ViandaForm.vue`) tendrá lo siguiente:

```vue
<template>
	<div>
		<div class="alert alert-success" v-if="saved">
			<strong>Success!</strong> Your vianda has been saved successfully.
		</div>

		<div class="well well-sm" id="vianda-form">
			<form class="form-horizontal" method="post" @submit.prevent="onSubmit">
				<div class="form-group">
					<label>Nombre</label>
					<input type="text" v-model="vianda.nombre" class="form-control input-sm" placeholder="Nombre de la vianda">
				</div>
				<div class="form-group">
					<label>Descripción</label>
					<textarea v-model="vianda.descripcion" class="form-control input-sm" placeholder="Descripción"></textarea>
				</div>
				<div class="form-group">
					<label>Precio</label>
					<input type="number" v-model="vianda.precio" class="form-control input-sm" placeholder="Precio de la Vianda">
				</div>
				<div class="form-check">
					<input class="form-check-input" type="checkbox" v-model="vianda.vegetariana">
					<label class="form-check-label">
						Vegetariana
					</label>
				</div>
				<button type="submit" class="btn btn-primary">Guardar</button>
			</form>
		</div>
	</div>
</template>

<script>
export default {

	data() {
		return {
			errors: [],
			saved: false,
			vianda: {
				nombre: null,
				descripcion: null,
				precio: 0,
				vegetariana: false
			}
		};
	},

	methods: {
		onSubmit() {
			this.saved = false;

			axios.post('api/viandas', this.vianda)
			.then(({data}) => this.setSuccessMessage())
			.catch(({response}) => this.setErrors(response));
		},

		setErrors(response) {
			this.errors = response.data.errors;
		},

		setSuccessMessage() {
			this.reset();
			this.saved = true;
		},

		reset() {
			this.errors = [];
			this.vianda = {nombre: null, descripcion: null, precio: 0, vegetariana: false};
		}
	}
}
</script>
```

### Seteo de la App

Dentro del archivo `resources/js/app.js` hay que agregar las siguientes lineas antes de la definicion de la `app`:

```javascript
Vue.component('viandas', require('./components/Viandas.vue'));
Vue.component('vianda-form', require('./components/ViandaForm.vue'));

Vue.component('paginate', require('vuejs-paginate'));
```

Para la paginación hay que instalar `vuejs-paginate` con el siguiente comando:

```bash
npm install vuejs-paginate --save 
```

Finalmente para desplegar el proyecto luego de cada cambio debe hacerse:

```bash
npm run dev
```