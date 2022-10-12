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
### Configuramos la llave primaria compuesta **[En el caso que se quiera utilizar una llave compuesta; ya que también se puede tener una Propiedad Id en la tabla AutorLibro]**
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
### Insertar Datos Relacionados Muchos a Muchos
* Defino la entidad que al crearla también se va a hacer la inserción de los datos relacionados; en este caso cuando voy a realizar la creación de libro tambien voy a ingresar la relacuón de autores Libro.
* Creo el DTO que va a ser utilizado para realizar la creación del Libro
  * El DTO Debe incluir los datos relacionados; puede recibir una lista de los autores id's o una lista de autores
```
namespace WebApiAutores.DTOs
{
    public class LibroCreacionDTO
    {
        public string Titulo { get; set; }
        public DateTime? FechaPublicacion { get; set; }
        public List<int> AutoresIds { get; set; }
    }
}
```
* Realizo la inserción
1. Valido si los id's de autores exiten en la Base de Datos
```
   if (libroCreacionDTO.AutoresIds == null)
    {
        return BadRequest("No se puede crear un libro sin autores");
    }
    var autoresIds = await _dbContext.Autors
                                     .Where(autorBD => libroCreacionDTO.AutoresIds.Contains(autorBD.Id))
                                     .Select(x => x.Id).ToListAsync();
    if (libroCreacionDTO.AutoresIds.Count != autoresIds.Count)
    {
        return BadRequest("No existe uno de los autores enviados");
    }
```
 2. Utilizando Mapper para transformar el DTO recibido (libroCreacionDTO) al objeto entidad que vamos a insertar (Libro).
