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
```namespace Application.Contracts.Persistence
{
    using CleanArchitecture.Domain.Common;
    using System.Linq.Expressions;

    public interface IAsyncRepository<T> where T : BaseDomainModel
    {
        Task<IReadOnlyList<T>> GetAllAsync();

        Task<IReadOnlyList<T>> GetAsync(Expression<Func<T,bool>> predicado);

        Task<IReadOnlyList<T>> GetAsync(Expression<Func<T, bool>> predicado = null,
            Func<IQueryable<T>, IOrderedQueryable<T>> orderBy = null, 
            string includeString=null,bool disableTracking=true);

        Task<IReadOnlyList<T>> GetAsync(Expression<Func<T, bool>> predicado = null,
            Func<IQueryable<T>, IOrderedQueryable<T>> orderBy = null,
            List<Expression<Func<T,object>>> includes = null, bool disableTracking = true);

        Task<T> GetByIdAsync(int id);
        Task<T> AddAsync(T entity);
        Task<T> UpdateAsync(T entity);
        Task<T> DeleteAsync(T entity);
    }
}
```
