#    class Shell(builtins.object)
      Shell(prefix='=>', notice='')
      
      The main class for CmdBomb. Provides an interactive shell for your application.
      
      Methods defined here:
      
      register_command(self, command, name='')
          Registers a command for use in the shell.
      
      register_commands(self, commands)
          Registers a `Cmd` object for use in the shell.
      
      start(self)
          Starts the shell.


