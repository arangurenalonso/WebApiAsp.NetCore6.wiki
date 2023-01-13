#
* Interfaces genéricas para el mantenimeinto de las interfaces y la realización de las consultas

#  Generico 1

```
using System.Linq.Expressions;

namespace Core.Repositories
{
    public interface IGenericRepository<T>where T:BaseEntity
    {
        Task<T> GetByIdAsync(int id);
        Task<IEnumerable<T>> GetAllAsync();
        IEnumerable<T> Find(Expression<Func<T,bool>> expresion);
        void Add(T entity);
        void AddRange(IEnumerable<T> entities);
        void Remove (T entity);
        void RemoveRange(IEnumerable<T> entities);
        void Update(T entity);
    }
}

```

# Forma 2
```
```
