```Java
@Repository
public class ProductRepositoryImpl implements ProductRepository {
    private static final Logger logger = LogManager.getLogger(ProductRepositoryImpl.class);
    
    private final JdbcTemplate jbdcTemplate;
    private final SimpleJdbcInsert simpleJdbcInsert;

    public SourceImpl(JdbcTemplate jdbcTemplate, DataSource dataSource){
          this.jdbcTemplate = jdbcTemplate;
          //Build a SimpleJdbcInsert object from the specified data source
          this.simpleJdbcInsert = new SimpleJdbcInsert(dataSource)
                  .withTableName("products")
                  .usingGeneratedKeyColumns("id");
    }

    @Override
    public Optional<Product> findById(Integer id) {
      try {
         Source source = jdbcTemplate.queryForObject("SELECT * FROM source WHERE id = ?", 
                 new Object[]{id},
                 (rs, rowNum) -> {
                  Source p = new Source ();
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

  @Override
   public boolean save(Product product) {
      //build the source  parameters we want to save
      Map<String, Object> parameters = new HashMap<>(1);
      parameters.put("name", product.getName());
      parameters.put("quantity", product.getQuantity());
      parameters.put("version", product.getVersion());

      //execute the query and get the generated key
      Number newId = simpleJdbcInsert.executeAndReturnKey(parameters);
      
      logger.info("Inserting source into database, generated key is: {}", newId);

      // update the source ID with the new key
      source .setID((Integer) newId);

      //return the complete source 
      return source ;
  }

 @Override
   public boolean delete(Integer id) {
       return jdbcTemplate.update ("DELETE FROM source WHERE id = ?", id) == 1;
    }
```






