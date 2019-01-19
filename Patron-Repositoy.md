[Repository Design Pattern](https://medium.com/@pererikbergman/repository-design-pattern-e28c0f3e4a30)

`

public interface Repository<T, K> {
    List<T> read();

    T readById(K id);
    T create(T entity);
    T update(T entity);
    T delete(T entity);
}

public interface ArticleRepository extends Repository<Article, Long> {

    List<Article> read();

    Article readById(Long id);

    Article create(Article article);

    Article update(Article article);

    Article delete(Article article);

    List<Article> readLatest();

    List<Article> readByTags(Tag...tags);
}
`

public interface ArticleRepository extends Repository<Article, Long> 
puede que sea la base para eliminar el finBy con el search de los repositorios.