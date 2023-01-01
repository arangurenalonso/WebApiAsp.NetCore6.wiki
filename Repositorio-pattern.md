# Que es
* Provee una capa de abstracción de los datos
* Capa intermedia de EntityFramework entre nuestra aplicación y la BD
# Beneficios
* Minimiza tener que duplicar código de la lógica de la aplicación; ya que la acción que se quiere realizar en la BD se va a ubicar en un solo lugar y que puede ser llamado varias veces en diferentes partes del proyecto.
* Ayuda al mantenimiento; si queremos hacer un cambio se va a resultar sencillo; ya que la acción hacia la BD se encuentra centralizada y no tengo duplicado la lógica de la aplicación.
* Desacopla la aplicación de los frameworks persistentes como EntityFramework; es decir si mañana decidimos cambiar de framework, el cambio solo se realiza en un solo punto 