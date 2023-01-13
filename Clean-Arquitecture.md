# Raiz del proyecto
* src -> El proyecto se va a encontrar dentro del directorio de solución src
* test -> Dentro se encuentra las pruebas unitarias
* doc -> Para la documentación del proyecto

# Estructura del Clean Arquitecture
* Dentro de la Carpeta src crear las siguientes carpetas de soluciones
  * API
  * Core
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
<p>Responsable de la definición e implementación de los casos de Uso, incluye reglas y excepciones en la lógica de sus procedimeintos</p>

* Dentro de la Carpeta Application
  * Behaviors
    * Aplicará durante la implementación del caso de Uso, durante la ejecución de registro de un director de video podemos agregar behaviors (Comportamientos) relacionados al proceso que represente valiación de datos, login de transacción etc.
  * Contracts
    * Incluir las interfaces que represente la abstracción de la implementación de los casos de Uso
    * En programación se le llama contrato a una insterface
    * En las interfaces van los métodos que a futuro se van a implementar
    * [Interfaces Genericas](https://github.com/arangurenalonso/WebApiAsp.NetCore6/wiki/Creaci%C3%B3n-de-Interfaces-gen%C3%A9ricas-para-la-creaci%C3%B3n-de-Interfaces)
  * Features
    * Folder va a aplicar el patron de diseño CQRS, para manejar los casos de uso
    * Dependiendo los casos de Uso, se creará un subfolder en su interior que describa el proceso a implementar

![image](https://user-images.githubusercontent.com/69709834/212421095-f29a6d95-aac9-4d5d-a7fb-36b5a4d5ca5d.png)



