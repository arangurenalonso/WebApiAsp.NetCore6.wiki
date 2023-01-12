# Relación Uno a Muchos
![image](https://user-images.githubusercontent.com/69709834/212124561-8669db97-6d23-4ea6-8f5f-18f5feed94b6.png)

## **En la Clase Primaria**
<p> Cada vez que se genere una relación entre 2 clases se necesita crear 2 propiedades</p>

1. Definir la propiedad que va a hacer referencia a la llave primaria de la entidad que hace referencia 
  * Nomenclatura Llave foránea
    * [Nombre de la Clase a la cual estoy haciendo referencia]+Id
    * Ejm: public int StreamerId { get; set; } 
2. Definir la propiedad que represente al objeto de la entidad foranea
  * Las propiedad que representa a la entidad de la llave foránea debe ser virutal
    * public virtual Streamer? Streamer { get; set; }
  * Uso del 'virtual' en una propiedad o método, indica que puede ser sobreescrita por una clase derivada en el futuro


## **En la Clase Foranea**
<p> Cada vez que se genere una relación entre 2 clases se necesita crear 1 propiedades</p>

1. Definir la propiedad que represente a la colección de la Entidad de la Llave principal
  * Nomenclatura Llave principal en plura
    * Ejm: `public ICollection<Video> Videos { get; set; }` 
    * NOTA: ICollection:
      * Es una interface; es decir no está implementando a una colección, sino que se implementa al momento de la ejección del método
      * A futuro se puede transformar en un List, HasSet 

## Codigo
![image](https://user-images.githubusercontent.com/69709834/212152773-3a5781ea-6ec1-4882-a97c-5aa04d6a3a2a.png)
