# Agregar archivo solución
* dotnet new sln --name [Nombre_solucion]
  * Ejm: dotnet new sln --name EcommerceSolution
# Crear una carpeta
* mkdir [Nombre_carpeta]
  * Ejm: mkdir src
# Crear Proyecto tipo libreria de clase
* dotnet new classlib -o [Ubicación_Proyecto]/[nombre_proyecto]
  * dotnet new classlib -o src/Core/Ecommerce.Domain
  * dotnet new classlib -o src/Core/Ecommerce.Application
  * dotnet new classlib -o src/Infrastructure --name Ecommerce.Infrastructure 
* NOTA: El comando -o indica en que ubicación vas a crear el proyecto 

# Crear Proyecto tipo WebApi
* dotnet new webapi -o src/Api --name Ecommerce.Api

# Asociar los proyectos a la solución
* dotnet sln add [ruta de proyecto]
  * dotnet sln add src/Infrastructure/Ecommerce.Infrastructure.csproj 
  * dotnet sln add src/Core/Ecommerce.Domain/Ecommerce.Domain.csproj
  * dotnet sln add src/Core/Ecommerce.Application/Ecommerce.Application.csproj 
  * dotnet sln add src/Api/Api.csproj 
