# Watchpost

**Local-first, evidence-backed reviews of changes between saved Nmap scans.**

Watchpost helps students and home-lab operators review networks they own or have permission to assess.
It reads saved IPv4/TCP observations, compares compatible snapshots, and writes Markdown reports.
It does not launch scans, upload data, or decide whether a network is secure.

Use it from the command line, or try it in your browser at **<https://getwatchpost.dev>** with nothing to install.

## Start here

| Guide | What you will do |
|---|---|
| [Browser version](https://getwatchpost.dev) | Compare two saved scans without installing anything. Files stay in your browser tab |
| [Getting started](https://github.com/ejames-dev/watchpost/wiki/Getting-Started) | Use the browser version, install from PyPI or the repository, and run the offline demo |
| [Reading reports](https://github.com/ejames-dev/watchpost/wiki/Reading-Reports) | Separate explicit changes from missing observations |
| [Scenarios](https://github.com/ejames-dev/watchpost/wiki/Scenarios) | Practice expected deployment, backend exposure, and incomplete-scan reviews |
| [Troubleshooting and safety](https://github.com/ejames-dev/watchpost/wiki/Troubleshooting-and-Safety) | Resolve validation errors without weakening the evidence rules |

## The workflow

```text
Saved earlier XML + saved later XML
                ↓
Validate completion, metadata, and port coverage
                ↓
Compare explicit observations
                ↓
Save a new Markdown report
                ↓
Human review against the intended access policy
```

The user confirms the same scan location, intended targets, and remaining scan settings.
Matching XML metadata alone cannot establish those conditions.

## Project status

Watchpost v0.0.1 is published on [PyPI](https://pypi.org/project/watchpost-cli/0.0.1/) as `watchpost-cli`.
See its [GitHub release notes](https://github.com/ejames-dev/watchpost/releases/tag/v0.0.1).
It includes inspection, comparison, Markdown reporting, and the three synthetic walkthroughs.

A browser version of `compare` runs at [getwatchpost.dev](https://getwatchpost.dev).
It runs the same Python code in WebAssembly, served entirely from that site.

This wiki is a guide to `main`.
The [repository README](https://github.com/ejames-dev/watchpost/blob/main/README.md) and
[version-controlled documentation](https://github.com/ejames-dev/watchpost/tree/main/docs) are the source of truth.
For a specific release, use the documentation at its tag, such as [v0.0.1](https://github.com/ejames-dev/watchpost/tree/v0.0.1).

## Core rule

**Report what the evidence shows—not what you assume happened.**

Missing observations are not confirmed closures.
IP addresses are not device identities. Port numbers are not application identities.
An observed change is not proof of vulnerability or compromise.

[Run your first offline comparison →](https://github.com/ejames-dev/watchpost/wiki/Getting-Started)
