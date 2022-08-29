`@Configuration`
`@Profile("test")`
`public class xxxTestConfiguration{`
  `@Primary`
  `@Bean`
  `public DataSource datasource(){`

      `//setup a data source for tests`
      `DriverManagerDataSource dataSource = new DriverManagerDataSource()`
      `dataSource.setDriverClassName("org.h2.Driver");`
      `dataSource.setUrl("jdbc:h2:mem:db;DB_CLOSE_DELAY=-1");`
      `dataSource.setUsername("sa");`
      `dataSource.setPassword("");`
      
      `return dataSource;``
   `}`
`}`


