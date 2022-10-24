# Reglas de validación a Nivel de Modelo




# 


# Validación a nivel de controlador

        > Son Validaciones que necesitas una conexción con la BD, para poder ejecutarlas; por ejemplo:
          Validar que 2 autores tengan el mismo nombre

            var existeAutorConElmismoNombre=await _context.Autors.AnyAsync(x=>x.Name==autor.Name);
            if (existeAutorConElmismoNombre)
            {
                return BadRequest($"ya existe un autor con el nombre {autor.Name}");
            }