# Forensic Timeline Reconstructor

A lightweight C utility for forensic log analysis that rebuilds a chronological sequence of events from timestamped log files to aid in issue investigation.

## Features

- **Load Log Files**: Parse structured log entries from a text file (`timestamp level message`).
- **Display Timeline**: View all loaded log entries in a formatted table.
- **Sort by Timestamp**: Chronologically order log events using timestamp comparison.
- **Keyword Search**: Search log messages for specific keywords.
- **Filter by Log Level**: Filter entries by severity level (`INFO`, `WARNING`, `ERROR`, `DEBUG`, `CRITICAL`).
- **Log Statistics**: Generate summary counts broken down by log level.

## Compile & Run

Compile using `gcc`:

```bash
gcc -o forensic_timeline forensic_timeline.c
```

Run the executable:

```bash
./forensic_timeline
```
