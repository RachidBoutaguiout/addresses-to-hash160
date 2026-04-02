# Bitcoin Address → Hash160 Converter

A lightweight Python utility that converts **Bitcoin Base58 addresses** into their corresponding **Hash160 values** and exports them into a binary file.

This tool is useful for blockchain analysis, research, and for preparing address datasets compatible with certain Bitcoin research utilities.

---

## Overview

Bitcoin addresses are encoded using **Base58Check**. Internally, each address contains:

* **1 byte** – network/version prefix
* **20 bytes** – Hash160 (RIPEMD160(SHA256(public key)))
* **4 bytes** – checksum

This script decodes the address and extracts the **20-byte Hash160**, writing it to a binary file.

---

## Features

* Convert large lists of Bitcoin addresses
* Automatic Base58Check validation
* Skips invalid addresses
* Binary output for efficient processing
* Simple and lightweight implementation

---

## Requirements

* Python **3.7+**
* Dependency:

```
base58
```

Install with:

```
pip install base58
```

---

## Installation

Clone the repository:

```
git clone https://github.com/yourusername/addresses-to-hash160.git
cd addresses-to-hash160
```

Install dependencies:

```
pip install -r requirements.txt
```

---

## Usage

```
python addresses_to_hash160.py addresses_in.txt hash160_out.bin
```

### Arguments

| Argument           | Description                                  |
| ------------------ | -------------------------------------------- |
| `addresses_in.txt` | Text file containing Bitcoin addresses       |
| `hash160_out.bin`  | Output file containing binary Hash160 values |

---

## Input File Format

The input file must contain **one Bitcoin address per line**.

Example:

```
1BoatSLRHtKNngkdXEeobR76b53LETtpyT
1KFHE7w8BhaENAswwryaoccDb6qcT6DbYY
1dice8EMZmqKvrGE4Qc9bUFf9PX3xaYDp
```

---

## Output

The output file contains **raw 20-byte Hash160 values**.

Example (hex representation):

```
7680adec8eabcabac676be9e83854ade0bd22cdb
```

Note: the file is stored in **binary format**, not human-readable text.

---

## Example Run

```
python addresses_to_hash160.py addresses.txt hashes.bin
```

Output:

```
processed : 1200 addresses
skipped   : 3 addresses
```

---

## Project Structure

```
addresses-to-hash160/
│
├── addresses_to_hash160.py
├── README.md
├── requirements.txt
└── sample_addresses.txt
```

---

## requirements.txt

```
base58
```

---

## Error Handling

Invalid or malformed addresses are skipped automatically and reported in the console.

Example:

```
skipped address: invalidExampleAddress
```

---

## Use Cases

This utility can be used for:

* Bitcoin blockchain research
* Address dataset preparation
* Hash160 indexing
* Compatibility with certain Bitcoin analysis tools

---

## Disclaimer

This software is provided **for educational and research purposes only**.
The authors are not responsible for misuse or illegal activities.

---

## License

MIT License