* NOTA: Debemos realizar el mapeo para que transforme la lista de id's en una lista de LibroAutor; que es lo que el objeto espera dentro de los atributos del Libro
* NOTA: Al momento de Mapear el LibroAutor, no se agrega el Id del Libro; ya que esa acción lo realiza entityframework de manera interna, al momento de hacer la inserción; además antes de crear el libro no tenemos el Id del libro
```
var libro = _mapper.Map<Libro>(libroCreacionDTO);

namespace WebApiAutores.Utilidades
{
    using AutoMapper;
    using WebApiAutores.DTOs;
    using WebApiAutores.Models;
    public class AutoMapperProfiles : Profile
    {
        public AutoMapperProfiles()
        {
            CreateMap<LibroCreacionDTO, Libro>()            
                .ForMember(libro => libro.AutoresLibros, opt => opt.MapFrom(MapAutoresLibro));
        }
        private List<AutorLibro> MapAutoresLibro(LibroCreacionDTO libroCreacionDTO, Libro libro)
        {
            var list = new List<AutorLibro>();
            if(libroCreacionDTO.AutoresIds == null) { return list; }
            foreach(var autorId in libroCreacionDTO.AutoresIds)
            {
                list.Add(new AutorLibro() {AutorID= autorId });
            }
            return list;
        }
    }
}
```
3. Realizamos la inserción; al realizar la inserción, internamente entityFramework va a crear el autor y las relaciones
```
    _dbContext.Add(libro);
    await _dbContext.SaveChangesAsync();
``` 
4. El EndPoint Post Quedaria de la siguiente Manera 
```
[HttpPost]
async public Task<ActionResult> Post(LibroCreacionDTO libroCreacionDTO)
{
    if (libroCreacionDTO.AutoresIds == null)
    {
        return BadRequest("No se puede crear un libro sin autores");
    }
    var autoresIds = await _dbContext.Autors
                                     .Where(autorBD => libroCreacionDTO.AutoresIds.Contains(autorBD.Id))
                                     .Select(x => x.Id).ToListAsync();
    if (libroCreacionDTO.AutoresIds.Count != autoresIds.Count)
    {
        return BadRequest("No existe uno de los autores enviados");
    }
    var libro = _mapper.Map<Libro>(libroCreacionDTO);
    AsignarOrdenAutores(libro);
    _dbContext.Add(libro);
    await _dbContext.SaveChangesAsync();
    return Ok();
}
```
### Obener Registro con tabla Relacionada Muchos a Muchos
***
> Evitar referencia Ciclica.
* Esto ocurre cuando se quiere hacer consultas desde ambas entidades relacionadas; es decir al consultar los libros obtener los autores relacionados y al consultar los autores obtener los libros
```
services.AddControllers()
        .AddJsonOptions(x => 
                x.JsonSerializerOptions.ReferenceHandler = ReferenceHandler.IgnoreCycles
            )
```
***
> Evitar respuestas con valores Null
* Ocurre producto que 
* Solución: 
1. Crear una clase con las propiedades de la entidad (clase AutorDTO)
2. Crear otra clase con las propiedades de navegación que ocacionan el null 
3. Aplicar Herencia; la segunda clase va a heredar de la primera clase para que tengan todas las propiedades de la entidad
![image](https://user-images.githubusercontent.com/69709834/195408085-21fa2d0f-72f5-4c6c-a764-f4ac887421cb.png)
***
* Generar el DTO para la respuesta, donde se va a mostrar los Libros con los Autores; es decir que cuando muestre los Libros muestro sus autores relacionados
```
namespace WebApiAutores.DTOs
{
    public class LibroDTOConAutores:LibroDTO
    {
        public List<AutorDTO> Autores { get; set; }
    }
}
namespace WebApiAutores.DTOs
{
    public class LibroDTO
    {
        public int Id { get; set; } 
        public string Titulo { get; set; }
        public DateTime? FechaPublicacion { get; set; }
    }
}
```
* Buscar el libro en la Base de datos
  * Además se debe de incluir los datos relacionados; utilizando las propiedades de navegación
![image](https://user-images.githubusercontent.com/69709834/195207133-1909d737-67b3-4c40-bc43-12a044c58200.png)
* Mapear el Libro obtenido en el objeto de respuesta
```
return _mapper.Map<LibroDTOConAutores>(libro);

namespace WebApiAutores.Utilidades
{
    using AutoMapper;
    using WebApiAutores.DTOs;
    using WebApiAutores.Models;
    public class AutoMapperProfiles : Profile
    {
        public AutoMapperProfiles()
        {
            CreateMap<Libro, LibroDTOConAutores>()
                .ForMember(libroDTO => libroDTO.Autores, opt => opt.MapFrom(MapLibroDTOAutores));
        }

        private List<AutorDTO> MapLibroDTOAutores(Libro libro, LibroDTO libroDTO)
        { 
            var list = new List<AutorDTO>();

            if (libro.AutoresLibros == null) { return list; }
            foreach (var autorLibro in libro.AutoresLibros)
            {
                list.Add(new AutorDTO() { Id = autorLibro.AutorID, Name = autorLibro.Autor.Name });
            }
            return list;
        }
    }
}

```
* El EndPoint queda de la siguiente manera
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

### Actualizar Registro con tabla Relacionada Muchos a Muchos

```
[HttpPut("{id:int}")]
async public Task<ActionResult> Put(LibroCreacionDTO libroCreacionDTO, int id)
{
    var libroDB = await _dbContext.Libros
                        .Include(x => x.AutoresLibros)
                        .FirstOrDefaultAsync(x=>x.Id==id);
    if (libroDB == null) return NotFound();
    libroDB = _mapper.Map(libroCreacionDTO, libroDB);
    AsignarOrdenAutores(libroDB);
    await _dbContext.SaveChangesAsync();
    return NoContent();
}
```

### Eliminar Registro con relación Muchos a Muchos
```
[HttpDelete("{id:int}")]
async public Task<ActionResult> Delete(int id)
{
    var existe = await _dbContext.Libros.AnyAsync(x => x.Id == id);
    if (!existe)
    {
        return NotFound();
    }
    _dbContext.Remove(new Libro() { Id = id });
    await _dbContext.SaveChangesAsync();
    return Ok();
}
```

