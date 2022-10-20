* Que es?
  * Clase que agrupa un conjunto de EndPoints de un recurso específico.
    * Recurso -> Entidad de nuestra base de datos ejemplo: Autor, Libro, Comentario, Usuario
  * Los controladores por convención van en una carpeta Controllers
  * Nomenclatura del Controlador -> [NombreRecursoPlural]+Controller Ejm: AutoresController

![image](https://user-images.githubusercontent.com/69709834/196553764-d5c22571-0d61-4173-99e3-3ac08e5c67ea.png)

* Responsabilidad del controlador
  * Recibir peticiones HTTP realizadas hacia nuestra web api
  * Coordinar el procesamiento de dicha petición

* Enrutado de Controladores
  * Permite Mapear una ruta con un EndPoint; Los controladores usan el [middleware] de enrutamiento para buscar coincidencias con las direcciones URL de las solicitudes entrantes y asignarlas a [acciones]
  * Cuando hacemos una petición HTTP hacia nuestro WebApi, ASP.Net Core sabe que endpoint ejecutar mediante la ruta y el método definido por el cliente.
    * EndPoint -> Método de un controlador
      *  Método de un controlador que se ejecuta en respuesta a una petición HTTP realizada por el cliente hacia la ruta definida por el controlador
    * Método HTTP [Get, Post, Put, Delete, etc].
  * Ejemplo: Si el cliente ha hecho una petición get hacia la ruta api/Autores se ejecuta el siguiente endpoint
          
![image](https://user-images.githubusercontent.com/69709834/196556748-1520d1eb-97a8-4f8e-8ec7-688082bf50a1.png)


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
  * Estructura básica para una clase Controller
    1. Extender de ControllerBase: Para que una clase sea considerada como Controlador para ApiRest.
    2. [ApiController]: Decorador que permite realizar validaciones automáticas respecto a la data recibida en nuestor controlador
    3. [Route("api/autores")] 
       * Decorador que define la ruta con la que va a ser invocada el controlador
       * Por convención el nombre de la ruta del controlador  se define como api/[NombreRecursoPlural]
            Ejm:api/autores
       * [Route("api/[controller]")] -> ASP.Net Core, Reemplaza [controller] por el prefijo del nombre del archivo del controlador; es decir si se llama el archivo AutoresController, la ruta quedaria como api/Autores
```
using Microsoft.AspNetCore.Mvc;
using Microsoft.EntityFrameworkCore;

namespace WebApiAutores.Controllers
{
   [ApiController]
   [Route("api/[controller]")]
   public class AutoresController : ControllerBase 
   {
       ...Codigo
   }
}
```

* Decoradores para definir los métodos HTTP
  * Cada decorador va a representar un método HTTP; Entre los principales decoradores tenemos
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
  * Anexar un segmento de URL al Api (Agregar a la ruta del controlador un segmento de URL)
    * El segmento de la URL se agrega dentro de decorador del método HTTP Ejm: [HttpGet("first")].
      * la Ruta para invocar al EndPoint sería /api/Autores/first 

![image](https://user-images.githubusercontent.com/69709834/196992953-f087c594-d61d-4a9d-a399-061c54aa2d8b.png)

      * NOTA: En el caso que no se especifique una segmento adicional de URL, para invocar el EndPoint sería a travez de la ruta del controlador; en este caso /api/Autores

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
    }
}
```
  * Un EndPoint puede ser invocado por varias rutas; en este caso pued eser invocado por
    * /api/Autores/first
    * /api/Autores/primero
```
[HttpGet("first")]
[HttpGet("primero")]
async public Task<ActionResult<Autor>> GetFirstAutor()
{
    ...codigo
}
```

  * No puedes tener 2 endpoint que responden al mismo método Http con la misma ruta


        Ejm: [HttpGet("first")] ->api/autores/first
        > Nota:
            # [HttpGet]             => Si no colocamos parentecis 
                                       heredo la ruta del controlador  
                                       resultado: api/autores
            # [HttpGet("first")]    => Si agregamos un texto dentro de los parenticis 
                                       concatenamos el texto a la ruta del controlador
                                       resultado: api/autores/first
            # [HttpGet("/first")]   => Si agregamos un texto en el parenticis precedida por un /
                                       sobreescribimos la ruta
                                       resultado: first
        


  * 
  * 
  * 


  * 


     -> 
    -> Variables de Ruta
        # PathParams 
          > Agregar variable definiendolo como un segmento de URL colocado entre llaves y agregando el tipo de dato
          > Dentro de los parametros del método definimos un parametro con el mismo nombre de la variable de ruta
          Ejm:
            [HttpDelete("{id:int}")] async public Task<ActionResult> Delete( int id)
          > Mandar Varios parametros: Para mandar varios parametros deben estar separador por /
          Ejm:
            [HttpGet("{id:int}/{param2}")] async public Task<ActionResult<Autor>> FindById(int id,string param2)
          > Variable opcional: Coloco el signo de interrogación
          Ejm:
            [HttpGet("{id:int}/{param2?}")] async public Task<ActionResult<Autor>> FindById(int id,string? param2)
          > Variable con valor por defecto: Coloco el signo igual y lo igualo a la variable de ruta
          Ejm:
            [HttpGet("{id:int}/{param2=persona}")] async public Task<ActionResult<Autor>> FindById(int id,string? param2)
    -> Tipos de datos de retorno
        # Tipo Especifico: Cualquier tipo de dato que no sea ActionResult ni IActionResult
            public List<Autor> Get(){}
        # ActionResult<T> -> De Preferencia para retornar el tipo de dato que deseo
            async public Task<ActionResult<List<Autor>>> Get()
        # IActionResult -> Solo puede retornar cualquier cosa que implemente IActionResult ejemplo Ok(autor)
            async public IActionResult Get()
        Nota: NotFound(), Ok(), etc heredan de ActionResult

    -> ModelBinding
        > Permite mapear datos de una petición Http a los parametros de un endpoint
            Ejm:
                [HttpPut("{id:int}")] async public Task<ActionResult> Put(Autor autor, int id)
        > Especificar de donde voy a mapear los datos; 
            # FromBody=> Cuerpo de la petición
            # FromRoute=> Como variable de ruta https://localhost:7092/api/Autores/Alonso
                Ejm:
                    [HttpPut("{id:int}")] async public Task<ActionResult> Put([FromBody]Autor autor,[FromRoute] int id)
            # FromQuery=> Desde un queryparam https://localhost:7092/api/Autores?nombre=Alonso, 
                Ejm:
                    [HttpGet] async public Task<ActionResult<List<Autor>>> Get([FromQuery] string? nombre)
            # FromHeader => Desde la cabecera de la petición como authorization
            # FromServices => Desde un service interno
            # FromForm => Cuando viene con el tipo de contenido application/x-www-url-formencoded;
                        Se utiliza cuando querramos recibir archivos desde nuestros clientes Img, Pdf, Word, etc

    Principio Solid -> Responsabilidad Única


    RESPONSABILIDAD DEL SERVICE
        > Logica de negocio 

    REPONSABILIDAD DLE REPOSITORY
        > Realizar transacciones con la BD 

     */