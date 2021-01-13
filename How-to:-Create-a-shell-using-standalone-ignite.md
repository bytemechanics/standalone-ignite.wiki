# Issue
You want to create a shell to be able to launch several commands with its own implementation

# Resolution
1. Create a main class extending `org.bytemechanics.standalone.ignite.shell.ShellAdapter`:
   ```Java
   import org.bytemechanics.standalone.ignite.shell.ShellAdapter;
   import org.bytemechanics.standalone.ignite.shell.ShellConsole;
   (...)
   public class MyShell extends ShellAdapter{
        
        @Override
        protected Map<Class<? extends Ignitable>,Standalone.StandaloneBuilder> getIgnitableShellCommands(){
            //Override this method to return all ignitable shell commands that are available in your shell
            Map<Class<? extends Ignitable>,Standalone.StandaloneBuilder> reply=new HashMap<>();
            
            reply.put(MyCommand1.class,MyCommand1.getStandaloneBuilder());
            (...)            
            
            return reply;
        }

	public static final void main(final String... _args) {
            Standalone.builder(MyShell::new)
                          .name("My shell") //To show banner in shell (optional)
                          .description("My shell descrtiption") //To show on help (optional)
                          .showBanner(true) //Enable banner
                          .arguments(_args) //pass arguments to the standalone
                          .console(ShellConsole::new) //Instantiate default shell console using {} as placeholder for messages and without verbose
                       .build()
                           ignite();
        }
   }
   ```
1. Create a commands by extending `org.bytemechanics.standalone.ignite.IgnitableAdapter` or implementing `org.bytemechanics.standalone.ignite.Ignitable`
   ```Java
   import org.bytemechanics.standalone.ignite.IgnitableAdapter;
   (...)
   public class MyCommand1 extends IgnitableAdapter {
	
	@Override
	public void startup() {
   	    //Do your command actions
     	    //You can interact with the command console by recovering the method getConsole(), if you want to read from console cast it to ShellConsole
            (...)
	}
	
        public static final Standalone.StandaloneBuilder getStandaloneBuilder() {
             // This method is not necessary is a recommendation in order to have the command configuration with the implementation
             return Standalone.builder(MyCommand1::new)
                                 .name("MyCommand 1") //To show banner in shell (optional)
                                 .description("My command 1 description") //To show on help (optional)
                                 .parameters(ParameterEnum1.class) //Parameters that can receive the command via command line 
                                 .parameters(ParameterEnum2.class); //Parameters that can receive the command via command line 
	}

        public static final void main(final String... _args) {
             // This method is not necessary is a recommendation in order to have the command configuration with the implementation
             getStandaloneBuilder()
                       .arguments(_args)
                       .showBanner(true)
                   .build()
                       .ignite();
	}
   }
   ```
1. Now you can invoke your command directly from the command line or through shell:
   * From command-line
     ```
     > java <myCommandPackage>.MyCommand1 arg1 arg2
     ```
   * Through shell **batch**
     ```
     > java <myShellPackage>.MyShell mycommand1 arg1 arg2;mycommand1 arg3 arg4
     ```
     This action will execute two times MyCommand1:
     * One with arguments "arg1 arg2"
     * One with arguments "arg3 arg4"
     You can invoke directly multiple commands by splitting with ;
   * Through shell **interactive**  
     ```
     > java <myShellPackage>.MyShell mycommand1 arg1 arg2;mycommand1 arg3 arg4
     =======================
     My shell
     =======================
     (...)
     >> mycommand1 arg1 arg2
     //Command1 execution with arguments "arg1 arg2" 
     (...)
     >> mycommand1 arg3 arg4
     //Command1 execution with arguments "arg3 arg4" 
     (...)
     >> exit
     ```