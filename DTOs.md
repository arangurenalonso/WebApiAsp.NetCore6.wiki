# Definición
* Objeto que se define como se enviarán los datos a través de la red

# Ventajas
* Oculta determinadas propiedades del modelo hacia los clientes como:
  * Información sencible como password, nro de cuentas bancarias entre otras.
  * Información no relevante para el cliente; fecha de creación del registro, fecha de actualziación. 
* Omite propiedades para reducir el tamaño de la carga y así optimizamos el rendimeinto de nuestra aplicación.
* Control sobre los atributos que recibimos por parte del cliente
  * No todas las propiedades son requeridas que nos envie el cliente, por ejemplo los campos calculados.
* Puede tener DTOs por cada verción de la API
* Expone una capa de servicio intermedia por encima de la capa de modelo

# Paquetes a instalar
1. AutoMapper
  * Permite trabajar con Dtos
2. AutoMapper.Extensions.Microsoft.DependencyInjection
  * Para poder inyectar

# Implementación
1. Instalar el paquete AutoMapper
2. Crear la clase Modelo
3. Con referencia a la Clase Modelo, se crear la clase DTO 
  * Con las propiedades que se van a exponer hacia el cliente
  * Con las propiedades que va a recibir por parte del cliente.
4. Crear la clase para Mapear las propiedades

![image](https://user-images.githubusercontent.com/69709834/210231915-162bea8a-89b6-4f7d-b70c-de469ba525f9.png)

* CreateMap:
  * Crea un Mapeo de la clase de la izquierda a la clase de la derecha; ejemplo: CreateMap<Categoria, CategoriaDto>() -> Se crea un Mapa entre Categoría y CategoriaDTO
* .ReverseMap()
  * Crea un mapa de inverso; es decir de la clase de la derecha y la clase de la izquierda; en el mismo ejemplo anterior, tambien se crearía un mapa entre CategoriaDto y Categoria


5. Configuramos el AutoMapper en el Program.cs
```
using ApiPelicular.Mapper;

var builder = WebApplication.CreateBuilder(args);

//Agregamos El AutoMapper
builder.Services.AddAutoMapper(typeof(CategoriaMapper));
```

6. Utilización del AutoMapper en nuestras clases
   1. Inyectar el AutoMapper en la clase donde lo vamos a utilizar
![image](https://user-images.githubusercontent.com/69709834/210237239-17b92faa-6a2a-4658-a747-157a6ab3995d.png)

   2. Utilizar el Automapper
![image](https://user-images.githubusercontent.com/69709834/210237477-5eb17718-fb73-4205-85c6-909147ef7d78.png)

























