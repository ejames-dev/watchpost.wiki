# Getting started

## Requirements

The [browser version](https://getwatchpost.dev) needs only a current web browser.
The command-line tool needs:

- Linux or Ubuntu WSL.
- Python 3.11 or newer. CI covers Python 3.11, 3.12, and 3.13.
- [uv](https://docs.astral.sh/uv/) and Git.

Dependency installation can require internet access.
Watchpost itself runs offline and does not require Nmap, an account, or an API key.

## Use the browser version

Open <https://getwatchpost.dev>. Nothing is installed.

1. Choose or drop the earlier scan, then the later scan. Each must be an Nmap XML export of 10 MiB or less.
2. Confirm that both scans used the same scan location, intended targets, and other Nmap settings.
3. Select **Compare**. Copy the report, or download it as `watchpost-report.md`.

The page runs Watchpost's own Python code in your browser with [Pyodide](https://pyodide.org/).
Every file it needs comes from the same site.
Scan files stay in the browser tab: there is no upload endpoint, and the page's content security policy blocks requests to other sites.

The browser version runs `compare` only. Use the command-line tool for `inspect` and its pre-flight.
Browser reports name source files by filename only, not by their local paths.
Use it only with scans of networks you own or have permission to assess.

## Install from PyPI

To use Watchpost with your own saved scans, install the published package into a virtual environment:
`python3 -m venv .venv && .venv/bin/python -m pip install 'watchpost-cli==0.0.1'`

The PyPI package is named `watchpost-cli`. The package named `watchpost` belongs to an unrelated project.
The installed command is `.venv/bin/watchpost`. Only Python is required for this method.
The package does not include the synthetic example files, so the demo below uses the repository.

## Install from the repository

```bash
git clone https://github.com/ejames-dev/watchpost.git
cd watchpost
uv sync --locked --dev --python 3.11
```

For an existing checkout, enter its root directory and run the sync command.
The `--dev` option also installs the test and lint tools.

## Inspect the synthetic baseline

```bash
uv run --offline watchpost inspect examples/baseline.xml
```

The command lists explicit IPv4 addresses and TCP port states in numerical order.
Each address shows the host status Nmap recorded, and each state shows the reason Nmap recorded,
such as `open (syn-ack)`.
It does not expand grouped port counts into individual observations.
All bundled addresses and states are fictional.

The output ends with a comparison pre-flight for that file alone:

```text
Comparison pre-flight (this file only):
  UTC window: 2026-01-01T00:00:00+00:00 -> 2026-01-01T00:00:01+00:00
  Scan: TCP connect; Nmap 7.95; 4 declared ports: 22, 80, 443, 3000
  Ready to compare: yes. compare also checks the other file and requires --confirm-same-context.
```

Run `inspect` on each of your own snapshots before comparing them.
If a file is unsuitable, the pre-flight prints `Ready to compare: no` with the reason.

## Compare two snapshots

```bash
uv run --offline watchpost compare examples/baseline.xml examples/after.xml \
  --confirm-same-context
```

Expected finding:

```text
STATE CHANGE 192.0.2.10 3000/tcp: closed (conn-refused) -> open (syn-ack)
  Host status: up (user-set) -> up (user-set)
```

The values in parentheses are the reasons Nmap recorded.
They show how Nmap classified each record, not why the port changed.

The flag records your confirmation of matching scan context.
For real inputs, confirm the location, intended targets, and remaining settings before you use it.
The flag does not override failed validation.
If the snapshots are incompatible, the error names what differs, such as both Nmap versions.

## Save a report

```bash
mkdir -p reports
uv run --offline watchpost compare examples/baseline.xml examples/after.xml \
  --confirm-same-context --output reports/wiki-demo.md
```

Open `reports/wiki-demo.md` in a text editor or Markdown viewer.
If the file already exists, choose a new filename. There is no force-overwrite option.

Compare the result with the [synthetic sample report](https://github.com/ejames-dev/watchpost/blob/main/examples/report.md).
The supplied input paths and contents determine the report content, not the output filename.

## Verify the installation

```bash
uv run --offline python -m unittest discover -s tests -v
```

Continue with [Reading reports](https://github.com/ejames-dev/watchpost/wiki/Reading-Reports).
For the full command reference, see the [README](https://github.com/ejames-dev/watchpost/blob/main/README.md).
