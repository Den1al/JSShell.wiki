##### Q: Why does JSShell ignores characters like `#` and `*`?
A: Actually, there is nothing wrong with JSShell, those characters are not being passed by the shell.
To run commands with those characters simply wrap the command with quotes:
```bash
[Client #ID] >> execute "COMMAND_WITH_#_AND_*"
```