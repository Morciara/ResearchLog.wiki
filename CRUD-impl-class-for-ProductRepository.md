```Java
@Repository
public class ProductRepositoryImpl implements ProductRepository {
    private static final Logger logger = LogManager.getLogger(ProductRepositoryImpl.class);
    
    private final JdbcTemplate jbdcTemplate;
    private final SimpleJdbcInsert simpleJdbcInsert;

    public ProductRepositoryImpl(JdbcTemplate jdbcTemplate, DataSource dataSource){
          this.jdbcTemplate = jdbcTemplate;
          //Build a SimpleJdbcInsert object from the specified data source
          this.simpleJdbcInsert = new SimpleJdbcInsert(dataSource)
                  .withTableName("products")
                  .usingGeneratedKeyColumns("id");
    }

    @Override
    public Optional<Product> findById(Integer id) {
      try {
         Product product = jdbcTemplate.queryForObject("SELECT * FROM products WHERE id = ?", 
                 new Object[]{id},
                 (rs, rowNum) -> {
                  Product p = new Product();
                  p.setId(rs.getInt("id"));
                  p.setName(rs.getString("name"));
                  p.setQuantity(rs.getInt("quantity"));
                  p.setVerstion(rs.getInt("version"));
                  return p;
                 });
           return Optional.of(product);
          } catch (EmptyResultDataAccessException e) {
              return Optional.empty();
          }
   }
   
   @Override
   public List<Product> findAll() {
       return jdbcTemplate.query ("SELECT * FROM products",
                (rs, rowNumber) -> {
                    Product.product = new Product();
                    product.setId(rs.getInt("id"));
                    product.setName(rs.getString("name")); 
                    product.setQuantity(rs.getInt("quantity"));
                    product.setVersion(rs.getInt("version"));
                    return product;
                  });
  }

  @Override
   public boolean update(Product product) {
       return jdbcTemplate.update ("UPDATE products SET name = ?, quantity = ?, version = ? WHERE id = ?", 
               product.getName(),
               product.getQuanity(),
               product.getVersion(),
               product.getId()) == 1;
    }
```






