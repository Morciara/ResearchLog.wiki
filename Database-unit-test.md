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
      Assertions.assertsEquals("Product 2", p.getName(), "product name s/b Product 2");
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
       // create a new product and save it to the database
       Product product = new Product("Product 5", 5);
       product.setVersion(1);
       Product savedProduct = repository.save(product);

       // validate the saved product
       Assertions.assertsEquals("Product 5", savedProduct.getName(), "product name s/b Product 5");
       Assertions.assertsEquals(5, savedProduct.getQuantity().intValue(), "product quantity s/b 5");

       // validate that we can get it back out of the database
       Optional<Product> loadedProduct = repository.findById(savedProduct.getId());
       
       Assertions.assertsTrue(loadedProduct.isPresent(), " could not reload product from the db");
       Assertions.assertsEquals("Product 5", loadedProduct.getName(), "product name s/b Product 5");
       Assertions.assertsEquals(5, loadedProduct.getQuantity().intValue(), "product quantity s/b 5");
       Assertions.assertsEquals(1, loadedProduct.getVersion().intValue(), "product version s/b 1");
  }

  @Test
  @DataSet("products.yml")
  void testUpdateSuccess() {
       // update product and save it to the database
       Product product = new Product(1, "This is Product 1", 100, 5);
       boolean result = repository.update(product);

       // validate the updated product
       Assertions.assertsTrue(result,  " could not update the product from the db"); 

       // validate updated fields in product 1
       Optional<Product> loadedProduct = repository.findById(1));
       Assertions.assertsTrue(loadedProduct.isPresent(), " could not reload product from the db");
       Assertions.assertsEquals("This is Product 1", loadedProduct.getName(), "product name s/b This is Product 1");
       Assertions.assertsEquals(100, loadedProduct.getQuantity().intValue(), "product quantity s/b 100");
       Assertions.assertsEquals(5, loadedProduct.getVersion().intValue(), "product version s/b 5");
  }

  @Test
  @DataSet("products.yml")
  void testUpdateFailure() {
       // update product and save it to the database
       Product product = new Product(3, "This is Product 3", 100, 5);
       boolean result = repository.update(product);

       // validate the updated product
       Assertions.assertsFalse(result, " should not have update the product"); 
  }

  @Test
  @DataSet("products.yml")
  void testDeleteSuccess() {
       boolean result = repository.delete(1);
       Assertions.assertsTrue(result,  " delete should return true on success"); 
     
  // validate the product has been deleted
       Optional<Product> product = repository.findById(1));
       Assertions.assertsFalse(product.isPresent(),  " product 1 should have been deleted"); 
  }

 @Test
  @DataSet("products.yml")
  void testDeleteFailure() {
       boolean result = repository.delete(3);
       Assertions.assertsFalse(result,  " delete should return false because the delete failed"); 
    }
      
}
```