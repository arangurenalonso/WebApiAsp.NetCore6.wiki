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
  * dotnet sln add src/Api/Ecommerce.Api.csproj 

# Agregar dependencia por referencia entre proyectos
<p>Diferencia entre "Dependencia basada en la creación de objetos" y "Dependencia por referencia entre proyectos"</p>
<p>Dependencia por referencia entre proyectos -> Los recursos de un proyecto son accesible para otro proyecto; es decir todos los recursos, clases del proyecto van a ser visibles en el otro proyecto</p>

* dotnet add [ruta de proyecto] reference [ruta del proyecto a referenciar]
  * dotnet add src/Infrastructure/Ecommerce.Infrastructure.csproj reference src/Core/Ecommerce.Application/Ecommerce.Application.csproj
  * dotnet add src/Core/Ecommerce.Application/Ecommerce.Application.csproj reference src/Core/Ecommerce.Domain/Ecommerce.Domain.csproj
  * dotnet add src/Api/Ecommerce.Api.csproj reference src/Core/Ecommerce.Application/Ecommerce.Application.csproj
  * dotnet add src/Api/Ecommerce.Api.csproj reference src/Infrastructure/Ecommerce.Infrastructure.csproj 
  
![image](https://user-images.githubusercontent.com/69709834/216670324-ece9f0d3-970b-4848-baa0-c86384167407.png)

# Ejecutar el proyecto
* dotnet run --project src/api
  * dotnet run --project [Especifico ruta del proyecto]
  * http://localhost:5000/swagger/index.html

# Agregar una libreria
1. Ubicarme dentro del proyecto que voy a añadir el paquete nuget
2. 
  * dotnet add package Microsoft.AspNetCore.Identity --version 2.2.0
  * dotnet add package Microsoft.AspNetCore.Identity.EntityFrameworkCore --version 7.0.0

