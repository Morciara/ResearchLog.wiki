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
      List<Product> products = repository.findAll();
      Assertions.assertsEquals(2, products.size(), "we should find 2 products in the the db");

 @Test
  @DataSet("products.yml")
  void testFindByIdSuccess() {
      Optional<Product> product = repository.findById(2);
      
      //validate that we found it
      Assertions.assertsTrue(product.isPresent(), " product 2 should be found");

      // validate the product values
      Product p = product.get();
      Assertions.assertsEquals(2, p.getId().intValue(), "product id s/b 2");
      Assertions.assertsEquals("Product 2", p.getName, "product name s/b Product 2");
      Assertions.assertsEquals(5, p.getQuantity().intValue(), "product quantity s/b 5");
      Assertions.assertsEquals(2, p.getVersion().intValue(), "product version s/b 2");
  }

 @Test
  @DataSet("products.yml")
  void testFindByIdFailure() {
      Optional<Product> product = repository.findById(3);
      
      //validate that we found it
      Assertions.assertsFalse(product.isPresent(), " product 2 should not be found");

@Test
  @DataSet("products.yml")
  void testSaveSuccess() {
      

Optional<Product> product = repository.findById(2);
      
      //validate that we found it
      Assertions.assertsTrue(product.isPresent(), " product 2 should be found");

      // validate the product values
      Product p = product.get();
      Assertions.assertsEquals(2, p.getId().intValue(), "product id s/b 2");
      Assertions.assertsEquals("Product 2", p.getName, "product name s/b Product 2");
      Assertions.assertsEquals(5, p.getQuantity().intValue(), "product quantity s/b 5");
      Assertions.assertsEquals(2, p.getVersion().intValue(), "product version s/b 2");
  }

      
      
}
```