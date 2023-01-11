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


























