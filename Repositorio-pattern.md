# Que es
* Provee una capa de abstracción de los datos
* Capa intermedia de EntityFramework entre nuestra aplicación y la BD
# Beneficios
* Minimiza tener que duplicar código de la lógica de la aplicación; ya que la acción que se quiere realizar en la BD se va a ubicar en un solo lugar y que puede ser llamado varias veces en diferentes partes del proyecto.
* Ayuda al mantenimiento; si queremos hacer un cambio se va a resultar sencillo; ya que la acción hacia la BD se encuentra centralizada y no tengo duplicado la lógica de la aplicación.
* Desacopla la aplicación de los frameworks persistentes como EntityFramework; es decir si mañana decidimos cambiar de framework, el cambio solo se realiza en un solo punto 

# Aplicación
1) Crear Carpetas
* Carpeta Repository
  * Carpeta que va a contener los repositorios del proyecto
* Carpeta IRepository
  * Carpeta que va a incluir las interfases de los repositorios
  * Convención: La carpeta se ubica dentro de la carpeta Repository

![image](https://user-images.githubusercontent.com/69709834/210188064-a5a55cc4-26ac-407c-bd2e-638e7da2c1ed.png)
2) Definimos la interfaz Repository
* Por cada modelo creamos la interfaz especificando los métodos que vamos a utilizar para desarrollar acciones a la BD

```
namespace ApiPelicular.Repository.IRepository
{
    using ApiPelicular.Models;
    public interface ICategoriaRepository
    {
        ICollection<Categoria> GetCategorias();
        Categoria GetCategoria(int categoriaId);

        bool ExisteCategoria(int categoriaId);
        bool ExisteCategoria(string nombreCategoria);
        bool CreateCategoria(Categoria categoria);
        bool UpdateCategoria(Categoria categoria);
        bool DeleteCategoria(Categoria categoria);
        bool Guardar();
    }
}
``` 
3) Definimos el repository
* Por cada modelo creamos una clase Repository
* Implementamos la interfaz correspondiente.
* Debemos inyectar el ApplicationDbContext


   