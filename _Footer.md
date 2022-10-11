# Relación Muchos a Muchos
![image](https://user-images.githubusercontent.com/69709834/195144865-67064e29-07a3-4ec9-93c9-b188fc96ba9f.png)

## 1) Genero las entidades
### Modelo Autor


```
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

```
### Modelo Libro
```
namespace WebApiAutores.Models
{
    using System.ComponentModel.DataAnnotations;
    public class Libro
    {
        public int Id { get; set; }
        public string Titulo { get; set; }
        public DateTime? FechaPublicacion { get; set; }
        public List<AutorLibro> AutoresLibros { get; set; }
    }
}


```