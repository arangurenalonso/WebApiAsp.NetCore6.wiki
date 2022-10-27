# Clases a importar

* using System.ComponentModel.DataAnnotations;
* using System.ComponentModel.DataAnnotations.Schema;

# Reglas de validación a Nivel de Modelo
<p>Validaciones que se realizan a las entidades</p>

##  [Required]
* Indica que el campo nombre es requerido; es decir valida que dentro del cuerpo de la petición esté incluido el campo nombre.
* En cada propiedad donde se aplique el decorador [Required]; EntityFramework crea la columna de la tabla en la base de datos como un campo NOT NULL
* Propiedades
```
[Required(ErrorMessage = "Campo {0} es requerido",AllowEmptyStrings =false)] 
```

## [StringLength]
* Valida el máximo y mínimo números de caracteres de un campo
* EntityFramework setea el tamaño de la columna (nvarchar SQL Server) de la tabla de la base de datos 
* Solo aplica para campo String
* Propiedades 
```
[StringLength(maximumLength: 120, MinimumLength =5, ErrorMessage = ("El campo {0} no debe tener más de {1} caracteres ni menos de {2}"))]
```

## [Range]
* Valida si el valor del campo se encuentra entre un rango
* Aplica para rango int, double y fecha
```
[Range(10, 1000, ErrorMessage = "El valor del campo {0} debe estar dentro del rango {1} y {2}.")]
[Range(typeof(DateTime), "1/2/2004", "3/4/2004", ErrorMessage = "El valor del campo {0} debe estar dentro del rango {1} y {2}.")]
```

## 

```
public string Password { get; set; }

[Compare("Password", ErrorMessage = "{1} and {0} do not match")] -> "Password and Confirm Password do not match"
[NotMapped]
public string ConfirmPassword { get; set; }
```
   /*
    Validación de Modelo 
        -> Decoradores
            > [NotMapped]: Para tener propiedades pero que no sea considerado dentro de nuestra tabla en la BD
            > [Range(18,120)]
            > [CreditCard]
            > [Url]
     -> Validación a Nivel de Modelo
        Validación que convina distintas propiedades de la Entidad
        > Implementar la Interfaz IValidatableObject
        NOTA IMPORTANTE:
        - Para que se ejecuta las reglas de validación de Modelo, debe pasar todas las reglas de valiadación de Atributo
     */
# 


# Validación a nivel de controlador

        > Son Validaciones que necesitas una conexción con la BD, para poder ejecutarlas; por ejemplo:
          Validar que 2 autores tengan el mismo nombre

            var existeAutorConElmismoNombre=await _context.Autors.AnyAsync(x=>x.Name==autor.Name);
            if (existeAutorConElmismoNombre)
            {
                return BadRequest($"ya existe un autor con el nombre {autor.Name}");
            }