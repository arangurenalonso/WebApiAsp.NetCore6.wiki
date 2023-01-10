# Definición
* Las clases modelo van a representar las entidades dentro de nuestra base de datos
# Implementar
* Crear carpeta Models
<p>Carpeta que va a almacenar todos los modelos de la aplicación</p>

![image](https://user-images.githubusercontent.com/69709834/210181643-03971296-e4d3-4199-abc7-ffdf372d989f.png)
* Crear clase Modelo
  * La tabla de la BD se va a llamar igual al nombre de la clase modelo
  * Convención para el nombre de la clase
    1. Primera letra en mayuscula 
    2. Nombre en singular
    3. El nombre no puede incluir tildes ni empezar en número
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
  * Convención para el nombre de las propiedades
    1. Primera letra en mayuscula
    * Ejm: Id | Nombre 

```
namespace ApiPelicular.Models
{
    using System.ComponentModel.DataAnnotations;

    public class Categoria
    {
        [Key]
        public int Id { get; set; }
        [Required]
        public string Nombre { get; set; }

        public DateTime FechaCreacion { get; set; }

    }
}
```





















