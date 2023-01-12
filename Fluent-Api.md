# Fluent Api

## Cambios en el ApplicationDbContext
* modelBuilder.ApplyConfigurationsFromAssembly(Assembly.GetExecutingAssembly());
  * Aplica la configuracion de todas las clases que implementen la interfaz IEntityTypeConfiguration

```
namespace CleanArchitecture.Data
{
    using CleanArchitecture.Domain;
    using Microsoft.EntityFrameworkCore;
    using System.Reflection;

    public class ApplicationDbContext : DbContext
    {

        public DbSet<Streamer> Streamers { get; set; }
        public DbSet<Video> Videos { get; set; }
        protected override void OnModelCreating(ModelBuilder modelBuilder)
        {
            base.OnModelCreating(modelBuilder);
            modelBuilder.ApplyConfigurationsFromAssembly(Assembly.GetExecutingAssembly());
        }
    }
}

```

## Clases Configuración de cada Entidad
* Crear una clase configuración por cada Entidad
* La clase configuración debe implementar el IEntityTypeConfiguration
  * Nomenclatura Nombre de la clase
    * [Entidad]+Configuration
```
namespace CleanArchitecture.Data.Configuration
{
    using CleanArchitecture.Domain;
    using Microsoft.EntityFrameworkCore;
    using Microsoft.EntityFrameworkCore.Metadata.Builders;

    public class StreamerConfiguration : IEntityTypeConfiguration<Streamer>
    {
        public void Configure(EntityTypeBuilder<Streamer> builder)
        {
           ...codigo
        }
    }
}
```

##  Definir propiedades

* Cambiar el nombre a la tabla
```
builder.ToTable("Categoria");
```

* Definir el máximo de caracteres y campo requerido
```
builder.Property(p => p.Nombre).IsRequired().HasMaxLength(100);
```
