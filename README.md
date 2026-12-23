# kadekum

kadekum is a small command-line program that helps verify how systems behave under repeated requests. It sends multiple requests to a target service and tracks what happens, then reports back in a clear summary. You run it from your terminal, point it at a service, and it shows you how the service responds over time.

Think of it as a helper that checks whether a service handles traffic consistently—especially when multiple calls happen in quick succession. It works by sending batches of requests and noting which succeed and which fail, with a focus on how patterns of traffic affect behavior. You can adjust settings through a configuration file so the tool behaves the way you need for your situation.

The program is written in Go and distributed as a single file or binary named `kadekum`. You install it by copying that file to a location on your system’s executable path, or by building it yourself from source. No extra downloads or external tools are needed.

You configure it with a file named `.kadekumrc` in your home directory or the current working folder. If neither exists, defaults apply: it listens on port 6156 for local commands, sends up to 1500 items per batch, and stops waiting for a response after 45 seconds.

Here’s how you run it from the command line:

```bash
kadekum --target http://localhost:3000/health
```

You can also provide options directly on the command line instead of using a config file:

```bash
kadekum --target http://localhost:3000 --max-batch 500 --timeout 60
```

Run without arguments to see the help text, which lists all available options and their current values.

| Option | Description |
|--------|-------------|
| `--target` | The address to send requests to (required) |
| `--max-batch` | Maximum number of items to process in one batch (default: 1500) |
| `--timeout` | How long to wait for each batch in seconds (default: 45) |
| `--port` | Port to use for local control commands (default: 6156) |
| `--config` | Path to a custom config file (defaults to `.kadekumrc`) |
| `--quiet` | Suppress non-essential output |
| `--help` | Show this help and exit |

The program exits with one of three codes depending on what happened:

- `0` means everything completed as expected with no issues found
- `1` means the run finished but problems were detected (for example, some requests failed or behavior was inconsistent)
- `4` means something was wrong with the input (missing required option, invalid address, config file unreadable, and so on)

Here’s a typical run output when it finishes successfully:

```
Target: http://localhost:3000/health
Batch size: 500
Timeout: 45s

Requests sent: 500
Successful: 497
Failed: 3
Average latency: 23ms
Max latency: 145ms

Status: OK — all checks passed
Exit code: 0
```

When it detects problems, the same summary appears but with additional details about failures and a different exit code.

The program is designed to be straightforward: one file, simple configuration, no dependencies. It doesn’t support advanced features like retries, authentication, or complex request shaping. It’s meant for quick checks of how a service responds to repeated calls, not for building full test suites. If you need more control, consider using a dedicated testing framework instead.

If you want to modify the tool for your own needs, the source code is simple enough to extend. The binary compiles to a single executable, so you can move it between machines without worrying about environment setup. Just remember to keep the `.kadekumrc` file in place if you use custom settings.

Here is a tip from us. Start low and go slow. Send a few calls first and read what comes back. If all is well, send a few more. You will soon see the point where the door shuts. Jot it down. Next week, run it once more and see if it has moved. If it has, ask who changed it and why. A short chat now can save a long night later. And be kind to the box you are testing: give it a rest between runs, so the next one starts with a clean slate and you can trust what it says.
