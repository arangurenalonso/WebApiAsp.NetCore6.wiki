## Agregar la migración
### Abrir la consola del administrador de paquetes
![image](https://user-images.githubusercontent.com/69709834/210185295-9a0efedb-21a8-41ab-9b17-33a02b428905.png)

### Agregar
<p>Debemos asegurarnos que debe apuntar al proyecto que tiene la conexion a la BD</p>

* Comando para realizar la migración
```
add-migration <nombre migracion>
```
![image](https://user-images.githubusercontent.com/69709834/210185477-d872a513-d762-45b4-9176-a42793e96296.png)

* En el caso que se tenga más de un DbContext se tiene que especificar
```
add-migration <nombre migracion> -context <Clase que extiende de DbContext>
```
* Ejm:
```
add-migration FirstMigration01 -context ApplicationDbContext
add-migration FirstMigration01 -context ApplicationIdentityDbContext
```
* Tener en cuenta que debe de estar especificado el projecto en el que se encuentra
![image](https://user-images.githubusercontent.com/69709834/215358463-03f98f32-a23c-41af-968b-58fb424bdb64.png)

* NOTA 1: En el explorador de soluciones del proyecto se crea la carpeta Migration automáticamente cuando se crea la primera migración.
  * Esta carpeta va a incluir todas las migraciones que se realicen.
* NOTA 2: Se crea un archivo por cada migración que se realize; donde se especifica la acción que se va a realizar dentro de la BD

![image](https://user-images.githubusercontent.com/69709834/210185639-05d0050d-45f1-4638-9f35-3b14d5a6a73c.png)


### Revertir migración
* Si queremos revertir la última migración realizada; como por ejemplo en el caso que revisemos el archivo de migración y no es lo que esperamos
* Comando para invertir la migración
```
reverse-migration
```
### Actualizar los cambios en la BD
* Ejectua un push a la BD
```
update-database
```
# Ejecutar la migración de forma automática mediante código
* Se realiza en el archivo Program.cs
```
// Ejecutar las migraciones pendientes de forma automática
using (var scope = app.Services.CreateScope())
{
    var services = scope.ServiceProvider;
    var loggerFactory = services.GetRequiredService<ILoggerFactory>();
    try 
    {
        var context = services.GetRequiredService<ApplicationDbContext>();
        await context.Database.MigrateAsync();
    }
    catch(Exception ex)
    {
        var logger = loggerFactory.CreateLogger<Program>();
        logger.LogError(ex, " -> Ocurrió un error durante la migración");
    }
}
```