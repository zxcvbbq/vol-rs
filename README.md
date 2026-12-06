# vol-rs

**Memory forensics for Windows, Linux, and macOS captures.**

vol-rs is a Rust port of [Volatility 3](https://github.com/volatilityfoundation/volatility3). Use it to inspect processes, network connections, kernel modules, and other artifacts in a memory image. The CLI uses familiar Volatility plugin names and options, with aligned tables for terminal review and CSV or JSON for analysis pipelines.

[Install](#install) · [Quick start](#quick-start) · [Read and export results](#read-and-export-results) · [Symbols](#symbols) · [Validation and benchmarks](#validation-and-benchmarks)

## Install

Download and extract an archive for your platform from [GitHub Releases](https://github.com/zxcvbbq/vol-rs/releases). The release workflow packages Linux and macOS binaries for x86-64 and ARM64, plus a Windows x86-64 binary. Each archive has a companion SHA-256 checksum.

To build from a checkout with the current stable Rust toolchain, run:

```sh
cargo build --release --locked
```

The executable is `target/release/vol-rs` on Linux and macOS and `target\release\vol-rs.exe` on Windows. The examples assume `vol-rs` is on your `PATH`. For an executable in your current directory, use `./vol-rs` on Linux or macOS, or `.\vol-rs.exe` in PowerShell.

## Quick start

```sh
vol-rs --version
vol-rs --list-plugins windows
vol-rs -f memory.dmp -r pretty windows.pslist.PsList
```

Put framework options such as `-f` and `-r` before the plugin name. Put plugin options after the name. To see the options for a particular plugin, run `vol-rs windows.pslist.PsList --help`.

| Starting point | Command |
| --- | --- |
| Identify a Windows kernel and image | `vol-rs -f memory.dmp windows.info.Info` |
| View Windows process relationships | `vol-rs -f memory.dmp -r pretty windows.pstree.PsTree` |
| Find Linux kernel banners | `vol-rs -f memory.lime banners.Banners` |
| List Linux processes with local symbols | `vol-rs -f memory.lime -s ./symbols -r pretty linux.pslist.PsList` |
| List macOS processes with local symbols | `vol-rs -f memory.raw -s ./symbols -r pretty mac.pslist.PsList` |

The image loaders cover raw captures, Windows crash dumps, VMware snapshots, LiME, AVML, QEMU, ELF core files, and Xen dumps. Keep the companion `.vmss` or `.vmsn` metadata with its VMware `.vmem` file.

## Read and export results

| Renderer | Use |
| --- | --- |
| `quick` | Tab-separated terminal output. This is the default. |
| `pretty` | Aligned columns for reading in a terminal. |
| `csv` | Rows for spreadsheets and data tools. |
| `json` | Structured results as a JSON document. |
| `jsonl` | One JSON record per line. |
| `none` | Run a plugin and suppress the result table. |

Focus on specific process IDs, filter the displayed rows, or hide columns to fit a narrower terminal.

```sh
vol-rs -f memory.dmp -r pretty windows.pslist.PsList --pid 4 120
vol-rs -f memory.dmp -r pretty --filters 'ImageFileName,explorer' windows.pslist.PsList
vol-rs -f memory.dmp -r pretty --hide-columns Offset Handles SessionId windows.pslist.PsList
```

Redirect standard output to save results. The commands below work in a POSIX shell or PowerShell 7.4 and later.

```sh
vol-rs -f memory.dmp -r csv windows.netscan.NetScan > connections.csv
vol-rs -f memory.dmp -r jsonl windows.pslist.PsList > processes.jsonl
```

Use `-o` to choose a directory for files written by a plugin. Use `--save-config run.json` to record the resolved configuration of a run, and `-l run.log` to capture diagnostic logs.

## Symbols

Many plugins use a Volatility Intermediate Symbol File (ISF) that matches the captured kernel. Place your ISFs or symbol ZIP archives in a directory and pass it with `-s` (`--symbol-dirs`). Quote the value when combining directories, for example `-s './case-symbols;./shared-symbols'`.

vol-rs also looks in `$XDG_DATA_HOME/vol-rs/symbols` when `XDG_DATA_HOME` is set, or `$HOME/.local/share/vol-rs/symbols` when `HOME` provides the default. On Windows, `-s` and `--cache-path` let you set both locations explicitly.

- **Windows.** With network access, vol-rs can retrieve a matching PDB from the Microsoft symbol server and convert it to an ISF.
- **Linux.** Use `banners.Banners` to identify the kernel build and select a matching ISF. Supply a Volatility v1 symbol index with `--remote-isf-url <index-url>` to let vol-rs fetch and cache a matching Linux ISF.
- **macOS.** Provide an ISF for the Darwin build in the capture.

For offline analysis, supply the local symbols with `-s` and add `--offline`. Add `-v` to see where vol-rs looked during symbol resolution.

## Validation and benchmarks

The capture comparison against Volatility 3 (release 2.28.0) covered five images spanning Windows XP, Windows 10, Windows 11, Linux 3.2, and Ubuntu 22.04. It recorded plugin output comparisons and byte-for-byte agreement across 24,441 extracted files. Later compatibility work brought in updates from release 2.28.3 for Linux kernel structures and Windows image detection, and the accompanying help comparison recorded 197 matching plugin help pages.

[BENCHMARKS.md](BENCHMARKS.md) records the captures, test machine, timings, and row counts for measured plugins. On the Windows 10 build 19041 capture, `windows.pslist.PsList` took 0.041 s in vol-rs and 6.55 s in the Python reference. These are warm-cache measurements for that capture and machine.

To run the repository's automated checks locally:

```sh
cargo test --locked
```

## Credits and license

The Volatility Foundation and its contributors created [Volatility 3](https://github.com/volatilityfoundation/volatility3). [daffainfo/vol-rs](https://github.com/daffainfo/vol-rs) is the original Rust port. This repository continues that work with improvements to image support and symbol resolution.

vol-rs is distributed under the [Volatility Software License 1.0](LICENSE).
