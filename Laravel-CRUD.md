# Desarrollo de un CRUD completo en Laravel

> Basado en [CÓMO CREAR UN CRUD EN LARAVEL 5.5 DESDE CERO](https://www.ecodeup.com/como-crear-un-crud-en-laravel-5-5-desde-cero/)

1. [Instalación de Laravel](#instalación-de-laravel)
2. [Creación de la Migración](#creación-de-la-migración)
3. [Creación del Modelo](#creación-del-modelo)
4. [Creación del Controlador](#creación-del-controlador)
5. [Creación de Rutas](#creación-de-rutas)
6. [Creación de Vistas](#creación-de-vistas)


## Instalación de Laravel

### Creación del proyecto
```bash
composer create-project laravel/laravel=5.5 GestorViandas
```

### Configuración de la Base de Datos
```bash
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=YOUR-DATABASE-NAME
DB_USERNAME=DATABASE-USERNAME
DB_PASSWORD=DATABASE-USER-PASSWORD
```

## Creación de la migración
```bash
php artisan make:migration create_viandas_table
```

### Edición de la migración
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
            $table->decimal('precio',5,2);
            $table->boolean('vegetariana');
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

### Ejecutar la migración
```bash
php artisan migrate
```

## Creación del Modelo
```bash
php artisan make:model Vianda
```

### Edición del Modelo
En la carpeta `app` del proyecto, editamos el archivo `Vianda.php`
```php
<?php

namespace App;

use Illuminate\Database\Eloquent\Model;

class Vianda extends Model
{
    //
     protected $fillable = ['nombre', 'descripcion', 'precio','vegetariana'];
}
```

## Creación del Controlador

```bash
php artisan make:controller ViandaController --resource
```
En la carpeta `app/Http/Controllers` se generó un nuevo archivo `ViandaController.php`

### Edición del Controlador
```php
<?php

namespace App\Http\Controllers;

use Illuminate\Http\Request;
use App\Vianda;

class ViandaController extends Controller
{
    /**
     * Display a listing of the resource.
     *
     * @return \Illuminate\Http\Response
     */
    public function index()
    {
        //
        $viandas = Vianda::orderBy('id','DESC')->paginate(3);
        return view('vianda.index',compact('viandas')); 
    }

    /**
     * Show the form for creating a new resource.
     *
     * @return \Illuminate\Http\Response
     */
    public function create()
    {
        //
        return view('vianda.create');
    }

    /**
     * Store a newly created resource in storage.
     *
     * @param  \Illuminate\Http\Request  $request
     * @return \Illuminate\Http\Response
     */
    public function store(Request $request)
    {
        //
        $this->validate($request,[
        	'nombre'=>'required', 
        	'descripcion'=>'required', 
        	'precio'=>'required', 
        	'vegetariana'=>'required'
        ]);
        Vianda::create($request->all());
        return redirect()->route('vianda.index')->with('success','Vianda creada satisfactoriamente');
    }

    /**
     * Display the specified resource.
     *
     * @param  int  $id
     * @return \Illuminate\Http\Response
     */
    public function show($id)
    {
        $viandas = Vianda::find($id);
        return  view('vianda.show',compact('viandas'));
    }

    /**
     * Show the form for editing the specified resource.
     *
     * @param  int  $id
     * @return \Illuminate\Http\Response
     */
    public function edit($id)
    {
        //
        $vianda = Vianda::find($id);
        return view('vianda.edit',compact('vianda'));
    }

    /**
     * Update the specified resource in storage.
     *
     * @param  \Illuminate\Http\Request  $request
     * @param  int  $id
     * @return \Illuminate\Http\Response
     */
    public function update(Request $request, $id)    {
        //
        $this->validate($request,[ 
        	'nombre'=>'required', 
        	'descripcion'=>'required', 
        	'precio'=>'required',
        	'vegetariana' => 'required'
        ]);

        Vianda::find($id)->update($request->all());
        return redirect()->route('vianda.index')->with('success','Vianda actualizada satisfactoriamente');

    }

    /**
     * Remove the specified resource from storage.
     *
     * @param  int  $id
     * @return \Illuminate\Http\Response
     */
    public function destroy($id)
    {
        //
        Vianda::find($id)->delete();
        return redirect()->route('vianda.index')->with('success','Vianda eliminada satisfactoriamente');
    }
}
```

## Creación de Rutas
```php
<?php

/*
|--------------------------------------------------------------------------
| Web Routes
|--------------------------------------------------------------------------
|
| Here is where you can register web routes for your application. These
| routes are loaded by the RouteServiceProvider within a group which
| contains the "web" middleware group. Now create something great!
|
*/

Route::resource('vianda', 'ViandaController');
```

## Creación de Vistas

Vamos a `/resources/views/` y creamos una nueva carpeta llamada `layouts` y dentro de esta carpeta creamos el archivo `layout.blade.php`, este archivo tiene la plantilla del proyecto.
```php
<!DOCTYPE html>
<html lang="es">
<head>
	<meta charset="utf-8">
	<meta name="viewport"
	content="width=device-width, initial-scale=1, user-scalable=yes">
	<link href="https://maxcdn.bootstrapcdn.com/bootstrap/3.3.6/css/bootstrap.min.css" rel="stylesheet">
	<script src="https://maxcdn.bootstrapcdn.com/bootstrap/3.3.6/js/bootstrap.min.js"></script>
</head>
<body>

	<div class="container-fluid" style="margin-top: 100px">

		@yield('content')
	</div>
	<style type="text/css">
	.table {
		border-top: 2px solid #ccc;

	}
</style>
</body>
</html>
```
### Vistas individuales

Posteriormente en la ruta `/resources/views/` creamos una nueva carpeta llamada `vianda` que va contener las vistas (index, create, show, edit). Dentro de esta carpeta creamos el archivo `index.blade.php` como se muestra a continuación:
```php
@extends('layouts.layout')
@section('content')
<div class="row">
  <section class="content">
    <div class="col-md-8 col-md-offset-2">
      <div class="panel panel-default">
        <div class="panel-body">
          <div class="pull-left"><h3>Listado de Viandas</h3></div>
          <div class="pull-right">
            <div class="btn-group">
              <a href="{{ route('vianda.create') }}" class="btn btn-info" >Crear Vianda</a>
            </div>
          </div>
          <div class="table-container">
            <table id="mytable" class="table table-bordred table-striped">
             <thead>
               <th>Nombre</th>
               <th>Descripción</th>
               <th>Precio</th>
               <th>Vegetariana</th>
               <th>Editar</th>
               <th>Eliminar</th>
             </thead>
             <tbody>
              @if($viandas->count())  
              @foreach($viandas as $vianda)  
              <tr>
                <td>{{$vianda->nombre}}</td>
                <td>{{$vianda->descripcion}}</td>
                <td>{{$vianda->precio}}</td>
                <td>{{$vianda->vegetariana}}</td>
                <td><a class="btn btn-primary btn-xs" href="{{action('ViandaController@edit', $vianda->id)}}" ><span class="glyphicon glyphicon-pencil"></span></a></td>
                <td>
                  <form action="{{action('ViandaController@destroy', $vianda->id)}}" method="post">
                   {{csrf_field()}}
                   <input name="_method" type="hidden" value="DELETE">

                   <button class="btn btn-danger btn-xs" type="submit"><span class="glyphicon glyphicon-trash"></span></button>
                 </td>
               </tr>
               @endforeach 
               @else
               <tr>
                <td colspan="8">No hay registro !!</td>
              </tr>
              @endif
            </tbody>

          </table>
        </div>
      </div>
      {{ $viandas->links() }}
    </div>
  </div>
</section>

@endsection
```

Archivo `create.blade.php`
```php
@extends('layouts.layout')
@section('content')
<div class="row">
	<section class="content">
		<div class="col-md-8 col-md-offset-2">
			@if (count($errors) > 0)
			<div class="alert alert-danger">
				<strong>Error!</strong> Revise los campos obligatorios.<br><br>
				<ul>
					@foreach ($errors->all() as $error)
					<li>{{ $error }}</li>
					@endforeach
				</ul>
			</div>
			@endif
			@if(Session::has('success'))
			<div class="alert alert-info">
				{{Session::get('success')}}
			</div>
			@endif

			<div class="panel panel-default">
				<div class="panel-heading">
					<h3 class="panel-title">Crear Vianda</h3>
				</div>
				<div class="panel-body">					
					<div class="table-container">
						<form method="POST" action="{{ route('vianda.store') }}"  role="form">
							{{ csrf_field() }}
							<div class="row">
								<div class="col-xs-6 col-sm-6 col-md-6">
									<div class="form-group">
										<input type="text" name="nombre" id="nombre" class="form-control input-sm" placeholder="Nombre de la vianda">
									</div>
								</div>
							</div>
							<div class="form-group">
								<textarea name="descripcion" class="form-control input-sm" placeholder="Descripción"></textarea>
							</div>
							<div class="row">
								<div class="col-xs-6 col-sm-6 col-md-6">
									<div class="form-group">
										<input type="text" name="precio" id="precio" class="form-control input-sm" placeholder="Precio de la Vianda">
									</div>
								</div>
								<div class="col-xs-6 col-sm-6 col-md-6">
									<div class="form-group">
										<input type="text" name="vegetariana" id="vegetariana" class="form-control input-sm" placeholder="">
									</div>
								</div>
							</div>
							<div class="row">

								<div class="col-xs-12 col-sm-12 col-md-12">
									<input type="submit"  value="Guardar" class="btn btn-success btn-block">
									<a href="{{ route('vianda.index') }}" class="btn btn-info btn-block" >Atrás</a>
								</div>	

							</div>
						</form>
					</div>
				</div>

			</div>
		</div>
	</section>
	@endsection
```

Archivo `edit.blade.php`
```php
@extends('layouts.layout')
@section('content')
<div class="row">
	<section class="content">
		<div class="col-md-8 col-md-offset-2">
			@if (count($errors) > 0)
			<div class="alert alert-danger">
				<strong>Error!</strong> Revise los campos obligatorios.<br><br>
				<ul>
					@foreach ($errors->all() as $error)
					<li>{{ $error }}</li>
					@endforeach
				</ul>
			</div>
			@endif
			@if(Session::has('success'))
			<div class="alert alert-info">
				{{Session::get('success')}}
			</div>
			@endif

			<div class="panel panel-default">
				<div class="panel-heading">
					<h3 class="panel-title">Crear Vianda</h3>
				</div>
				<div class="panel-body">					
					<div class="table-container">
						<form method="POST" action="{{ route('vianda.update',$vianda->id) }}"  role="form">
							{{ csrf_field() }}
							<input name="_method" type="hidden" value="PATCH">
							<div class="row">
								<div class="col-xs-6 col-sm-6 col-md-6">
									<div class="form-group">
										<input type="text" name="nombre" id="nombre" class="form-control input-sm" value="{{$vianda->nombre}}">
									</div>
								</div>
							</div>

							<div class="form-group">
								<textarea name="descripcion" class="form-control input-sm"  placeholder="Descripción">{{$vianda->descripcion}}</textarea>
							</div>
							<div class="row">
								<div class="col-xs-6 col-sm-6 col-md-6">
									<div class="form-group">
										<input type="text" name="precio" id="precio" class="form-control input-sm" value="{{$vianda->precio}}">
									</div>
								</div>
								<div class="col-xs-6 col-sm-6 col-md-6">
									<div class="form-group">
										<input type="text" name="vegetariana" id="vegetariana" class="form-control input-sm" value="{{$vianda->vegetariana}}">
									</div>
								</div>
							</div>
							<div class="row">

								<div class="col-xs-12 col-sm-12 col-md-12">
									<input type="submit"  value="Actualizar" class="btn btn-success btn-block">
									<a href="{{ route('vianda.index') }}" class="btn btn-info btn-block" >Atrás</a>
								</div>	

							</div>
						</form>
					</div>
				</div>

			</div>
		</div>
	</section>
	@endsection
```

**Nota**: Para ejecutar el proyecto debes poner en tu navegador `localhost/nombre-proyecto/vianda` y tener levantado el servidor (XAMPP, WAMP etc.). Esto también se puede hacer con el comando `php artisan serve`