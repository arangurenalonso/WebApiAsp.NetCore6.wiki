# Relación Muchos a Muchos
* 1 Autor puede haber escrito muchos libros (1 Autor se realaciona con varios Libros)
* 1 Libro puede ser escrito por varios Autores (1 Libro se relaciona con varios Autores)
* La Relación Muchos a Muchos se modela utilizando una tabla intermedia; donde se va a colocar la relación de muchos a muchos
![image](https://user-images.githubusercontent.com/69709834/195144865-67064e29-07a3-4ec9-93c9-b188fc96ba9f.png)

## 1) Genero las entidades
### Modelo Autor
* Además de las propiedades propias de la tabla, colocamos las propiedades de navegación, para poder acceder a las propiedades del Libro:
1. `public List<AutorLibro> AutoresLibros { get; set; }`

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
* Además de las propiedades propias de la tabla, colocamos las propiedades de navegación, para poder acceder a las propiedades del Autor:
1. `public List<AutorLibro> AutoresLibros { get; set; }`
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
### Modelo AutorLibro
* Además de las propiedades propias de la tabla, colocamos las propiedades de navegación:
1. `public Libro Libro { get; set; }`
2. `public Autor Autor { get; set; }`
```
namespace WebApiAutores.Models
{
    public class AutorLibro
    {
        public int LibroId { get; set; }
        public int AutorID { get; set; }
        public int Orden { get; set; }
        public Libro Libro { get; set; }
        public Autor Autor { get; set; }
    }
}
```
## 2) Configuramos las tablas de nuestra base de datos
### Agregamos las clases modelos a Nuestra Base de Datos
```
namespace WebApiAutores
{
    using Microsoft.EntityFrameworkCore;
    using WebApiAutores.Models;
    public class ApplicationDbContext : DbContext
    {
        public ApplicationDbContext(DbContextOptions options) : base(options)
        {            
        }
        public DbSet<Autor> Autors { get; set; }
        public DbSet<Libro> Libros { get; set; }
        public DbSet<AutorLibro> AutorLibro { get; set; }
    }
}
```
### Configuramos la llave primaria compuesta
* En la Clase que extiende de DbContext sobreescribimos el siguiente método 
`protected override void OnModelCreating(ModelBuilder modelBuilder){}`
* Defino la Entidad que quiero cambiar su comportamiento `modelBuilder.Entity<AutorLibro>()`
* Cambio la llave primaria `.HasKey(al => new { al.AutorID, al.LibroId });`
```
 protected override void OnModelCreating(ModelBuilder modelBuilder)
        {
            base.OnModelCreating(modelBuilder);
            modelBuilder.Entity<AutorLibro>()
                .HasKey(al => new { al.AutorID, al.LibroId });
        }
```
## 3) Operaciones CRUD en el Controlador
### Obener un Libro
```
[HttpGet("{id:int}")]
async public Task<ActionResult<LibroDTOConAutores>> GetOne(int id)
{
    var libro = await _dbContext.Libros
                                .Include(libroBD => libroBD.AutoresLibros).ThenInclude(autoresLibroDB=> autoresLibroDB.Autor)
                                .FirstOrDefaultAsync(x => x.Id == id);
    if(libro==null)return NotFound();
    libro.AutoresLibros=libro.AutoresLibros.OrderBy(x=>x.Orden).ToList();
    return _mapper.Map<LibroDTOConAutores>(libro);
}
```