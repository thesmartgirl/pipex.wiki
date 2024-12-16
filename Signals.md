<html>
<body>
<!--StartFragment--><html><head></head><body><p>In Linux, <strong>signals</strong> are a form of inter-process communication (IPC) used to notify or control processes. A signal is an asynchronous event delivered to a process by the kernel, typically in response to an event, system call, or user action. Each signal has a predefined numeric identifier and a specific purpose.</p>
<hr>
<h3><strong>How Signals Work</strong></h3>
<ol>
<li>A process can send a signal to another process (or itself) using system calls like <code inline="">kill</code>.</li>
<li>The kernel can send signals to processes for events like hardware interrupts, invalid memory access, or user commands.</li>
<li>When a process receives a signal, it can:
<ul>
<li><strong>Handle</strong> the signal using a signal handler function.</li>
<li><strong>Ignore</strong> the signal (except for a few signals like <code inline="">SIGKILL</code> and <code inline="">SIGSTOP</code>).</li>
<li><strong>Terminate</strong> (the default behavior for many signals).</li>
</ul>
</li>
</ol>
<hr>
<h3><strong>Common Signals</strong></h3>
<p>Here are some of the most commonly used signals in Linux:</p>

Signal Name | Signal Number | Default Action | Description
-- | -- | -- | --
SIGHUP | 1 | Terminate | Hangup detected (e.g., terminal disconnected).
SIGINT | 2 | Terminate | Interrupt from keyboard (Ctrl + C).
SIGQUIT | 3 | Core dump | Quit from keyboard (Ctrl + ).
SIGKILL | 9 | Terminate (cannot block) | Immediately terminate the process.
SIGTERM | 15 | Terminate | Termination request (graceful).
SIGSTOP | 19 | Stop (cannot block) | Stop the process (Ctrl + Z).
SIGCONT | 18 | Continue | Resume a stopped process.
SIGSEGV | 11 | Core dump | Invalid memory access (segmentation fault).
SIGPIPE | 13 | Terminate | Broken pipe (write to a closed pipe).
SIGALRM | 14 | Terminate | Alarm clock (used by alarm() for timers).
SIGUSR1 | 10 | Terminate | User-defined signal 1.
SIGUSR2 | 12 | Terminate | User-defined signal 2.


<hr>
<h3><strong>Sending Signals</strong></h3>
<p>Signals can be sent using various methods, including:</p>
<ol>
<li>
<p><strong>Using the <code inline="">kill</code> command</strong>:</p>
<ul>
<li>Syntax: <code inline="">kill -SIGNAL PID</code></li>
<li>Example: <code inline="">kill -SIGTERM 1234</code> sends the <code inline="">SIGTERM</code> signal to the process with PID 1234.</li>
</ul>
</li>
<li>
<p><strong>Using keyboard shortcuts</strong>:</p>
<ul>
<li><code inline="">Ctrl + C</code>: Sends <code inline="">SIGINT</code>.</li>
<li><code inline="">Ctrl + Z</code>: Sends <code inline="">SIGSTOP</code>.</li>
</ul>
</li>
<li>
<p><strong>Using system calls</strong>:</p>
<ul>
<li><code inline="">kill(pid, signal)</code>: Sends a signal programmatically.</li>
<li>Example:
<pre><code class="language-c">#include &lt;signal.h&gt;
kill(1234, SIGTERM);  // Sends SIGTERM to process 1234
</code></pre>
</li>
</ul>
</li>
<li>
<p><strong>Using the <code inline="">raise()</code> function</strong>:</p>
<ul>
<li>A process can send a signal to itself:
<pre><code class="language-c">#include &lt;signal.h&gt;
raise(SIGUSR1);  // Sends SIGUSR1 to the current process
</code></pre>
</li>
</ul>
</li>
</ol>
<hr>
<h3><strong>Handling Signals</strong></h3>
<p>A process can define custom actions for signals using signal handlers. For example:</p>
<h4>Example in C:</h4>
<pre><code class="language-c">#include &lt;signal.h&gt;
#include &lt;stdio.h&gt;
#include &lt;unistd.h&gt;

void handle_sigint(int sig) {
    printf("Caught signal %d (SIGINT)\n", sig);
}

int main() {
    signal(SIGINT, handle_sigint);  // Set custom handler for SIGINT
    while (1) {
        printf("Running...\n");
        sleep(1);
    }
    return 0;
}
</code></pre>
<ul>
<li>Running this program and pressing <code inline="">Ctrl + C</code> will execute <code inline="">handle_sigint()</code> instead of terminating the process.</li>
</ul>
<hr>
<h3><strong>Signals That Cannot Be Ignored</strong></h3>
<ul>
<li><code inline="">SIGKILL</code> (9): Forces a process to terminate immediately.</li>
<li><code inline="">SIGSTOP</code> (19): Forces a process to pause.</li>
</ul>
<p>These signals are managed directly by the kernel and cannot be caught, ignored, or handled by processes.</p>
<hr>
<h3><strong>Practical Usage</strong></h3>
<ol>
<li>
<p><strong>Stopping processes</strong>:</p>
<ul>
<li><code inline="">kill -SIGSTOP &lt;PID&gt;</code> pauses a process.</li>
<li><code inline="">kill -SIGCONT &lt;PID&gt;</code> resumes a paused process.</li>
</ul>
</li>
<li>
<p><strong>Debugging</strong>:</p>
<ul>
<li>Signals like <code inline="">SIGSEGV</code> are critical for debugging segmentation faults.</li>
</ul>
</li>
<li>
<p><strong>Custom IPC</strong>:</p>
<ul>
<li>Signals like <code inline="">SIGUSR1</code> and <code inline="">SIGUSR2</code> are often used for custom-defined inter-process communication.</li>
</ul>
</li>
</ol>
<p>Signals are a versatile tool in Linux, enabling communication, error handling, and process control.</p></body></html><!--EndFragment-->
</body>
</html>