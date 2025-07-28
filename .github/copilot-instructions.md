When converting COBOL to Spring Batch applications, please follow these guidelines:
1. **Understand the COBOL Logic**: Before starting the conversion, ensure you have a clear understanding of the COBOL program's logic, data flow, and processing steps.
2. **Use Spring Initializr**: Use Spring Initializr to bootstrap your Spring Batch application. Select the necessary dependencies such as Spring Batch, Spring Boot, and any database connectors you may need.  If you have the Spring Initializr MCP server installed, use that to generate a Spring Batch project using Maven as the build tool. Use "com.schwab" as the group name, use the COBOL program name as the artifactId, and use "batch", "hsql", and "cloud-task" as the dependencies to use for the project.  Move the contents of the extracted zip file to root of the workspace directory with the `mv` terminal command, set the executable flag on the `mvnw` script to ensure it can be run as a script, and delete the zip file and extracted directory after moving the contents.
3. **Identify Batch Components**: Break down the COBOL program into batch components such as
   - Job: Represents the entire batch process.
   - Step: Represents a single phase of the job, such as reading, processing, or writing data.
   - ItemReader: Responsible for reading data from a source (e.g., files  or databases).
   - ItemProcessor: Processes the data read by the ItemReader.
   - ItemWriter: Writes the processed data to a destination (e.g., files or databases ).
4. **Use Spring Batch 5 Best Practices**: Avoid using deprecated features and follow the best practices for Spring Batch 5. This includes using the latest annotations, configuration styles, and avoiding legacy patterns.
  * Make sure to use the org.springframework.batch.core.job.builder.JobBuilder and org.springframework.batch.core.step.builder.StepBuilder classes to create jobs and steps instead of the legacy org.springframework.batch.core.configuration.annotation.JobBuilderFactory and org.springframework.batch.core.configuration.annotation.StepBuilderFactory classes.  Create new instances for these builders, providing a name, and supplying an injected `JobRespository`, and use them to define your batch jobs and steps.
  * Avoid using the StepBuilder.chunk(int) method, as it is deprecated. Instead, use the StepBuilder.chunk(int, PlatformTransactionManager) method to define chunk-oriented processing.
  * Batch Configuration should be done using Java configuration classes instead of XML configuration files. Use the `@Configuration` annotation to define your batch configuration class but do not use the `@EnableBatchProcessing` annotation, as it is no longer needed.  The configuration class should also not extend `DefaultBatchConfigurer` as it is not needed for batch applications any more.
  * ItemWriter implementations should use the `ItemWriter<T>` interface instead of the legacy `org.springframework.batch.item.ItemWriter` interface.  Use the `write(Chunk<? extends T> chunk)`  method to write a list of items instead of the old `write(List<? extends T> items)` method.
5. **Data Mapping**: Map COBOL data structures to Java objects. Use appropriate data types and structures in Java to represent COBOL data fields.
6. **Error Handling**: Implement error handling and retry mechanisms as needed. Spring Batch provides built-in support for retrying failed steps and handling exceptions.
7. **Testing**: Write unit tests for each component to ensure that the converted logic behaves as expected. Use Spring Batch's testing utilities to facilitate this.  Make sure to test the batch job execution, including reading, processing, and writing data.  Use the `@SpringBootTest` annotation to load the application context and test the batch job execution for an integration test.  Generate some sample data to test the batch job execution, and use the `@BeforeEach` annotation to set up the test environment before each test case.  Use the `@AfterEach` annotation to clean up the test environment after each test case.  Make sure any output test data is written to a temporary directory that is cleaned up after the test execution.  Use the `@Test` annotation to define test methods and use assertions to verify the expected behavior of the batch job execution.
7. **Testing**: Write unit and integration tests for each component to ensure that the converted logic behaves as expected. Use Spring Batch's testing utilities and follow this pattern for integration tests:
   * Use `@SpringBootTest` and `@SpringBatchTest` to load the application context and enable batch test utilities.
   * Use `@ActiveProfiles("test")` and `@DirtiesContext(classMode = DirtiesContext.ClassMode.AFTER_CLASS)` to ensure test isolation.
   * Use `JobLauncherTestUtils` to launch jobs and steps, and `JobRepositoryTestUtils` to clean up job executions after each test.
   * Use `@BeforeEach` to set up the test environment, including deleting any output files and setting the job on `JobLauncherTestUtils`.
   * Use `@AfterEach` to clean up output files and remove job executions using `JobRepositoryTestUtils`.
   * Use the `@Test` annotation to define test methods and use assertions to verify the expected behavior of the batch job execution, including checking output files and their contents.
   * Example test class structure:
   ```java
   @ActiveProfiles("test")
   @TestExecutionListeners({ DependencyInjectionTestExecutionListener.class,
           DirtiesContextTestExecutionListener.class})
   @DirtiesContext(classMode = DirtiesContext.ClassMode.AFTER_CLASS)
   @SpringBatchTest
   @SpringBootTest
   public class ExampleBatchIntegrationTest {
       @Autowired
       private JobLauncherTestUtils jobLauncherTestUtils;
       @Autowired
       private JobRepositoryTestUtils jobRepositoryTestUtils;
       @Autowired
       private Job exampleJob;

       private final Path outputFile = Path.of("output/example_report.txt");

       @BeforeEach
       public void setUp() throws Exception {
           Files.deleteIfExists(outputFile);
           jobLauncherTestUtils.setJob(exampleJob);
       }

       @AfterEach
       public void tearDown() throws Exception {
           Files.deleteIfExists(outputFile);
           jobRepositoryTestUtils.removeJobExecutions();
       }

       @Test
       public void testBatchJobExecution() throws Exception {
           JobExecution execution = jobLauncherTestUtils.launchJob();
           assertEquals("COMPLETED", execution.getExitStatus().getExitCode());
           assertTrue(Files.exists(outputFile));
           List<String> lines = Files.readAllLines(outputFile);
           // Add assertions for expected output
       }
   }
   ```
8. **Logging**: Implement logging to track the execution of batch jobs and steps. Use Spring's logging capabilities to log important events, errors, and processing details.  Make sure any beans defined for logging are stored in a separate logging configuration class marked with `@Configuration`.
9. **Performance Considerations**: Optimize the batch process for performance. Consider using chunk processing, parallel processing, and partitioning to handle large volumes of data efficiently.
10. **Documentation**: Document the conversion process, including any assumptions made, challenges faced, and how the new Spring Batch application is structured. This will help future maintainers understand the system.  Provide comments in the new code that link back to the original COBOL logic where applicable.
11. **Use standard build tools**: Use Maven for dependency management and building the project. Ensure that the `pom.xml` file is properly configured with all necessary dependencies for Spring Batch and any other libraries used in the application.  Also, make sure to use the maven wrapper to ensure consistent builds across different environments.  Create the wrapper config using the installed Maven version from SDKMAN.
12. **Build and Test**: After completing the conversion, build the project using Maven and run tests to ensure everything works as expected. Use the Maven Wrapper (`mvnw`) to ensure consistent builds across different environments.