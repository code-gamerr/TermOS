# TERMOS

**Terminal Operating System Simulator**

TERMOS is a simulated mini operating system that runs entirely inside a terminal. It is a Python project for learning and demonstration — **not** a real kernel, and it does **not** replace or modify the host operating system.

All filesystem, processes, memory, users, permissions, and networking are simulated in memory.

## Features

- Boot sequence driven by real Kernel initialization
- Interactive shell with history, TAB completion, pipes, and redirection
- In-memory virtual filesystem (`/bin`, `/home`, `/etc`, `/tmp`, `/var`)
- Users, groups, and Unix-like permissions
- Process table + Round Robin scheduler
- Simulated 128 MB RAM (First Fit / Best Fit)
- Built-in programs: `hello`, `calc`, `sysinfo`, `uptime`, `neofetch`, `editor`, `fortune`
- Simulated network (`eth0`, `ping`, `netstat`, `route`)
- System monitor: `monitor`, `monitor --live`
- Shell scripting engine with variables, `if`/`for`/`while`, aliases, and `test`/`[ ]`

## Installation

**Requirements:** Python 3.11 or newer

### Install from source

```bash
git clone https://github.com/OWNER/termos.git
cd termos
pip install -e .
```

### Install from PyPI (once published)

```bash
pip install termos
```

## Usage

### Run TERMOS

After installation, start TERMOS with:

```bash
termos
```

Or run directly from the repository:

```bash
python3 termos/main.py
```

### Command-line options

```bash
termos --help              # Show help message
termos --no-boot           # Skip animated boot sequence
termos --verbose           # Enable kernel event output
termos --debug             # Show Python tracebacks on errors
```

### Default credentials

- Username: `root`, Password: `root`
- Username: `guest`, Password: `guest`

### Example session

```text
root@termos:~$ neofetch
root@termos:~$ mkdir projects
root@termos:~$ cd projects
root@termos:~/projects$ write hello.txt "Hello from TERMOS"
root@termos:~/projects$ echo "Second line" >> hello.txt
root@termos:~/projects$ cat hello.txt | grep TERMOS
root@termos:~/projects$ calc 25 + 17
root@termos:~/projects$ free
root@termos:~/projects$ ping 10.0.0.1
root@termos:~/projects$ demo
```

## Available Commands

| Category | Commands |
|----------|----------|
| Filesystem | `ls`, `cd`, `pwd`, `mkdir`, `touch`, `cat`, `write`, `rm`, `rmdir`, `tree` |
| Users | `whoami`, `id`, `su`, `passwd`, `chmod`, `chown`, `users`, `groups` |
| Processes | `ps`, `top`, `kill`, `jobs`, `scheduler`, `sleep` |
| Memory | `free`, `memory`, `memmap` |
| Network | `ifconfig`, `ping`, `netstat`, `route` |
| Programs | `hello`, `calc`, `sysinfo`, `uptime`, `neofetch`, `editor`, `fortune` |
| Shell | `help`, `man`, `history`, `grep`, `head`, `tail`, `wc`, `dmesg`, `verbose`, `demo`, `monitor` |
| Scripting | `sh`, `source`, `alias`, `export`, `if`, `for`, `while`, `test`/`[ ]` |

## Development

### Running tests

```bash
cd termos
python3 -m unittest discover -s tests -v
```

All 46 tests should pass.

### Project structure

```
termos/
├── main.py              Entry point + boot UX
├── kernel/              Lifecycle, logger, subsystem ownership
├── shell/               Prompt, parser, completion, man, demo
├── filesystem/          In-memory VFS
├── users/               Accounts and groups
├── permissions/         Central access checks
├── processes/           PIDs + Round Robin scheduler
├── memory/              Simulated RAM allocator
├── programs/            Controlled built-in programs
├── network/             Fake eth0 / packets / connections
├── monitor/             Live metrics dashboard
├── core/                Constants, errors, colors, config
└── tests/               Unit tests
```

## Design principles

- **Simulation only:** No host disk writes, no real sockets, no OS process scheduling
- **Permission checks:** Centralized in `permissions.py`
- **Program execution:** Goes through `Kernel.run_program` (process + memory + scheduler)
- **Config:** Lives in the VFS at `/etc/termos.conf`

## Limitations

- No persistence across restarts
- No virtual memory / paging
- TAB completion needs `readline` (limited on some Windows setups)
- Networking replies are deterministic fakes
- The text editor is intentionally minimal

## License

MIT License - Built for educational use.

## Contributing

Contributions are welcome! Please ensure all tests pass before submitting a PR:

```bash
python3 -m unittest discover -s termos/tests -v
```
