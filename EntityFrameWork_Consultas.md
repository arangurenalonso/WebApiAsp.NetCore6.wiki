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
var streamer = await _dbContext!.Streamers!.AsTracking().FirstOrDefaultAsync(x => x.Id == 1);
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

## Tracking And NotTracking
* AsTracking() -> Por defecto cuando se realiza un query o consulta en EF el Tracking por default está incorporado.
  * Si se puede actualizar el objeto: Después de realizar la busqueda del elemento que deseo actualizar, este se mantiene en memoria. para que la siguiente transacción de update o delete se ejecute 
* AsNoTracking() -> Indica que es NoTracking
  * No puedes usar el Método No Tracking con el método find Async; debido a que el find Async busca un Record por la clave primaria
  * **No se puede actualizar el objeto**; ya que libera al objeto de la memoria temporal y por ende no se puede actualizar después.
  * Recomendado cuando se realize consultas a la BD de gran demanda que no necesiten posteriormente actualizar o eliminar los datos.
  * No dejas abierto al ORM que esté haicendo seguieminto al objeto en la BD


```
    var streamer = await _dbContext!.Streamers!.FirstOrDefaultAsync(x => x.Id == 1);
    var streamer = await _dbContext!.Streamers!.AsTracking().FirstOrDefaultAsync(x => x.Id == 1);

    var streamer1 = await _dbContext!.Streamers!.AsNoTracking().FirstOrDefaultAsync(x => x.Id == 2);

    streamer.Nombre = "Netflix Super";
    streamer1.Nombre = "Amazon Plus";

    await _dbContext.SaveChangesAsync();
```

