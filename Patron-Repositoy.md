[Repository Design Pattern](https://medium.com/@pererikbergman/repository-design-pattern-e28c0f3e4a30)

`public interface ArticleRepository extends Repository<Article, Long> {

    List<Article> read();

    Article readById(Long id);

    Article create(Article article);

    Article update(Article article);

    Article delete(Article article);

    List<Article> readLatest();

    List<Article> readByTags(Tag...tags);

}
`