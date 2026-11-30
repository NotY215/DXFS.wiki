<html>
<body>
<!--StartFragment--><h1><span>DXFS Wiki</span></h1><p><strong><span>DXFS (Digit eXchange File System)</span></strong><span> is a specialized digit-stream compression and storage project designed to efficiently represent, compress, generate, and process large numerical sequences.</span></p><p><span>DXFS focuses on compact mathematical constant representations, efficient digit-stream encoding, and high-performance data handling.</span></p><div><hr></div><h2><span>Contents</span></h2><ul><li><p><a href="#overview"><span>Overview</span></a></p></li><li><p><a href="#core-features"><span>Core Features</span></a></p></li><li><p><a href="#compression-engine"><span>Compression Engine</span></a></p></li><li><p><a href="#mathematical-generators"><span>Mathematical Generators</span></a></p></li><li><p><a href="#dx-studio"><span>DX Studio</span></a></p></li><li><p><a href="#supported-file-formats"><span>Supported File Formats</span></a></p></li><li><p><a href="#installation"><span>Installation</span></a></p></li><li><p><a href="#building-from-source"><span>Building from Source</span></a></p></li><li><p><a href="#command-line-usage"><span>Command-Line Usage</span></a></p></li><li><p><a href="#performance-goals"><span>Performance Goals</span></a></p></li><li><p><a href="#development-status"><span>Development Status</span></a></p></li></ul><div><hr></div><h2><span>Overview</span></h2><p><span>DXFS uses a specialized file format with multiple ways to represent numerical data.</span></p><p><span>Instead of always storing every digit directly, DXFS can use compact representations and reconstruct the original sequence when needed.</span></p><p><span>Its primary objectives are:</span></p><ul><li><p><span>Reduce storage requirements for supported numerical sequences.</span></p></li><li><p><span>Generate mathematical constants efficiently.</span></p></li><li><p><span>Improve compression and decompression performance.</span></p></li><li><p><span>Open and process large DXFS files efficiently.</span></p></li><li><p><span>Provide a modern graphical interface through DX Studio.</span></p></li><li><p><span>Support exporting numerical data into commonly used formats.</span></p></li></ul><h2><span>Core Features</span></h2>
Feature | Description
-- | --
DX Container | Specialized .dx file format
Packed Encoding | Compact digit representation
Run-Length Encoding | Encodes repeated values
Pattern Encoding | Represents repeating patterns
DX-LZ | Backward-reference compression
Constant Generators | Compact mathematical constant representations
Automatic Mode | Selects a suitable encoding method
DX Studio | Qt 6 graphical application
Data Export | Export to multiple common formats

<p><span>Generator IDs and exact availability should be checked against the current source implementation.</span></p><p><span>Generator-based storage is particularly useful when the data can be reconstructed from a known mathematical constant.</span></p><h2><span>DX Studio</span></h2><p><span>DX Studio is the graphical desktop application for working with DXFS files.</span></p><p><span>It is built using </span><strong><span>Qt 6</span></strong><span> and provides a graphical environment for generating, viewing, editing, saving, and exporting digit streams.</span></p><h3><span>Interface Features</span></h3><ul><li><p><span>Modern desktop interface.</span></p></li><li><p><span>Live digit generation display.</span></p></li><li><p><span>Digit counter and generation progress.</span></p></li><li><p><span>Generation Stop control.</span></p></li><li><p><span>Decimal-point display option.</span></p></li><li><p><span>New document creation.</span></p></li><li><p><span>DXFS file opening.</span></p></li><li><p><span>Compressed </span><code><span>.dx</span></code><span> saving.</span></p></li><li><p><span>Unsaved-changes confirmation.</span></p></li><li><p><span>Search and digit navigation.</span></p></li><li><p><span>Multiple export formats.</span></p></li></ul><h3><span>File Workflow</span></h3><p><span>DX Studio follows a DXFS-focused workflow:</span></p><ol start="1"><li><p><span>Create a new digit document or open an existing </span><code><span>.dx</span></code><span> file.</span></p></li><li><p><span>Generate or edit the digit stream.</span></p></li><li><p><span>Save the document as a compressed </span><code><span>.dx</span></code><span> container.</span></p></li><li><p><span>Export the data into another supported format when required.</span></p></li></ol><h3><span>Export Formats</span></h3><p><span>DX Studio supports exporting digit data into:</span></p><ul><li><p><span>TXT</span></p></li><li><p><span>Markdown</span></p></li><li><p><span>CSV</span></p></li><li><p><span>JSON</span></p></li><li><p><span>HTML</span></p></li><li><p><span>XML</span></p></li></ul><p></p><!--EndFragment-->
</body>
</html># DXFS Wiki

