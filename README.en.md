# Awesome Reverse-Engineering MCP & Tools

[简体中文](README.md) · **English**

A curated directory of Model Context Protocol (MCP) integrations and companion tools for disassembly, decompilation, debugging, runtime instrumentation, and symbolic execution. For APK and DEX tooling, see the [Android reverse-engineering directory](https://github.com/h00klod0er/awesome-android-re/blob/main/README.en.md).

The [Chinese edition](README.md) carries the full catalog and automatically refreshed GitHub star counts and last-push dates. This English edition focuses on core tools, integrations, and learning resources.

## Contents

- [Core tools](#core-tools)
- [x64dbg and x32dbg MCP](#x64dbg-and-x32dbg-mcp)
- [IDA MCP](#ida-mcp)
- [Ghidra MCP](#ghidra-mcp)
- [Binary Ninja MCP](#binary-ninja-mcp)
- [radare2 and multi-backend MCP](#radare2-and-multi-backend-mcp)
- [WinDbg, Frida, and angr MCP](#windbg-frida-and-angr-mcp)
- [Companion tools and standards](#companion-tools-and-standards)
- [Contributing](#contributing)
- [Responsible use](#responsible-use)
- [License](#license)

## Core tools

| Project | What it does |
| --- | --- |
| [x64dbg/x64dbg](https://github.com/x64dbg/x64dbg) | Open-source Windows user-mode debugger. x64dbg handles 64-bit targets; x32dbg handles 32-bit targets. |
| [IDA Pro](https://hex-rays.com/ida-pro/) | Commercial disassembler and decompiler with interactive analysis and scripting. |
| [Ghidra](https://ghidra-sre.org/) | Open-source reverse-engineering suite with graphical and headless analysis. |
| [Binary Ninja](https://binary.ninja/) | Disassembly and decompilation platform with intermediate languages and a scripting API. |
| [radare2](https://www.radare.org/) | Scriptable, command-line reverse-engineering framework. |
| [Rizin](https://rizin.re/) | Open-source framework for inspecting and analyzing binaries. |
| [WinDbg / DbgEng](https://learn.microsoft.com/windows-hardware/drivers/debugger/) | Microsoft's Windows debugging tools for user mode, kernel mode, and crash dumps. |
| [Frida](https://frida.re/) | Cross-platform framework for observing running software. |
| [angr](https://angr.io/) | Binary analysis framework for control-flow graphs and symbolic execution. |

## x64dbg and x32dbg MCP

| Project | What it does |
| --- | --- |
| [Wasdubya/x64dbgMCP](https://github.com/Wasdubya/x64dbgMCP) | Python MCP server with plugins for 32-bit and 64-bit debugging. |
| [SetsunaYukiOvO/x64dbg-mcp](https://github.com/SetsunaYukiOvO/x64dbg-mcp) | Debugger integration with Streamable HTTP and legacy SSE support. |
| [bromoket/x64dbg_mcp](https://github.com/bromoket/x64dbg_mcp) | C++ debugger plugin with a separate stdio MCP bridge. |
| [john-mayhem/x32dbgMCP](https://github.com/john-mayhem/x32dbgMCP) | MCP integration focused on 32-bit Windows debugging. |
| [ouonet/x64dbg-mcp](https://github.com/ouonet/x64dbg-mcp) | Node-based integration supporting stdio and Streamable HTTP. |

## IDA MCP

| Project | What it does |
| --- | --- |
| [jtsylve/re-mcp](https://github.com/jtsylve/re-mcp) | Shared multi-backend interface with an IDA backend based on idalib. |
| [HexRaysSA/ida-mcp](https://github.com/HexRaysSA/ida-mcp) | Experimental first-party IDA integration; the listed version requires IDA 9.4 or later. |
| [AriusII/ida-pro-mcp](https://github.com/AriusII/ida-pro-mcp) | Community integration for IDA analysis, with an optional debugger interface. |

## Ghidra MCP

| Project | What it does |
| --- | --- |
| [LaurieWired/GhidraMCP](https://github.com/LaurieWired/GhidraMCP) | Interactive Ghidra plugin with an HTTP bridge. |
| [bethington/ghidra-mcp](https://github.com/bethington/ghidra-mcp) | Extended Ghidra integration with a broader tool set. |
| [jtsylve/re-mcp](https://github.com/jtsylve/re-mcp) | Headless Ghidra backend via PyGhidra, distributed as re-mcp-ghidra. |
| [themixednuts/GhidraMCP](https://github.com/themixednuts/GhidraMCP) | Analysis integration with Trace RMI support. |
| [wooyunsec/ghidra-headless-mcp](https://github.com/wooyunsec/ghidra-headless-mcp) | Headless Ghidra integration for scripted analysis and CI. |

## Binary Ninja MCP

| Project | What it does |
| --- | --- |
| [Official Binary Ninja MCP](https://docs.binary.ninja/guide/mcp.html) | Built in since 6.0 for querying functions, symbols, disassembly, IL, and decompilation. GUI uses HTTP; headless stdio is available with Commercial or Ultimate on macOS and Linux. |
| [fosdickio/binary_ninja_mcp](https://github.com/fosdickio/binary_ninja_mcp) | Community Binary Ninja plugin with an MCP bridge. |
| [mrphrazer/binary-ninja-headless-mcp](https://github.com/mrphrazer/binary-ninja-headless-mcp) | Community headless Binary Ninja integration. |
| [symgraph/BinAssistMCP](https://github.com/symgraph/BinAssistMCP) | Plugin with SSE and Streamable HTTP support and multiple binary sessions. |

## radare2 and multi-backend MCP

| Project | What it does |
| --- | --- |
| [radareorg/radare2-mcp](https://github.com/radareorg/radare2-mcp) | Official radare2 MCP integration with stdio and HTTP transports. |
| [jtsylve/re-mcp](https://github.com/jtsylve/re-mcp) | Common tool interface for the IDA and Ghidra backends. |
| [rootcastleco/Rei-Reverse-engineer](https://github.com/rootcastleco/Rei-Reverse-engineer) | Early local stdio server for static PE, ELF, and Wasm inspection and structural comparisons. |
| [morluto/rea](https://github.com/morluto/rea) | Local CLI and stdio MCP for evidence-oriented static analysis. Deep native analysis can use Hopper, Ghidra, IDA, or Kuna, depending on the task; Ghidra supports headless analysis. |

## WinDbg, Frida, and angr MCP

| Project | What it does |
| --- | --- |
| [hzmslx/windbg-mcp](https://github.com/hzmslx/windbg-mcp) | DbgEng integration for user-mode and kernel debugging. |
| [majimboo/rexd-frida-mcp](https://github.com/majimboo/rexd-frida-mcp) | Stdio MCP for general Frida runtime analysis. |
| [sandbornm/angr_mcp](https://github.com/sandbornm/angr_mcp) | angr-management integration for control-flow inspection and symbolic analysis. |

## Companion tools and standards

| Project | What it does |
| --- | --- |
| [vector35/warp](https://github.com/vector35/warp) | Function matching and migration for Binary Ninja. |
| [WerWolv/ImHex](https://github.com/WerWolv/ImHex) | Hex editor with a pattern language for parsing and highlighting file structures. |
| [google/bindiff](https://github.com/google/bindiff) | Compare binary functions and program structure with IDA, Binary Ninja, or Ghidra. |
| [Model Context Protocol](https://modelcontextprotocol.io/) | Protocol specification and documentation. |

## Contributing

For a new entry, include a public project or official documentation link, its host or backend, the transport (stdio, HTTP, or SSE), key capabilities, maintenance information if known, and any license or dependency requirements. Prefer maintained, documented projects.

## Responsible use

This repository is a directory, not an endorsement. Analyze only applications, devices, firmware, and files you own or are authorized to assess. Follow applicable laws and software licenses.

## License

This directory is dedicated to the public domain under [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/). Third-party projects retain their own licenses.
