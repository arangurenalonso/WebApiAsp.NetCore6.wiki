# Configurar la Cadena de Conexión a la BD
## que es el ConnectionStrings?
* Sentencia que permite conectarse a la BD
* contiene:
  * Datos de acceso al servidor
  * Nombre de la BD
  * Usuario
  * Contraseña 
* La configuración se realiza en el archivo appsettings.json
  * Escribir la cadena de conexión
```
{
  "ConnectionStrings": {
    "ConexionSql": "Server=LAPTOP-J7T5HVDG\\SQLEXPRESS;Database=ApiPeliculas;User ID=alonbeth;Password=12345;Trusted_Connection=true;TrustServerCertificate=true;MultipleActiveResultSets=true"
  },
  "Logging": {
    "LogLevel": {
      "Default": "Information",
      "Microsoft.AspNetCore": "Warning"
    }
  },
  "AllowedHosts": "*"
}
```
