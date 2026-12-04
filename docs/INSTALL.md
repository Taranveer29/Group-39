# Installing and Using LogLens

These instructions explain how to set up LogLens and count records in a CSV log file.
These instructions are intended for new LogLens users who are familiar with basic CSV files and terminal commands.

## Prerequisites

* Python 3.10 or newer.
* Access to a terminal.

LogLens uses only the Python standard library. No third-party dependencies or package installation are required.

The commands in this guide use `python`. Depending on your system, you man need to use `python3` or `py` instead. 

## 1. Download the project

1. Open the LogLens repository on GitHub.
2. Select **Code**, then **Download ZIP**.
3. Extract the downloaded ZIP file.

## 2. Locate the repository root

Open a terminal and navigate to the repository root, which is the directory containing `loglens.py`.
Run all commands in this guide from the repository root.

## 3. Run LogLens with the sample file

Use the provided [sample CSV file](../data/sample_logs.csv) to verify that LogLens runs correctly.

To count records with the `ERROR` level, run:

```bash
python loglens.py --file data/sample_logs.csv --level ERROR
```

Expected output:

```text
Records matching ERROR: 2
```

To count all records, omit the `--level` argument:

```bash
python loglens.py --file data/sample_logs.csv
```

Expected output:

```text
Records matching ALL: 6
```

## 4. Use your own CSV file

### CSV requirements

Your CSV file must contain the following column headers:

- `timestamp`
- `level`
- `message`

Use the exact column names shown above.

### Run LogLens

The `--file` argument specifies the path to your CSV file and is required. The `--level` argument is optional and accepts `INFO`, `WARN`, or `ERROR` in uppercase.

For example, if your CSV file is named `mylog.csv` and is located in the repository root, run:

```bash
python loglens.py --file mylog.csv --level ERROR
```
LogLens displays the number of records matching the specified level. If you omit `--level`, it counts all records.

LogLens reads the CSV file locally without modifying or uploading it. It counts log records but does not diagnose system failures or repair log files.

## Troubleshooting

| Error message | Recommended action |
| --- | --- |
| `File not found` | Verify that the file path is correct and that you are running the command from the repository root. |
| `CSV must contain timestamp, level, and message columns` | Check that the CSV contains all three required column headers with the exact names. |
| `Cannot read file` | Check that you have permission to read the specified file. |

To view the available command-line arguments, run:

```bash
python loglens.py --help
```

## Reporting an issue

If the problem can't be fixed, open an issue in the GitHub repository. Describe the problem, the command used, and the error message, removing any sensitive information.

**Do not post private or sensitive log data publicly.** If an example is needed, provide a sanitized, minimal example.

For an overview of LogLens, see the [project README](../README.md).
