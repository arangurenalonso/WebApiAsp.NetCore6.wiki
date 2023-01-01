# Cadena de Conexión
## que es el Cadena de Conexión?
* Sentencia que permite conectarse a la BD
* contiene:
  * Datos de acceso al servidor
  * Nombre de la BD
  * Usuario
  * Contraseña 
## Cadena de Conexión
1. La cadena de Conexión se especifica en el archivo appsettings.json
* Escribir la cadena de conexión
```
{
  "ConnectionStrings": {
    "ConexionSql": "Server=LAPTOP-J7T5HVDG\\SQLEXPRESS;Database=ApiPeliculas;User ID=alonbeth;Password=12345;Trusted_Connection=true;TrustServerCertificate=true;MultipleActiveResultSets=true"
  },
}
```
2. Configuramos la cadena de conexión en el proyecto
* La configuración se realiza en el archivo Program.cs

![image](https://user-images.githubusercontent.com/69709834/210185191-38495ac5-851a-420b-b0c6-1539b184d834.png)

# Paquetes a instalar
1. Microsoft.EntityFrameworkCore.SqlServer
  * Permite trabajar con la BD SqlServer
2. Microsoft.EntityFrameworkCore.Tools
  * Permite trabajar con migraciones, enviar las extenciones a la BD

# CodeFirst
## Archivo de contexto
* Crear la carpeta donde va a estar ubicado el archivo de contexto
  * NOTA: Por convención el nombre de la carpeta es Data
* Crear Clase 
  1. Nomble de la clase: Por convención el nombre de la clase es ApplicationDbContext
  2. Esta clase extiende de DbContext del paquete Microsoft.EntityFrameworkCore 
  3. Mediante el constructor hacemos que se pueda inyectar la clase mediante inyecciòn de dependencia y asi la podemos usar
  4. Por cada modelo que equivale a una tabla en la Base de datos, debemso agregarlo en la clase

![image](https://user-images.githubusercontent.com/69709834/210184880-8b942424-3db7-40d4-8120-295b830fc60e.png)


## Agregar la migración
### Abrir la consola del administrador de paquetes
![image](https://user-images.githubusercontent.com/69709834/210185295-9a0efedb-21a8-41ab-9b17-33a02b428905.png)

### Agregar
* Comando para realizar la migración
```
add-migration <nombre migracion>
```
![image](https://user-images.githubusercontent.com/69709834/210185477-d872a513-d762-45b4-9176-a42793e96296.png)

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























