You can use `waitpid(child_id)` to wait for specific child processes, and it won't leave zombies if used correctly. Here's how it works:

### How `waitpid(child_id, &status, options)` Works
- The `child_id` parameter specifies the child process to wait for. If you provide the specific process ID of a child, `waitpid` will wait for that child to change state (e.g., terminate).
- After the child process terminates, `waitpid` retrieves its exit status, removing the zombie process entry from the process table.
- If `child_id` is `-1`, `waitpid` waits for any child process.

---

### Handling Multiple Child Processes
If you have two child processes and use `waitpid` for each:

1. **Call `waitpid` for each child ID separately**:
   ```c
   waitpid(child1_pid, &status, 0);
   waitpid(child2_pid, &status, 0);
   ```
   This ensures that each child is properly reaped and does not remain a zombie.

2. **Using a Loop for Multiple Children**:
   If you don't know which child will terminate first, you can use:
   ```c
   while ((pid = waitpid(-1, &status, 0)) > 0) {
       printf("Child with PID %d terminated\n", pid);
   }
   ```
   This waits for any child process to terminate, one at a time, and reaps it.

---

### Common Mistakes Leading to Zombies
- **Not calling `waitpid`**: If you don’t explicitly or implicitly (e.g., in a loop) call `waitpid` for a terminated child, it will remain a zombie.
- **Calling `waitpid` incorrectly**: If you mistakenly wait for only one child and ignore others, the ignored ones can become zombies.

As long as you use `waitpid` correctly for each child process, no zombies will be left behind.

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