**DXFS (Digit eXchange File System)** is a specialized digit-stream compression and storage project designed to efficiently represent, compress, generate, and process large numerical sequences.

DXFS focuses on compact mathematical constant representations, efficient digit-stream encoding, and high-performance data handling.

---

## Contents

- [[Overview](https://github.com/NotY215/DXFS/wiki/_new#overview)](#overview)
- [[Core Features](https://github.com/NotY215/DXFS/wiki/_new#core-features)](#core-features)
- [[Compression Engine](https://github.com/NotY215/DXFS/wiki/_new#compression-engine)](#compression-engine)
- [[Mathematical Generators](https://github.com/NotY215/DXFS/wiki/_new#mathematical-generators)](#mathematical-generators)
- [[DX Studio](https://github.com/NotY215/DXFS/wiki/_new#dx-studio)](#dx-studio)
- [[Supported File Formats](https://github.com/NotY215/DXFS/wiki/_new#supported-file-formats)](#supported-file-formats)
- [[Installation](https://github.com/NotY215/DXFS/wiki/_new#installation)](#installation)
- [[Building from Source](https://github.com/NotY215/DXFS/wiki/_new#building-from-source)](#building-from-source)
- [[Command-Line Usage](https://github.com/NotY215/DXFS/wiki/_new#command-line-usage)](#command-line-usage)
- [[Performance Goals](https://github.com/NotY215/DXFS/wiki/_new#performance-goals)](#performance-goals)
- [[Development Status](https://github.com/NotY215/DXFS/wiki/_new#development-status)](#development-status)

---

## Overview

DXFS uses a specialized file format with multiple ways to represent numerical data.

Instead of always storing every digit directly, DXFS can use compact representations and reconstruct the original sequence when needed.

Its primary objectives are:

- Reduce storage requirements for supported numerical sequences.
- Generate mathematical constants efficiently.
- Improve compression and decompression performance.
- Open and process large DXFS files efficiently.
- Provide a modern graphical interface through DX Studio.
- Support exporting numerical data into commonly used formats.

## Core Features

| Feature | Description |
|---|---|
| DX Container | Specialized `.dx` file format |
| Packed Encoding | Compact digit representation |
| Run-Length Encoding | Encodes repeated values |
| Pattern Encoding | Represents repeating patterns |
| DX-LZ | Backward-reference compression |
| Constant Generators | Compact mathematical constant representations |
| Automatic Mode | Selects a suitable encoding method |
| DX Studio | Qt 6 graphical application |
| Data Export | Export to multiple common formats |

## Compression Engine

DXFS currently includes several encoding methods.

### Packed Encoding

Stores numerical digit cells in a compact packed representation.

### Run-Length Encoding

Detects consecutive repeated values and represents them using run-length information.

### Pattern Encoding

Detects repeating sequences and stores their pattern representation.

### DX-LZ

Uses backward references to represent repeated sequences using their previous positions and lengths.

### Automatic Compression

The automatic mode evaluates available encoding candidates and selects the smallest suitable representation.

```bash
dxtool compress input.txt output.dx --mode auto
```

## Mathematical Generators

Mathematical generators are an important part of DXFS.

Instead of storing an entire generated sequence, DXFS can store a compact generator representation and reconstruct the requested digits.

Currently supported generators include:

| Generator | Constant |
|---|---|
| 0 | Pi (π) |
| 1 | Euler's number (e) |
| 2 | Square root of 2 |
| 3 | Golden ratio (φ) |
| 4 | Square root of 3 |
| 5 | Euler-Mascheroni constant (γ) |
| 6 | Feigenbaum delta (δ) |
| 7 | Feigenbaum alpha (α) |
| 8 | Apéry's constant (ζ(3)) |

Generator IDs and exact availability should be checked against the current source implementation.

Generator-based storage is particularly useful when the data can be reconstructed from a known mathematical constant.

## DX Studio

DX Studio is the graphical desktop application for working with DXFS files.

It is built using **Qt 6** and provides a graphical environment for generating, viewing, editing, saving, and exporting digit streams.

### Interface Features

- Modern desktop interface.
- Live digit generation display.
- Digit counter and generation progress.
- Generation Stop control.
- Decimal-point display option.
- New document creation.
- DXFS file opening.
- Compressed `.dx` saving.
- Unsaved-changes confirmation.
- Search and digit navigation.
- Multiple export formats.

### File Workflow

DX Studio follows a DXFS-focused workflow:

1. Create a new digit document or open an existing `.dx` file.
2. Generate or edit the digit stream.
3. Save the document as a compressed `.dx` container.
4. Export the data into another supported format when required.

### Export Formats

DX Studio supports exporting digit data into:

- TXT
- Markdown
- CSV
- JSON
- HTML
- XML