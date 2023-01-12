# Librerias a importar
```
using Microsoft.EntityFrameworkCore;
```

# Busqueda Listado bajo condición
## Utilizando Landas
```
var streamers = await _dbContext!.Streamers!.Where(x => x.Name== streamingName).ToListAsync();
var streamers = await _dbContext!.Streamers!.Where(x => x.Name.Equals(streamingName)).ToListAsync();
var streamers = await _dbContext!.Streamers!.Where(x => x.Name.Contains(streamingName)).ToListAsync();
```

## Utilizando Funciones de Entity FrameWork
```
var streamers = await _dbContext!.Streamers!.Where(x => EF.Functions.Like(x.Name,$"%{streamingName}%")).ToListAsync();
```


# Obtener 1 solo Registro (Record)
## Landa
<p>En la consulta el resultado puede ser una colección de elementos y sobre esa colección obtiene el primer Record</p>

* FirstAsync: En el caso que la busqueda no me devuelva ningún record, lanza una excepción
* FirstOrDefaultAsync: En el caso que la busqueda no me devuelva ningún record, devuelve null
```
var streamer = await _dbContext!.Streamers!.Where(x => x.Nombre.Contains("a")).FirstAsync();
var streamer = await _dbContext!.Streamers!.Where(x => x.Nombre.Contains("a")).FirstOrDefaultAsync();
var streamer = await _dbContext!.Streamers!.FirstOrDefaultAsync(x => x.Nombre.Contains("a"));
```
<p>En la consulta el resultado debe ser un único valor</p>

* SingleOrDefaultAsync
```
var streamer = await _dbContext!.Streamers!.Where(x => x.Nombre.Contains("a")).SingleOrDefaultAsync();
```
# Buscar por ID

```
var streamer = await _dbContext.Streamers.FindAsync(1);
```

