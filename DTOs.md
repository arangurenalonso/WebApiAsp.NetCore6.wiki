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



























