```Java
@ExtendWith({DBUnitExtension.class, SpringExtension.class})
@SpringBootTest
@ActiveProfiles("test")
public class ProductRepostitoryTest {
  @Autowired
  private DataSource dataSource
  
  @Autowired
  private ProductRepository repository;

  public ConnectionHolder getConnectionHolder() {
    // Return a function that retrieves a connection from our data source
    return () -> dataSource.getConnection();
  }

  @Test
  @DataSet("products.yml")
  void testFindAll() {
      List<Product> products = repository.findAll()
      Assertions.assertsEquals(2, products.size(), "we should find 2 products in the the db");
}
```