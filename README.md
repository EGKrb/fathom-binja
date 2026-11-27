# fathom-binja: Binary Ninja and the Fathom debugger side by side

[![CI](https://github.com/EGKrb/fathom-binja/actions/workflows/ci.yml/badge.svg)](https://github.com/EGKrb/fathom-binja/actions/workflows/ci.yml)
[![License](https://img.shields.io/badge/license-GPL--3.0-blue)](LICENSE)

*English · [Français](README.fr.md)*

A [Binary Ninja](https://binary.ninja) plugin, `fathom_binja`, that synchronizes Binary Ninja with [Fathom](https://github.com/EGKrb/Fathom) (a debugger based on x64dbg): the view follows the debuggee, breakpoints and run-to-here are set from Binary Ninja, and traces recorded by Fathom are highlighted.

This repository is the `binja` folder of Fathom, on its own. It is developed in Fathom, which also has the `binja` command (below).

## The `fathom_binja` plugin (paid editions: Personal, Commercial...)

The Free edition of Binary Ninja runs no plugins and has no API; with another edition, the plugin talks to Fathom through [pybridge](https://github.com/EGKrb/pybridge). In Fathom, `pybridge.start` (pybridge listens on 127.0.0.1:27041); in Binary Ninja, menu **Plugins > Fathom**:

| Command | |
| --- | --- |
| Connect | finds the module of the view in the debuggee (same file name) and maps the view's addresses to the debuggee's (the module may be loaded elsewhere) |
| Follow the debugger | the view follows the instruction pointer of the debuggee, at each stop (again: stops following) |
| Show in Fathom | Fathom's disassembly goes to the selected address |
| Set / Delete breakpoint | at the selected address |
| Run to here | the debuggee runs to the selected address |
| Import a trace | a trace exported by Fathom (`TraceExport`, json): the instructions executed are highlighted, with a tag giving how many times |

**Installation**: download `fathom_binja.zip` from the [latest release](https://github.com/EGKrb/fathom-binja/releases/latest) (the plugin with pybridge's Python client, `x64dbg_bridge.py`, already in it) and extract the `fathom_binja` folder into `%APPDATA%\Binary Ninja\plugins`. From this repository, copy `x64dbg_bridge.py` from [pybridge](https://github.com/EGKrb/pybridge) (`python\x64dbg_bridge.py`) into `fathom_binja`, or set `FATHOM_PYBRIDGE` to its folder. pybridge serves one client at a time.

## The `binja` command of Fathom (every edition, Free included)

```
binja                      // the module of the selection (else cip)
binja mymodule.decrypt     // the module that contains this address, opened at it
```

Fathom reads the module **from memory** (unpacked or patched as it is now, at its load address), writes it as a PE file (`%TEMP%\Fathom\binja\<module>_<base>\`) and opens it in Binary Ninja at the address, through Binary Ninja's `binaryninja:` URL (Binary Ninja asks to confirm). Since the image is at its load address, the addresses are those of the debuggee. Binary Ninja is looked for in `%LOCALAPPDATA%\Programs\Vector35\BinaryNinja` (per-user installation) and `%ProgramFiles%\Vector35\BinaryNinja`; `FATHOM_BINARYNINJA` gives another `binaryninja.exe` (or its folder). `$result` = the process ID of Binary Ninja.

## Test

- [`tests/test_sync_offline.py`](tests/test_sync_offline.py) (the CI): `sync.py` against a stand-in debugger: the address mapping, the commands sent, following, traces, `plugin.json`.
- [`tests/test_binja.py`](tests/test_binja.py): the same against a real Fathom (headless, pybridge), and the plugin itself (`__init__.py`) loaded with a stand-in for the `binaryninja` module: `python tests/test_binja.py --release <Fathom release folder> --target <a test program>`, with `FATHOM_PYBRIDGE` set to pybridge's `python` folder outside Fathom's repository.
- In Fathom, [`extracmds/tests/test_tools.py`](https://github.com/EGKrb/Fathom/blob/main/extracmds/tests/test_tools.py) runs the `binja` command with a stand-in for Binary Ninja that receives the URL.

## License

GPL-3.0-or-later ([`LICENSE`](LICENSE)), like Fathom. Binary Ninja is a commercial product of Vector 35, not part of this repository.
