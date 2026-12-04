# LogLens v1.0

LogLens is a local, command-line Python script that counts log records in a CSV file by log level (`INFO`, `WARN`, or `ERROR`).

It is designed for undergraduate computing students and new technical interns who understand basic CSV files and have used a terminal, but have not used LogLens.

## What LogLens Does (and Does Not Do)

- **Counts records by log level:** Reads a CSV log file and prints the count of records matching a specified log level (or counts all records when no level is specified).
- **Read-only operation:** Reads the input CSV without repairing, rewriting, or otherwise modifying it.
- **Local-only execution:** Does **not** transmit, upload, or store input data outside your computer.
- **Focused scope:** Counts records by log level only; it does **not** diagnose system failures.

## Requirements

- **Python 3.10 or newer**
- **Python standard library only:** No `pip install` step or third-party dependencies are needed.

For step-by-step instructions on obtaining the repository, locating the repository root directory (`where loglens.py is located`), and troubleshooting error messages, see the [Installation and Setup Guide (`docs/INSTALL.md`)](docs/INSTALL.md).

## Usage and Command-Line Arguments

Run all commands from the **repository root directory**, where `loglens.py` is located:

```bash
python loglens.py --file <path> [--level INFO|WARN|ERROR]
```

> **Note:** Commands in these examples use `python`. On some computers, the Python launcher is `python3` or `py` instead.

| Argument | Required? | Accepted Values | Behavior |
| :--- | :--- | :--- | :--- |
| `--file` | **Required** | Path to a CSV log file (for example, `data/sample_logs.csv`) | Specifies the CSV log file to read. |
| `--level` | Optional | `INFO`, `WARN`, or `ERROR` (uppercase) | Counts only records matching the specified log level. When omitted, LogLens counts all records (`ALL`). |
| `--help` | Optional | None | Displays valid command-line options. |

## Required CSV Input Format

LogLens requires a three-column CSV file with column headers named **exactly**:

- `timestamp`
- `level`
- `message`

Accepted log levels in the `level` column are `INFO`, `WARN`, and `ERROR` (uppercase).

### Sample Input (`data/sample_logs.csv`)

The repository includes `data/sample_logs.csv` (6 records) for verifying your setup:

```csv
timestamp,level,message
2026-01-03T09:00:00Z,INFO,Startup complete
2026-01-03T09:05:00Z,WARN,Memory usage high
2026-01-03T09:10:00Z,ERROR,Connection lost
2026-01-03T09:12:00Z,INFO,Retry started
2026-01-03T09:15:00Z,ERROR,Connection lost again
2026-01-03T09:20:00Z,WARN,Disk capacity low
```

## Quick Verification Test Case

From the repository root directory (where `loglens.py` is located), run the following commands against `data/sample_logs.csv` to verify execution and interpret the output:

1. **Count only `ERROR` records in the sample CSV file:**

   ```bash
   python loglens.py --file data/sample_logs.csv --level ERROR
   ```

   **Expected result:**

   ```text
   Records matching ERROR: 2
   ```

2. **Count all records by omitting the optional `--level` argument:**

   ```bash
   python loglens.py --file data/sample_logs.csv
   ```

   **Expected result:**

   ```text
   Records matching ALL: 6
   ```

3. **View valid command-line options:**

   ```bash
   python loglens.py --help
   ```

## Troubleshooting and Reporting Issues Safely

For folder setup instructions and a table of verbatim `loglens.py` error messages and fixes, see the [Troubleshooting section in the Installation and Setup Guide (`docs/INSTALL.md`)](docs/INSTALL.md#troubleshooting).

When reporting an error or asking for support:

- **Do not post private or sensitive log data publicly.**
- Provide a clear description of the problem along with a **sanitized, minimal example** that contains no private or sensitive information.
