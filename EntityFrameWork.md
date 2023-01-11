# Que es?
* ORM para conectarse a la BD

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


# Configurar la Cadena de Conexión
* [Cadena de Conección](https://github.com/arangurenalonso/WebApiAsp.NetCore6/wiki/Conectar-a-una-base-de-datos)