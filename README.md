# LogLens

LogLens is a python script that counts the records in a CSV log file. You can count each record in the file or just the records at a specific log level: `INFO`, `WARN`, or `ERROR`.

LogLens runs on your own computer. It only reads your uploaded CSV file. It does not modify the file, it only counts the record.

## Contents

- [Who can use](#who-can-use)
- [Requirements](#requirements)
- [How to Start](#How-to-Start)
- [Options](#options)
- [Input file format](#Help)
- [Help](#if-something-goes-wrong)
- [Reporting a problem](#reporting-a-problem)

## Who can use

This guide is for computing students and new technical interns. You should know what a CSV file is and be comfortable running commands with in a terminal. You do not need prior knowledge for LogLens.

## Requirements

- Python 3.10 or newer
- A terminal
- A copy of this repository on your computer

LogLens only uses the Python's standard library, so there is nothing to install with `pip`.

If you have not downloaded the repository yet, follow the [installation guide](docs/INSTALL.md) first.

## How to Start

1. Open a terminal in the repository root. This is the main project folder which contains a sample file `loglens.py`. All commands in this guide are run from here.
2. Run LogLens on the sample file:

   ```bash
   python loglens.py --file data/sample_logs.csv --level ERROR
   ```

3. Expected result:

   ```text
   Records matching ERROR: 2
   ```

If you see this line it means LogLens is working.

**Note:** On some computers the Python command can be `python3` or `py` instead of `python`. If `python` does not work, try one of the above.

## Options

| Option | What it does |
| --- |--- |
| `--file` (REQUIRED) | The path to the CSV file you want to check |
| `--level` (OPTIONAL)| Counts only one level: `INFO`, `WARN`, or `ERROR`. The level must be in uppercase. Leave this option out to count all records. |
| `--help` | Shows the available options |

For example, to count every record in the sample file, leave out `--level`:

```bash
python loglens.py --file data/sample_logs.csv
```

Output:

```text
Records matching ALL: 6
```

To see the options at any time:

```bash
python loglens.py --help
```

## Input file format

Your CSV file needs a header row with these three column names, spelled exactly like this:

- `timestamp`
- `level`: `INFO`, `WARN`, or `ERROR`
- `message`

The sample file [`data/sample_logs.csv`](data/sample_logs.csv) shows the format. Here are its first few lines:

```csv
timestamp,level,message
2026-01-03T09:00:00Z,INFO,Startup complete
2026-01-03T09:05:00Z,WARN,Memory usage high
2026-01-03T09:10:00Z,ERROR,Connection lost
```

To run LogLens on your own file, replace the sample path with the path to your file:

```bash
python loglens.py --file path/to/your-log.csv --level WARN
```

## Help

Most problems come from one of these:

- **The file cannot be found.** Check the path you typed after `--file`, and make sure your terminal is open in the repository root.
- **LogLens says columns are missing.** Check that your header row uses exactly `timestamp`, `level`, and `message`.
- **The level is not accepted.** Use `INFO`, `WARN`, or `ERROR`, in uppercase.
- **The `python` command does not work, or the version is too old.** Try `python3` or `py`, and check that you have Python 3.10 or newer.

For full setup steps and more help, see the [installation guide](docs/INSTALL.md).

## Reporting a problem

If you are still stuck, open an issue in this repository. Include:

- the command you ran
- the full error message
- your Python version

GitHub issues are public. **Do not attach** your real log files or paste private log data. Instead, describe the problem and include a small example with made-up rows that shows the same issue.
