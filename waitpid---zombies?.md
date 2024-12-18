If the `waitpid` calls are written as:

```c
waitpid(child_read, &status, 0);
waitpid(child_write, &status, 0);
```

Here’s what happens when `child_write` finishes before `child_read`:

### Behavior
1. **`waitpid(child_read, &status, 0)`**
   - The parent process will wait for `child_read` to terminate. 
   - If `child_write` finishes first, `waitpid(child_read)` will not return because it is specifically waiting for `child_read`.

2. **`waitpid(child_write, &status, 0)`**
   - This line will not be executed until `child_read` has terminated (since `waitpid(child_read)` blocks until `child_read` finishes).
   - Once the parent reaches this line, it will wait for `child_write`, but `child_write` has already terminated. In this case, `waitpid` will immediately reap `child_write` and return its exit status.

### Outcome
- The child processes won't become zombies because each `waitpid` eventually handles the respective child.
- However, the execution of the parent process might be delayed unnecessarily if `child_write` finishes before `child_read`. The parent will block on `waitpid(child_read)` first, even though `child_write` has already finished.

---

### Optimized Approach
If you want to handle children in the order they finish (regardless of their specific termination order), use:

```c
int status;
pid_t pid;

while ((pid = waitpid(-1, &status, 0)) > 0) {
    if (pid == child_read) {
        printf("Child read process terminated\n");
    } else if (pid == child_write) {
        printf("Child write process terminated\n");
    }
}
```

This approach waits for any child process to finish, handles them dynamically, and prevents blocking on one child while another has already terminated.