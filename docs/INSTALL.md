# LogLens v1.0 Installation and Setup Guide

This guide walks undergraduate computing students and new technical interns through obtaining the LogLens repository, configuring the terminal environment in the repository root, formatting CSV files, and troubleshooting verbatim error messages.

For an overview of what LogLens does, command-line flag behavior, and required CSV column headers, see the [LogLens Project Overview (`README.md`)](../README.md).

## Prerequisites

Before you start, confirm that you have:

- **Python 3.10 or newer** installed on your computer.
- **A terminal application** for running command-line instructions.
- **No extra packages needed:** LogLens uses only the Python standard library. No `pip install` command, third-party dependencies, or network connection are needed to run the program.

> **Python launcher note:** Commands in this guide use `python`. On some computers, the Python launcher is `python3` or `py` instead.

## Step 1: Obtain the Repository Files

Obtain a local copy of the repository files on your computer from GitHub:

- **Download ZIP:** On the GitHub repository page, select **Code** $\to$ **Download ZIP**, and extract the downloaded archive to a folder on your computer; or
- **Clone with Git:** Clone the repository URL using Git in your terminal.

## Step 2: Set Up Your Terminal Environment in the Repository Root

All LogLens commands must be run from the **repository root**—the top-level project folder where `loglens.py` is located.

1. Open your terminal and change to the folder containing the extracted or cloned repository files:

   ```bash
   cd path/to/repository-root
   ```

2. Confirm that your current working directory contains the following repository structure:
   - `loglens.py` — Command-line Python script for counting CSV log records.
   - `README.md` — Project overview, flag reference, and CSV format specification.
   - `data/sample_logs.csv` — Included sample CSV log file (6 records) for setup verification.
   - `docs/INSTALL.md` — This installation, setup, and troubleshooting guide.
   - `docs/FACT_SHEET.md` — Authoritative technical fact sheet for LogLens v1.0.

## Step 3: Verify Your CLI Setup with the Included Sample File

From the repository root, run the following verified commands against `data/sample_logs.csv` to confirm that your Python 3.10+ environment and working directory are configured properly:

1. **Count `ERROR` records using the optional `--level` argument:**

   ```bash
   python loglens.py --file data/sample_logs.csv --level ERROR
   ```

   **Expected result:**

   ```text
   Records matching ERROR: 2
   ```

2. **Count all records by omitting `--level`:**

   ```bash
   python loglens.py --file data/sample_logs.csv
   ```

   **Expected result:**

   ```text
   Records matching ALL: 6
   ```

3. **Display valid command-line options:**

   ```bash
   python loglens.py --help
   ```

## Step 4: Format and Run Your Own CSV Log File

Once the sample verification passes, you can format and analyze your own CSV log file from the repository root:

1. **Format the CSV columns and levels:** Confirm that your CSV file is a three-column file with headers named **exactly** `timestamp`, `level`, and `message`, and that records in the `level` column use uppercase values (`INFO`, `WARN`, or `ERROR`).
2. **Run with `--file` (and optional `--level`):** Pass the relative or absolute path to your CSV file using the required `--file` argument without moving the file into the repository folder:

   ```bash
   python loglens.py --file path/to/your_logs.csv --level WARN
   ```

   Or omit `--level` to count all records in the file:

   ```bash
   python loglens.py --file path/to/your_logs.csv
   ```

LogLens reads the CSV file without modifying it and prints the matching record count (`Records matching <LEVEL|ALL>: <count>`) in your terminal.

## Troubleshooting

When an input or command fails, `loglens.py` prints a usage line (`usage: loglens.py [-h] --file FILE [--level {INFO,WARN,ERROR}]`) followed by a verbatim error message. Use the table below to match the exact terminal output to its cause and fix:

| Verbatim Terminal Error Output | Cause | How to Fix |
| :--- | :--- | :--- |
| `loglens.py: error: the following arguments are required: --file` | The CSV file path was given without the required `--file` flag. | Add `--file` before the file path (for example, `python loglens.py --file data/sample_logs.csv`). |
| `loglens.py: error: File not found: <path>` | The file path is incorrect, or the command was not run from the repository root where `loglens.py` and `data/sample_logs.csv` are located. | Verify that your terminal is in the repository root directory and check the spelling of the `--file` path. |
| `loglens.py: error: argument --level: invalid choice: '<value>' (choose from 'INFO', 'WARN', 'ERROR')` | The `--level` argument was given in lowercase (such as `error`) or used an unsupported level name. | Use an accepted uppercase level (`INFO`, `WARN`, or `ERROR`), or omit `--level` to count all records. |
| `loglens.py: error: CSV must contain timestamp, level, and message columns` | The input CSV file is missing one or more required header names. | Ensure the CSV header row contains the exact column names `timestamp`, `level`, and `message`. |
| `loglens.py: error: Cannot read file: <path>` | The program does not have permission to read the specified CSV file. | Check that the file has read permissions for your user account. |

## Reporting Errors Safely

If following all troubleshooting steps does not resolve the problem:

- **Do not post private or sensitive log data publicly.** Never attach raw production or internal CSV files to a public GitHub issue.
- Open a public GitHub issue and provide a clear description of the problem (the command you ran and the verbatim error message shown) along with a **sanitized, minimal example** of your CSV log so the team can investigate.
- For full argument rules and CSV format details, return to the [LogLens Project Overview (`README.md`)](../README.md#required-csv-input-format).
