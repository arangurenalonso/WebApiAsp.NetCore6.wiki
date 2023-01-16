# Raiz del proyecto
* src -> El proyecto se va a encontrar dentro del directorio de solución src
* test -> Dentro se encuentra las pruebas unitarias
* doc -> Para la documentación del proyecto

# Estructura del Clean Arquitecture
* Dentro de la Carpeta src crear las siguientes carpetas de soluciones
  * API
  * Core
  * Infraestructure

* Librerias
  * API
  * Core
    * Application    
      1) AutoMapper
      2) AutoMapper.Extensions.Microsoft.DependencyInjection
      3) FluentValidation
      4) FluentValidation.DependencyInjectionExtensions
      5) MediatR.Extensions.Microsoft.DependencyInjection
      6) Microsoft.Extensions.Logging.Abstractions
    * Domain
  * Infraestructure

* Dentro de la Carpeta API
  * Agregar el proyecto ASP.NET Core Web API
* Dentro de la carpeta Core
  * Agregar el Proyecto Biblioteca de Clase Application
    * Encargada de la definición e implementación de los Casos de Uso de Negocio; que incluye reglas y excepciones en la lógica de los procedimeintos
  * Agregar el Proyecto Biblioteca de Clase Domain 
* Dentro de la carpeta Infraestructure
  * Agregar el Proyecto Biblioteca de Clase Infraestructure

![image](https://user-images.githubusercontent.com/69709834/212225345-070fc757-f7e4-43c5-95d9-22f6f4a32303.png)

# Agregar Referencia


![image](https://user-images.githubusercontent.com/69709834/212226596-822db8cc-fa73-4011-8490-2c7ef29fac1a.png)


# Implementación Capa Application
<p>Todos los casos de uso se desarrollan en la capa Application</p>
<p>Responsable de la definición e implementación de los casos de Uso, incluye reglas y excepciones en la lógica de sus procedimeintos</p>

Dentro de la Carpeta Application
 1) Behaviors
    * Aplicará durante la implementación del caso de Uso, durante la ejecución de registro de un director de video podemos agregar behaviors (Comportamientos) relacionados al proceso que represente valiación de datos, login de transacción etc.
 2) Contracts
    * Incluir las interfaces que represente la abstracción de la implementación de los casos de Uso [En programación se le llama contrato a una interface]
    1) Carpeta Persistence
       * Incluir todas las interfaces para realizar operaciones de consultas o transacciones que voy a realizar a una base de datos 
       * [Interfaces Genericas](https://github.com/arangurenalonso/WebApiAsp.NetCore6/wiki/Creaci%C3%B3n-de-Interfaces-gen%C3%A9ricas-para-la-creaci%C3%B3n-de-Interfaces)
    1) Carpeta Infraestructure
       * Incluir todas las interfaces para los servicios externos que utilize mi aplicación 
 3) Features
    * Folder va a aplicar el patron de diseño CQRS, para manejar los casos de uso
    * Dependiendo los casos de Uso, se creará un subfolder en su interior que describa el proceso a implementar
    * Representa las funcionalidades, caracteristicas, implementación de los casos de Uso que desarrollaremos en la aplicación

![image](https://user-images.githubusercontent.com/69709834/212421095-f29a6d95-aac9-4d5d-a7fb-36b5a4d5ca5d.png)



