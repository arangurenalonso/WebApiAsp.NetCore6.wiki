# Sobre el controlador
##  Definición
  * Clase que agrupa un conjunto de EndPoints de un recurso específico.
    * Recurso -> Entidad de nuestra base de datos ejemplo: Autor, Libro, Comentario, Usuario
  * Los controladores por convención van en una carpeta Controllers
  * Nomenclatura del Controlador -> [NombreRecursoPlural]+Controller Ejm: AutoresController

![image](https://user-images.githubusercontent.com/69709834/196553764-d5c22571-0d61-4173-99e3-3ac08e5c67ea.png)

## Responsabilidad del controlador
  * Recibir peticiones HTTP realizadas hacia nuestra web api
  * Coordinar el procesamiento de dicha petición

## Implementar Controllador WebApi
  *  Para aplicación WebApi donde no haya vistas, debemos configurar el método de extensión AddControllers() en el service
     * El método se agregar en la clase StartUp o Program dependiendo de la configuración que se tenga.
     * El método AddController registra todo lo que se necesita para el desarrollo de API web. 
       * Controllers 
       * Model Binding
       * API Explorer
       * Authorization
       * CORS
       * Validations
       * Formatter Mapping
```
namespace WebApiAutores
{
    public class Startup
    {
        public void ConfigureServices(IServiceCollection services)
        {
            services.AddControllers();
        }
}
```
  * En .net7 y .net6 la implementación se realiza en el archivo Program.cs

```
var builder = WebApplication.CreateBuilder(args);

builder.Services.AddControllers();

var app = builder.Build();

app.UseHttpsRedirection();

app.UseAuthorization();

app.MapControllers();

app.Run();

```

##  Estructura básica para una clase Controller

1. ControllerBase: Clase que extiende los controladores para que sea considerada como Controlador para ApiRest.
2. [ApiController]: Decorador que permite realizar validaciones automáticas respecto a la data recibida en nuestor controlador
3. [Route("api/autores")] 
    * Decorador que define la ruta con la que va a ser invocada el controlador
    * Por convención el nombre de la ruta del controlador  se define como api/[NombreRecursoPlural]
            Ejm:api/autores
    * [Route("api/[controller]")] -> ASP.Net Core, Reemplaza [controller] por el prefijo del nombre del archivo del controlador; es decir si se llama el archivo AutoresController, la ruta quedaria como api/Autores
4. Decoradores para definir los métodos HTTP; cada decorador representar un método HTTP; Entre los principales decoradores tenemos
    1. [HttpGet]    -> Obtener registro
    2. [HttpPost]   -> Crear registro
    3. [HttpPut]    -> Actualizar registro
    4. [HttpDelete] -> Eliminar registro

```
namespace WebApiAutores.Controllers
{ 
    [ApiController]
    [Route("api/[controller]")]
    public class AutoresController : ControllerBase 
    {
        [HttpGet]
        async public Task<ActionResult<List<Autor>>> Get()
        {
           ...codigo
        }        
        [HttpPost]
        async public Task<ActionResult> Post(Autor autor)
        {
            ...codigo
        }
        [HttpPut("{id:int}")]
        async public Task<ActionResult> Put([FromBody]Autor autor,[FromRoute] int id)
        {
           ...codigo
        }
        [HttpDelete("{id:int}")]
        async public Task<ActionResult> Delete( int id)
        {
           ...codigo
        }

    }
}
```
# Reglas de Ruteo
  * Permite Mapear una ruta con un EndPoint; Los controladores usan el [middleware] de enrutamiento para buscar coincidencias con la Ruta de las solicitudes entrante y el método HTTP de la petición
  * Cuando hacemos una petición HTTP hacia nuestro WebApi, ASP.Net Core sabe que endpoint ejecutar mediante la ruta y el método definido por el cliente.
    * EndPoint -> Método de un controlador
      *  Método de un controlador que se ejecuta en respuesta a una petición HTTP realizada por el cliente hacia la ruta definida por el controlador
    * Método HTTP [Get, Post, Put, Delete, etc].
  * Ejemplo: Si el cliente ha hecho una petición get hacia la ruta api/Autores se ejecuta el siguiente endpoint
    * Ruta: Segmento de URL posterior al dominio
          
![image](https://user-images.githubusercontent.com/69709834/196556748-1520d1eb-97a8-4f8e-8ec7-688082bf50a1.png)
## Ruta por defecto (Ruta del controlador)

* La ruta por defecto es la definida en el decorador [Route("api/autores")] del controlador
* Si queremos usar la ruta del controlador directamente, no se especifica el segmento de ruta en el decorador del método 

![image](https://user-images.githubusercontent.com/69709834/197001159-66363fb0-2376-4426-8732-54837fa1ce5f.png)

## Anexar un segmento de URL al Api 

* Agregar a la ruta del controlador un segmento de URL adicional
    * El segmento de la URL se agrega dentro de decorador del método HTTP Ejm: [HttpGet("first")].

![image](https://user-images.githubusercontent.com/69709834/196992953-f087c594-d61d-4a9d-a399-061c54aa2d8b.png)
    
## Invocar un endpoint con varias rutas
  * Para invocar un endpoint por varias rutas, se debe de decorar el endpoint con el método HTTP a usar las veces que se requiera, tener en cuenta que se deben de diferenciar cada uno

![image](https://user-images.githubusercontent.com/69709834/197589403-bacc6c19-7480-4850-b897-16eb9e4b78fe.png)

## Sobreescribir segmento de ruta

* Para cambiar el segmento de URL se debe de agregar el "/" previo a la definición de la ruta en el decorador del método HTTP

![image](https://user-images.githubusercontent.com/69709834/197002660-faf25266-1ab4-408d-96bf-6b4ab19a2aef.png)

  * No puedes tener 2 endpoint que responden al mismo método Http con la misma ruta; es decir, si dentro del controlador tenemos varios endpoints que responden a un mismo método http debemos diferencialos:
    * Sobreescribiendo la ruta por otra
    * Anexar un segmento de ruta, a la ruta base del controlador definida en el decorador [Route("api/[controller]"), puede ser con una variable o con un texto definido
![image](https://user-images.githubusercontent.com/69709834/197237323-3451c611-7dd8-4bb0-a2db-98bfa0696074.png)

# Variables de Ruta (PathParams)
## Definir un PathParam
* La definición de una variable de ruta (PathParm) se realiza en el segmento de ruta, puede ser en:
  * En la definición de ruta del controlador 
  * En la definición de ruta del endpoint 
* Pasos para definir una variable de ruta
  1. Colocamos entre llaves el nombre de la variable. 
      * En el caso que se quisiera tener rutas más específicas por tipo de dato (restringir por tipo de dato), debemos especificar el tipo de dato que va a recibir; para ello, en la ruta seguido del nombre de la variable de ruta agregamos el operador ':' y luego definimos el tipo de dato 
  2. Además en el método; definimos un parámetro para que reciba dicha variable, este parámetro debe tener el mismo nombre que el nombre definido para el PathParam en el paso anterior

![image](https://user-images.githubusercontent.com/69709834/197212616-cbdf779b-5b8d-4522-819a-590e908d41d4.png)

## Mandar Varios PathParams
<p>Para mandar varios parametros deben estar separados por un '/' .</p>      

![image](https://user-images.githubusercontent.com/69709834/197218380-2b6d8471-d690-43e6-b56d-6de8fe23dc34.png)

## PathParams Opcional
<p>Para hacer un parámetro de ruta opcional se colocal el signo de interrogación '?' al final de la definición de la ruta.</p>

```
namespace WebApiAutores.Controllers
{ 
    [ApiController]
    [Route("api/[controller]")]
    public class AutoresController : ControllerBase 
    {
        [HttpGet]
        [HttpGet("{param1}/{param2?}")] 
        async public Task<ActionResult<List<Autor>>> Get(string param1, string param2)
        {
           ...codigo
        }      
    }
}
```

## PathParam con valor por defecto
<p>Coloco el signo igual y lo igualo a la variable de ruta.</p>

```
namespace WebApiAutores.Controllers
{ 
    [ApiController]
    [Route("api/[controller]")]
    public class AutoresController : ControllerBase 
    {
        [HttpGet]
        [HttpGet("{param1}/{param2=Claudia}")] 
        async public Task<ActionResult<List<Autor>>> Get(string param1, string param2)
        {
           ...codigo
        }      
    }
}
```

# Tipos de Datos de Retorno
## Tipo Especifico
<p>Permite retornar un tipo específico como: string, int, Autor, Libro, etc. es decir cualquier tipo de dato que no sea ActionResult ni IActionResult</p>

```
namespace WebApiAutores.Controllers
{ 
    [ApiController]
    [Route("api/[controller]")]
    public class AutoresController : ControllerBase 
    {
        [HttpGet]
        async public Task<List<Autor>> Get()
        {
           ...codigo
        }      
    }
}
```

## IActionResult 
<p>Solo puede retornar clases que implemente la clase ActionResult ejemplo Ok(), NotFound(),return BadRequest(), etc.</p>

* No puedes controlar el tipo de dato de retorno, solo se especifica el estado

```
namespace WebApiAutores.Controllers
{ 
    [ApiController]
    [Route("api/[controller]")]
    public class AutoresController : ControllerBase 
    {
        [HttpGet]
        async public Task<IActionResult> Get()
        {
           ...codigo;
        }      
    }
}
```

## ActionResult<T> 
<p>Permite retonar un tipo específico de dato o cualquier clases que sea derivada de IActionResult/ActionResult </p>

* De preferencia utilizar este tipo de retorno; por la flexibilidad que tiene.

```
namespace WebApiAutores.Controllers
{ 
    [ApiController]
    [Route("api/[controller]")]
    public class AutoresController : ControllerBase 
    {
        [HttpGet]
        async public Task<ActionResult<List<Autor>>> Get()
        {
           ...codigo;
        }      
    }
}
```

# ModelBinding
<p>Permite mapear datos de una petición Http a los parametros de un endpoint</p>

<p>Utilizamos decoradores para especificar de donde voy a mapear (obtener) los datos de la petición</p>

## FromRoute
<p>Mapea las variables de ruta</p>

```
namespace WebApiAutores.Controllers
{ 
    [ApiController]
    [Route("api/[controller]")]
    public class AutoresController : ControllerBase 
    {
        [HttpGet("{id:int}")]
        async public Task<ActionResult<List<Autor>>> Get([FromRoute] int id)
        {
           ...codigo;
        }      
    }
}
```
## FromQuery
<p>Mapea los QueryParams especificado</p>

<p>Desde un queryparam https://localhost:7092/api/Autores?nombre=Alonso,</p>

```
namespace WebApiAutores.Controllers
{ 
    [ApiController]
    [Route("api/[controller]")]
    public class AutoresController : ControllerBase 
    {
        [HttpGet]
        async public Task<ActionResult<List<Autor>>> Get([FromQuery] string? nombre)
        {
           ...codigo;
        }      
    }
}
```
## FromBody
<p>Mapea el Json Pasado desde el body</p>

```
namespace WebApiAutores.Controllers
{ 
    [ApiController]
    [Route("api/[controller]")]
    public class AutoresController : ControllerBase 
    {
        [HttpPut("{id:int}")]
        async public Task<ActionResult> Put([FromRoute] int id,[FromBody]Autor autor)
        {
           ...codigo;
        }      
    }
}
```
## FromHeader 
<p>Mapea las variables desde la cabecera de la petición como authorization </p>

```
namespace WebApiAutores.Controllers
{ 
    [ApiController]
    [Route("api/[controller]")]
    public class AutoresController : ControllerBase 
    {
        [HttpGet]
        async public Task<ActionResult<List<Autor>>> Get([FromHeader] authorization)
        {
           ...codigo;
        }      
    }
}
```
## FromForm 
<p>Mapea las variables definidas como el tipo de contenido application/x-www-url-formencoded</p>

<p>Se utiliza cuando querramos recibir archivos desde nuestros clientes Img, Pdf, Word, etc</p>

```
namespace WebApiAutores.Controllers
{ 
    [ApiController]
    [Route("api/[controller]")]
    public class AutoresController : ControllerBase 
    {
        [HttpPost]
        async public Task<ActionResult> Post([FromBody]Autor autor,[FromForm] img)
        {
           ...codigo;
        }      
    }
}
```

## Especficar que tipo de dato va a devolver el controlador

```        
        [HttpGet]
        [ProducesResponseType(StatusCodes.Status403Forbidden)]
        [ProducesResponseType(StatusCodes.Status200OK)]
        [ProducesResponseType(StatusCodes.Status400BadRequest)]
        [ProducesResponseType(StatusCodes.Status404NotFound)]
        async public Task<ActionResult<List<Autor>>> Get()
            ...codigo;
        }
```