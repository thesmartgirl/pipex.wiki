Welcome to the pipex wiki!


https://www.geeksforgeeks.org/exit-status-child-process-linux/
https://www.geeksforgeeks.org/zombie-processes-prevention/
https://en.wikipedia.org/wiki/Process_group

-------------

### ** Standard Exit Code Conventions **
Here’s how exit statuses are typically interpreted:

- `0`: Success.
- `1`: General error or failure (e.g., invalid usage).
- `126`: Command found but not executable (e.g., permissions issue).
- `127`: Command not found.
- `>=128`: Program terminated by a signal (128 + signal_number).