```Java
@Repository
public class SourceRepositoryImpl implements SourceRepository {
    private static final Logger logger = LogManager.getLogger(SourceRepositoryImpl .class);
    
    private final JdbcTemplate jbdcTemplate;
    private final SimpleJdbcInsert simpleJdbcInsert;

    public SourceImpl(JdbcTemplate jdbcTemplate, DataSource dataSource){
          this.jdbcTemplate = jdbcTemplate;
          //Build a SimpleJdbcInsert object from the specified data source
          this.simpleJdbcInsert = new SimpleJdbcInsert(dataSource)
                  .withTableName("source")
                  .usingGeneratedKeyColumns("sourceId");
    }

    @Override
    public Optional<Product> findById(Integer id) {
      try {
         Source source = jdbcTemplate.queryForObject("SELECT * FROM source WHERE id = ?", 
                 new Object[]{id},
                 (rs, rowNum) -> {
                  Source s = new Source ();
                  s.sourceId(rs.getInt("sourceId"));
                  s.setLibraryId(rs.getInt("libraryId"));
                  s.setSourceName(rs.getString("sourceName"));
                  s.setAuthorName(rs.getString("authorName"));
                  s.setCallNbr(rs.getString("callNbr"));
                  s.setWebSite(rs.getString("webSite"));
                  s.setNotes(rs.getString("notes"));
                  return s;
                 });
           return Optional.of(source);
          } catch (EmptyResultDataAccessException e) {
              return Optional.empty();
          }
   }
   
   @Override
   public List<Source> findAll() {
       return jdbcTemplate.query ("SELECT * FROM source",
                (rs, rowNumber) -> {
                    Source.source= new Source();
                    source.sourceId(rs.getInt("sourceId"));
                    source.setLibraryId(rs.getInt("libraryId"));
                    source.setSourceName(rs.getString("sourceName"));
                    source.setAuthorName(rs.getString("authorName"));
                    source.setCallNbr(rs.getString("callNbr"));
                    source.setWebSite(rs.getString("webSite"));
                    source.setNotes(rs.getString("notes"));
                    return source;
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






