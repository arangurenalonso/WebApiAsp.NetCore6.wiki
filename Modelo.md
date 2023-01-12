# Definición
* Las clases modelo van a representar las entidades dentro de nuestra base de datos
# Implementar
* Crear carpeta Models
<p>Carpeta que va a almacenar todos los modelos de la aplicación</p>

![image](https://user-images.githubusercontent.com/69709834/210181643-03971296-e4d3-4199-abc7-ffdf372d989f.png)
## Clase Modelo o Entidad
  * La tabla de la BD se va a llamar igual al nombre de la clase modelo
  * Nomenclatura nombre de clase
    1. Primera letra en mayuscula
    2. Nombre en singular
    * Ejm: Pelicula

## Propiedades de la clase Modelo
  * shortcut -> prop + 2 veces tab
  * Relación con la BD
    1. Los nombres de los campos de la BD se va a llamar igual al nombre de las propiedades
    2. El tipo de dato del campo de la BD va a ser igual al tipo de dato especificado en la propiedad
    3. Las anotaciones especificadas de la clase DataAnnotations sirven para agregar restricciones a los campos como:
       * Para utilizar la clase se necesita importa la clase: using System.ComponentModel.DataAnnotations;
       * [Id] -> Indica que el campo es Llave primaria
       * [Required] -> Indica que el Campo es Not Null
  * Nomenclatura propiedades
    1. Primera letra en mayuscula
    * Ejm: Id | Nombre 
* NOTA: Por Convención EntityFramework al leer una propiedad Id automáticamente la toma como clave primaria; o si dentro del nombre de la propiedad tiene incluye el Id Ejm: StreamerId; esta clave primaria va a ser autoincremental.
* NOTA: .Net6 te piden setear un valor por defecto para las propiedades o indicar que puede ser nula

## Llave foránea
![image](https://user-images.githubusercontent.com/69709834/212124561-8669db97-6d23-4ea6-8f5f-18f5feed94b6.png)


* **En la Clase Primaria**
<p> Cada vez que se genere una relación entre 2 clases se necesita crear 2 propiedades</p>

1. Definir la propiedad que va a hacer referencia a la llave primaria de la entidad que hace referencia 
  * Nomenclatura Llave foránea
    * [Nombre de la Clase a la cual estoy haciendo referencia]+Id
    * Ejm: public int StreamerId { get; set; } 
2. Definir la propiedad que represente al objeto de la entidad foranea
  * Las propiedad que representa a la entidad de la llave foránea debe ser virutal
    * public virtual Streamer? Streamer { get; set; }
  * Uso del 'virtual' en una propiedad o método, indica que puede ser sobreescrita por una clase derivada en el futuro


* **En la Clase Foranea**
<p> Cada vez que se genere una relación entre 2 clases se necesita crear 1 propiedades</p>

1. Definir la propiedad que represente a la colección de la Entidad de la Llave principal
  * Nomenclatura Llave principal en plura
    * Ejm: `public ICollection<Video> Videos { get; set; }` 
    * NOTA: ICollection:
      * Es una interface; es decir no está implementando a una colección, sino que se implementa al momento de la ejección del método
      * A futuro se puede transformar en un List, HasSet 

![image](https://user-images.githubusercontent.com/69709834/212152773-3a5781ea-6ec1-4882-a97c-5aa04d6a3a2a.png)
















