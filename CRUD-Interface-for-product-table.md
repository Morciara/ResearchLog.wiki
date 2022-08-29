```Java
public interface ProductRepository {

    Optional<Product>  findById(Integer id);
    List<Product>  findAll();
    boolean update(Product product);
    Product save(Product product);
    boolean delete(Integer id);
}
```


    
    