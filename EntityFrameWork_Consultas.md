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
var streamer = await _dbContext!.Streamers!.Where(x => x.Name.Contains("a")).FirstAsync();
var streamer = await _dbContext!.Streamers!.Where(x => x.Name.Contains("a")).FirstOrDefaultAsync();
var streamer = await _dbContext!.Streamers!.FirstOrDefaultAsync(x => x.Name.Contains("a"));
```
<p>En la consulta el resultado debe ser un único valor</p>

* SingleAsync: Si el resultado tiene más de un valor o no encuentra valor; entonces lanza una excepción
* SingleOrDefaultAsync: Si el resultado tiene más de un valor o no encuentra valor; entonces devuelve un valor null
```
var streamer = await _dbContext!.Streamers!.Where(x => x.Id==1).SingleAsync();
var streamer = await _dbContext!.Streamers!.Where(x => x.Id==1).SingleOrDefaultAsync();
```
# Buscar por ID

```
var streamer = await _dbContext.Streamers.FindAsync(1);
```

