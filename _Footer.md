# Relación Muchos a muchos
![image](https://user-images.githubusercontent.com/69709834/195140029-6a468830-710b-4529-95c5-9b55ea3efe72.png)
## Paso 1) Creo los modelos
### Modelo Autor

`
namespace WebApiAutores.Models
{
    using System.Collections.Generic;
    public class Autor
    {
        public int Id { get; set; }
        public string Name { get; set; }
        public List<AutorLibro> AutoresLibros { get; set; }
    }
}
`
## Modelo Libro
`namespace WebApiAutores.Models
{
    using System.Collections.Generic;
    public class Libro
    {
        public int Id { get; set; }
        public string Titulo { get; set; }
        public DateTime? FechaPublicacion { get; set; }
        public List<AutorLibro> AutoresLibros { get; set; }
    }
}`

