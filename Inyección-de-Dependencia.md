
INYECCIÓN DE DEPENDENCIA
> Cuando una clase A utiliza una clase B, decimos que la clase B es una dependencia de la clase A
> Parte de uno de los Principios Solid; Nuestras clases deberían de depender de abstracciones y no de clases concretas
    para lograr que la clase dependa lo menos posible de otra clase y que sea flexible.
Acoplamiento:
    Alto-> Cuando se instancia dentro de la clase un objeto
    Bajo-> Cuando pasamos un objeto mediante el constructor decimos que el objeto ha sido inyectando a la clase 
           y lo hacemos más flexible si utilizamos una interfaz (Siguiendo el principio SOLID)