# Migas

**Migas** es un script que permite generar los archivos necesarios para desarrollar nuestro proyecto. Éste se ejecuta a través de la línea de comandos, en una consola o terminal, con el intérprete de php que tengas, tanto en Linux, MacOS y Windows (se debe llamar al ejecutable del php que tengas instalado)

Linux o MacOS:
~~~
$ php migas
~~~
Windows:
~~~
C:\path\to\php.exe migas
~~~

## Crear proyecto
Para comenzar nuestro proyecto o aplicación, utilizamos el comando `app::create`
~~~
$ php migas app::create
~~~
Con esto, se crearán los directorios correspondientes para empezar a desarrollar el proyecto

## Crear módulo
El comando para crear un módulo es `module::nombre_modulo`
~~~
$ php migas module::Usuarios
~~~
Se crea de esta manera el módulo **Usuarios**. Y la estructura de carpetas quedaría
~~~
app/
  Usuarios/
    assets/
      img/
      js/
      css/
      others/
    controllers/
    entities/
    libraries/
    views/
~~~

## Crear controlador
Para crear un controlador, ocupamos el comando `controller::nombre_modulo/nombre_controlador`
~~~
$ php migas controller::Usuarios/Listado
~~~
Así, estamos creando el controlador `Listado.php`, que se ubicaría dentro de la carpeta `controllers`, en el módulo **Usuarios**
~~~
/** Listado.php **/

class Listado extends \pan\Controller{

    public function __construct(){
        parent::__construct();
    }

}
~~~

También, podemos indicar los métodos(actions), separados por coma(,), que tendrá nuestro controlador, agregando el parámetro `actions::action1,action2[,actionN]`
~~~
$ php migas controller::Usuarios/Registro actions::index,guardarRegistro
~~~
Esto, crearía el controlador `Registro.php` con los métodos `index()` y `guardarRegistro()`
~~~
/** Listado.php **/

class Listado extends \pan\Controller{

    public function __construct(){
        parent::__construct();
    }

    public function index(){/** code **/}

    public function guardarRegistro(){/** code **/}

}
~~~
Si deseas que el controlador se cree con un comentario inicial, debes agregar el parámetro `comment` y un texto, entre comillas:
~~~
$ php migas controller::Usuarios/InformacionUsuario comment::"Este controlador maneja la informacion de los usuarios"
~~~
Y el controlador se crearía como:
~~~
<?php
/** Este controlador maneja la informacion de los usuarios **/

class InformacionUsuario extends \pan\Controller{
    
    public function __construct(){
        parent::__construct();
    }
}
~~~