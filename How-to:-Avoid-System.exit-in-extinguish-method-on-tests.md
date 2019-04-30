# Issue
If you try to test the main method and you are extinguishing this method the test always fail with during surefire fork:
```
[ERROR] Failed to execute goal org.apache.maven.plugins:maven-surefire-plugin:2.19.1:test (default-test) on project <your-project>: Error occurred in starting fork, check output in log -> [Help 1]
[ERROR] 
[ERROR] To see the full stack trace of the errors, re-run Maven with the -e switch.
[ERROR] Re-run Maven using the -X switch to enable full debug logging.
[ERROR] 
[ERROR] For more information about the errors and possible solutions, please read the following articles:
[ERROR] [Help 1] http://cwiki.apache.org/confluence/display/MAVEN/MojoFailureException
```

# Resolution
1. Create a new Exception to use on `System.exit(int)`
   ```Java
   public class MyExitException extends RuntimeException{
	
	private final int exitCode;
	
	public MyExitException(final int _exitCode){
		this.exitCode=_exitCode;
	}

	public int getExitCode() {
		return exitCode;
	}
   }
   ```
1. Create a new class extending `java.lang.SecurityManager`
   ```Java
   import java.security.Permission;

   public class MySecurityManager extends SecurityManager {

	public MySecurityManager (){
		super();
	}
	
	@Override
	public void checkExit(int status) {
		throw new MyExitException(status);
	}
	
	@Override 
	public void checkPermission(Permission perm) {
        	// Allow other activities by default
	}
   }
   ```
1. In all your exit affected tests (because the testing order usually is not deterministic) initialize security manager with the new one and catch your exceptions to verify the status code
   ```Java
   public class MyTestedTest {	
	
	@BeforeClass
	public static final void setUp() {
		MySecurityManager secManager = new MySecurityManager ();
		System.setSecurityManager(secManager);
	}
	
	@Test
	public void executeTest() throws Exception {
		System.out.println("MyTestedTest >> executeTest");
		try{
			MyTestedClass.main("-param1:my-param1-value", "-param2:my-param2-value");
		}catch(SkipExitInTests e){
			Assert.assertEquals(0,e.getExitCode());
		} 
	}
   }
   ```

# References
* [StackOverflow: How to prevent calls to System.exit() from terminating the JVM?](https://stackoverflow.com/questions/5549720/how-to-prevent-calls-to-system-exit-from-terminating-the-jvm)