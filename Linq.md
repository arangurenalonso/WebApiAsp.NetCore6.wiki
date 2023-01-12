# Consultas con Linq
<p>Linq es muy similar a la sintaxis de SQL</p>

## Obtener Todo
```
var streamers = await (from i in _dbContext.Streamers select i).ToListAsync();
```

## Filtrar
```
var streamers = await (from i in _dbContext.Streamers
                           where EF.Functions.Like(i.Name,$"%{streamerName}%")
                           select i).ToListAsync();
```