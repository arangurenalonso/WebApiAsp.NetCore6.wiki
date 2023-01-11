# Cadena de Conexión
## que es el Cadena de Conexión?
* Sentencia que permite conectarse a la BD
* contiene:
  * Datos de acceso al servidor
  * Nombre de la BD
  * Usuario
  * Contraseña 

# Paquetes a instalar
<p>Instalar en la capa Data o Infraestructura</p>

1. SQL Server
   1) Microsoft.EntityFrameworkCore.SqlServer
    * Permite trabajar con la BD SqlServer
   2) Microsoft.EntityFrameworkCore.Tools
    * Permite trabajar con migraciones, enviar las extenciones a la BD
2. MySql
   1) Microsoft.EntityFrameworkCore
   2) Microsoft.EntityFrameworkCore.Tools
   3) Pomelo.EntityFrameworkCore.MySql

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

























