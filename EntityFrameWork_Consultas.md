# Librerias a importar
```
using Microsoft.EntityFrameworkCore;
```

# Busqueda Listado bajo condición
## Utilizando Landas
```
var streamers = await _dbContext.Streamers.Where(x => x.Name== streamingName).ToListAsync();
var streamers = await _dbContext.Streamers.Where(x => x.Name.Equals(streamingName)).ToListAsync();
var streamers = await _dbContext.Streamers.Where(x => x.Name.Contains(streamingName)).ToListAsync();
```

## Utilizando Funciones de Entity FrameWork
```
var streamers = await _dbContext.Streamers.Where(x => EF.Functions.Like(x.Name,$"%{streamingName}%")).ToListAsync();
```
