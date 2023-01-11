# Definición
* Las clases modelo van a representar las entidades dentro de nuestra base de datos
# Implementar
* Crear carpeta Models
<p>Carpeta que va a almacenar todos los modelos de la aplicación</p>

![image](https://user-images.githubusercontent.com/69709834/210181643-03971296-e4d3-4199-abc7-ffdf372d989f.png)
* Crear clase Modelo
  * La tabla de la BD se va a llamar igual al nombre de la clase modelo
  * La clase debe ser pública
  * Nomenclatura nombre de clase
    1. Primera letra en mayuscula
    2. Nombre en singular
    * Ejm: Pelicula

* Definir las propiedades de la clase
  * shortcut -> prop + 2 veces tab
  * Relación con la BD
    1. Los nombres de los campos de la BD se va a llamar igual al nombre de las propiedades
    2. El tipo de dato del campo de la BD va a ser igual al tipo de dato especificado en la propiedad
    3. Las anotaciones especificadas de la clase DataAnnotations sirven para agregar restricciones a los campos como:
       * Para utilizar la clase se necesita importa la clase: using System.ComponentModel.DataAnnotations;
       * [Id] -> Indica que el campo es Llave primaria
       * [Required] -> Indica que el Campo es Not Null
  * Nomenclatura nombre propiedades
    1. Primera letra en mayuscula
    * Ejm: Id | Nombre 
  * Llave foránea
    1. Creo la propiedad que hace referencia a la tabla foránea
      * Nomenclatura nombre llave foránea; <Nombre Clase Foránea>+Id Ejm: StreamerId
        * public int StreamerId { get; set; } 
    2. Clase que represente a la entidad
    * Uso del 'virtual' en una propiedad o método, indica que puede ser sobreescrita por una clase derivada en el futuro
    * Las propiedad que representa a la entidad de la llave foránea debe ser virutal
      * public virtual Streamer? Streamer { get; set; }
  * NOTA: Por Convención EntityFramework al leer una propiedad Id automáticamente la toma como clave primaria; o si dentro del nombre de la propiedad tiene incluye el Id Ejm: StreamerId; esta clave primaria va a ser autoincremental.
  * NOTA: .Net6 te piden setear un valor por defecto para las propiedades o indicar que puede ser nula


```
namespace ApiPelicular.Models
{
    using System.ComponentModel.DataAnnotations;
    public class Streamer
    {
        public int Id { get; set; }
        public string Nombre { get; set; }=string.Empty;
        public string? Url { get; set; }
    }
}
```





















