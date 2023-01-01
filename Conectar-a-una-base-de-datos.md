# Cadena de Conexión
## que es el Cadena de Conexión?
* Sentencia que permite conectarse a la BD
* contiene:
  * Datos de acceso al servidor
  * Nombre de la BD
  * Usuario
  * Contraseña 
## Configurar la Cadena de Conexión a la BD en el proyecto
1. La cadena de Conexión se configura en el archivo appsettings.json
2. Escribir la cadena de conexión
```
{
  "ConnectionStrings": {
    "ConexionSql": "Server=LAPTOP-J7T5HVDG\\SQLEXPRESS;Database=ApiPeliculas;User ID=alonbeth;Password=12345;Trusted_Connection=true;TrustServerCertificate=true;MultipleActiveResultSets=true"
  },
}
```
# Instalar el paquete


