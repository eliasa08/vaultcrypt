# VaultCrypt

[![CI](https://github.com/eliasa08/vaultcrypt/actions/workflows/ci.yml/badge.svg)](https://github.com/eliasa08/vaultcrypt/actions/workflows/ci.yml)
![Python 3.10+](https://img.shields.io/badge/python-3.10%2B-blue)
![License: MIT](https://img.shields.io/badge/license-MIT-green)

VaultCrypt is a command-line tool for encrypting files with AES-256-GCM, using a key derived from a passphrase with scrypt. Files are processed in authenticated chunks, so any modification, truncation or reordering is detected, and files of any size can be processed without loading them into memory.

```console
$ vaultcrypt encrypt thesis.pdf
New passphrase:
Repeat passphrase:
Encrypted thesis.pdf -> thesis.pdf.vc

$ vaultcrypt decrypt thesis.pdf.vc
Passphrase:
Decrypted thesis.pdf.vc -> thesis.pdf
```

## Installation

VaultCrypt requires Python 3.10 or newer.

```bash
git clone https://github.com/eliasa08/vaultcrypt.git
cd vaultcrypt
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -e ".[dev]"
```

## Usage

```bash
vaultcrypt encrypt FILE [-o OUTPUT] [-f]
vaultcrypt decrypt FILE [-o OUTPUT] [-f]
```

Encryption writes `FILE.vc` unless you give an output name, and decryption removes the `.vc` suffix in the same way. An existing output file is never overwritten unless you pass `-f`. Passphrases are read from a hidden prompt and are never accepted as command-line arguments, because arguments are visible to other users through the process list and remain in shell history. A passphrase must be at least 12 characters long.

## Design

Encryption begins by generating a random 16-byte salt and an 8-byte nonce prefix for the file. The passphrase is normalized to Unicode NFC and stretched with scrypt (N = 2^17, r = 8, p = 1) into a 256-bit key. The plaintext is then split into 64 KiB chunks, and each chunk is sealed with AES-256-GCM. Chunk *i* uses the 12-byte nonce `prefix || i`, and its associated data is the complete header followed by a flag that marks the final chunk.

The file layout is as follows.

| Offset | Size | Field |
|--------|------|-------|
| 0 | 4 | Magic `VCRY` |
| 4 | 1 | Format version (`1`) |
| 5 | 1 | scrypt log2(N) |
| 6 | 1 | scrypt r |
| 7 | 1 | scrypt p |
| 8 | 16 | Salt |
| 24 | 8 | Nonce prefix |
| 32 | variable | Sealed chunks (ciphertext plus a 16-byte tag each) |

The associated data is what makes the format robust. Every chunk authenticates the whole header, so changing the salt, the scrypt parameters or the nonce prefix causes decryption to fail. Because the final chunk is flagged, an attacker cannot truncate a file at a chunk boundary and have the shorter file verify. Because the chunk index is part of each nonce, chunks cannot be reordered or duplicated.

Decryption writes to a temporary file beside the destination and renames it only after every chunk has authenticated. A wrong passphrase or a modified file therefore never leaves partial plaintext behind, and an existing output file is left untouched.

## Threat model

VaultCrypt is designed for one situation: someone has obtained an encrypted file, but not the passphrase, and wants to read it or change it without being detected. Security depends almost entirely on the passphrase and on the machine where it is typed.

| Protected against | Not protected against |
|---|---|
| Reading the contents without the passphrase | Weak passphrases. scrypt makes each guess expensive, but it cannot make a weak passphrase strong |
| Undetected modification, reordering, truncation or appended data | Anyone who knows the passphrase, including someone who can compel you to reveal it |
| Offline brute force, which scrypt makes costly in both time and memory | Malware, keyloggers and compromised machines, which can see the passphrase and the plaintext |
| Crafted files that try to demand unbounded memory or CPU | Metadata: the exact plaintext length can be derived from the file size, and output file names are not protected |
| Partial plaintext left on disk after a failed decryption | Rollback: an attacker can substitute an older, validly encrypted version of a file |
| | Secrets remaining in memory, since Python cannot reliably erase them |
| | Side-channel attacks beyond what OpenSSL and the cryptography library guarantee |

VaultCrypt has not been independently audited. Do not rely on it as the only copy of anything important. There is no recovery mechanism, so a forgotten passphrase means the data is lost.

## Development

```bash
pytest           # run the test suite
ruff check .     # lint
```

GitHub Actions runs both on every push and pull request, against Python 3.10 through 3.13. The test suite includes tampering tests that flip every byte of a sample file and check that each change is rejected.

## Project layout

```text
src/vaultcrypt/
    crypto.py        file format, key derivation, chunked AEAD, atomic output
    cli.py           command-line interface
tests/
    test_crypto.py   round trips, tampering, format validation
    test_cli.py      end-to-end tests through the command line
```

## Possible extensions

Argon2id as an alternative to scrypt, encryption of whole directories through a tar stream, and key files as an alternative to passphrases would all be natural next steps.

## Security

To report a vulnerability privately, see [SECURITY.md](SECURITY.md).

## License

Released under the MIT License. See [LICENSE](LICENSE). 
Contact the author at eliasadam12@outlook.com
