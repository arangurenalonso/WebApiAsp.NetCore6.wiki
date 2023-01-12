# Librerias a importar
```
using Microsoft.EntityFrameworkCore;
```

# Busqueda
## Utilizando Landas
```
var streamers = await _dbContext.Streamers.Where(x => x.Name== streamingName).ToListAsync();
var streamers = await _dbContext.Streamers.Where(x => x.Nombre.Equals(streamingNombre)).ToListAsync();
var streamers = await _dbContext.Streamers.Where(x => x.Nombre.Contains(streamingNombre)).ToListAsync();
```

## Utilizando Funciones de Entity FrameWork
```
var streamers = await _dbContext.Streamers.Where(x => EF.Functions.Like(x.Nombre,$"%{streamingNombre}%")).ToListAsync();
```
