# BloodChef

A CyberChef-inspired reverse-engineering, networking, and forensics CLI written in [Blood](https://github.com/anomalyco/blood).

> **Pre-alpha notice:** Blood itself is early pre-alpha, and `std.crypto` (AES-GCM, digests, HMAC) and BLAKE3 are **unaudited — do not use them in production**.

## Install

### Option 1: Prebuilt binary (GitHub Releases)

Download the binary for your platform from this repository's **Releases** page, make it executable, and move it onto your `PATH`:

```sh
# macOS (Apple Silicon) / Linux
chmod +x bloodchef
mkdir -p ~/.local/bin
mv bloodchef ~/.local/bin/bloodchef
# Ensure ~/.local/bin is on your PATH:
export PATH="$HOME/.local/bin:$PATH"

bloodchef --version
```

*(On macOS, if Gatekeeper blocks an unsigned downloaded binary, run `xattr -d com.apple.quarantine ~/.local/bin/bloodchef`.)*

### Option 2: Build from source

Requires the [Blood](https://github.com/anomalyco/blood) compiler toolchain (macOS 15+ arm64, Linux x86-64, or Linux arm64) and Xcode Command Line Tools / Clang 16+:

```sh
# 1. Install Blood (if you don't already have it)
curl -fsSL https://github.com/anomalyco/blood/raw/HEAD/tools/install/install.sh | sh
export PATH="$HOME/.blood/bin:$PATH"

# 2. Clone and build BloodChef
git clone https://github.com/slfg/bloodChef.git
cd bloodChef
blood build bloodchef.main --release -o ./bloodchef

# 3. Install onto your PATH
mkdir -p ~/.local/bin
cp ./bloodchef ~/.local/bin/bloodchef
bloodchef --version
```

## Layout

```text
package.blood         Package manifest (deps: regex, binfmt, trie)
src/
  main.blood          CLI entry point and file/stdio I/O
  cli.blood           Flag parser, alias mapping, and help text
  error.blood         ChefError and shared key/number/JSON helpers
  recipe.blood        Pipeline tokenizer and executor
  ops/
    hex.blood         Hex encode/decode
    base64.blood      Base64 encode/decode
    base32.blood      Base32 / Base32hex encode/decode
    base58.blood      Base58 / Base58Check encode/decode (Bitcoin, Flickr, Ripple)
    binary.blood      Binary, octal, and decimal byte encoding/decoding
    html.blood        HTML entity encode/decode (named, decimal, hex)
    escape.blood      String escape/unescape (\n, \xHH, \uHHHH, \u{...}, octal)
    xor.blood         Repeating-key XOR + single-/multi-byte brute force
    rc4.blood         RC4 / RC4-drop[N] stream cipher (analysis/CTF only)
    rot.blood         ROT/Caesar, byte ADD/SUB, and bit ROL/ROR
    aes.blood         AES-128/256-GCM encrypt/decrypt
    zlib.blood        zlib, gzip, and raw DEFLATE compress/decompress
    hash.blood        Digests, checksums, HMAC-SHA*, and hash identification
    url.blood         URL percent encode/decode, URL parser, and IDNA/punycode
    net.blood         Defang/refang and IP/CIDR inspection (pkg/trie)
    jwt.blood         JWT/JWS decode-only inspector
    magic.blood       File magic detection + ELF64/Mach-O 64/PE/ar headers (pkg/binfmt)
    hexdump.blood     Canonical hexdump and reverse decode
    strings.blood     ASCII and UTF-16LE/BE string extraction
    time.blood        UNIX epoch (s/ms/us/ns), Windows FILETIME, and RFC 3339
    regex.blood       Linear-time regex search/extract (pkg/regex)
    entropy.blood     Shannon entropy, histogram, and block scan
tests/
  *_tests.blood       Unit tests for every area
```

## Usage

```text
bloodchef <op> [flags] [-i TEXT | -f FILE] [-o FILE]
bloodchef "<op> | <op> ..." [-i TEXT | -f FILE] [-o FILE] [-v]
```

| Area | Op | Flags |
|---|---|---|
| Encoding | `hex` | `-d`, `-s SEP`, `-u`, `-w N`, `--strict` |
| Encoding | `b64` | `-d`, `--url`, `--no-pad`, `-w N`, `--strict` |
| Encoding | `b32` | `-d`, `--hex`, `--no-pad` |
| Encoding | `b58` | `-d`, `--flickr` \| `--ripple`, `--check`, `--strict` |
| Encoding | `bin` | `-d`, `--oct` \| `--dec`, `-s SEP`, `-w N` (aliases: `binary`, `oct`, `charcode`) |
| Encoding | `html` | `-d`, `--all`, `--hex` |
| Encoding | `escape` | `-d`, `--all`, `--json-safe` (alias: `unescape`) |
| Crypto | `xor` | `-k KEY [--kf fmt] [--null]` or `-B [--key-len N] [--top N] [--crib STR] [--raw \| --json]` |
| Crypto | `rc4` | `-d`, `-k KEY`, `--kf hex\|utf8\|b64`, `--drop N` *(legacy/CTF only)* |
| Crypto | `rot` | `-d`, `-n N`, `--byte` \| `--rol` \| `--ror`, `--all` |
| Crypto | `aes` | `-d`, `-k KEY`, `--kf hex\|utf8\|b64`, `--iv HEX`, `--aad TEXT` |
| Packing | `zlib` | `-d`, `-m zlib\|gzip\|raw` (64 MiB safety cap) |
| Hashing | `hash` | `[ALGO \| all]` (`md5`, `sha1`, `sha256`, `sha384`, `sha512`, `sha3-224/256/512`, `shake128/256`, `blake2b/s`, `blake3`, `xxh64`, `crc32/c`, `adler32`, `fnv1a/32`), `-u`, `-k KEY [--kf fmt]`, `--len N`, `--id` |
| Network | `url` | `-d`, `--form`, `--parse`, `--puny`, `--json` |
| Network | `defang` | `-d` (refang) |
| Network | `ip` | `--contains IP`, `--json` |
| Network | `jwt` | `--json` (decode-only; does not verify signature) |
| Forensics | `magic` | `--json` (signatures, entropy, and `pkg/binfmt` binary headers) |
| Forensics | `hexdump` | `-d`, `-w N`, `-n LEN`, `--skip OFF` |
| Forensics | `strings` | `-n MIN`, `--enc ascii\|utf16le\|utf16be\|all`, `--offsets`, `--null` |
| Forensics | `time` | `-u auto\|s\|ms\|us\|ns\|filetime` (also parses RFC 3339 / ISO dates) |
| Analysis | `regex` | `<PAT>` (or `-p PAT`), `--icase`, `-m`, `--dotall`, `-w`, `--longest`, `--bytes`, `--sep S`, `--caps` \| `--both` \| `--spans` \| `--count` \| `--hl` \| `--json` |
| Analysis | `entropy` | `-r` \| `--json` \| `--table`, `-H`, `-b N`, `-p N` |

Global I/O flags: `-i TEXT` (inline input; default stdin), `-f FILE` (`-` for stdin), `-o FILE` (default stdout), `-v` (trace recipe steps on stderr), `-h` (help), `-V` (version).

> **Note:** Blood's pre-alpha `std.crypto` (AES-GCM, digests, HMAC) and BLAKE3 are **unaudited — do not use them in production**.

## Examples

```sh
# Forensics triage of a native binary
./bloodchef magic -f ./bloodchef
./bloodchef hexdump -n 64 -f ./bloodchef

# Hashing, HMAC, and hash identification
./bloodchef hash all -f sample.bin
./bloodchef hash sha256 -k "Jefe" --kf utf8 -i "what do ya want for nothing?"
./bloodchef hash --id -i "900150983cd24fb0d6963f7d28e17f72"

# Networking (URL, punycode, defang, CIDR, JWT)
./bloodchef url --parse -i "https://xn--bcher-kva.example:8443/a?x=1#top"
./bloodchef defang -i "https://evil.example/c2 192.168.1.5"
./bloodchef ip --contains 10.42.0.5 -i "10.0.0.0/8"
./bloodchef jwt -i "<header>.<payload>.<sig>"

# Reverse engineering pipelines
./bloodchef "hex -d | xor -B --top 3" -i "1b37373331363f78151b7f2b783431333d78397828372d363c78373e783a393b3736"
./bloodchef "b64 -d | xor -k 42 | zlib -d | strings -n 6" -f payload.b64
./bloodchef "escape -d | rc4 -k secret --kf utf8" -i '\x...\x...'
./bloodchef "b58 --check | b58 -d --check | hex" -i "hello"
./bloodchef "bin -d | html -d" -i "00100110 01101100 01110100 00111011"
./bloodchef time -i "133444736000000000"
```

## Test & Rebuild

```sh
export PATH="$HOME/.blood/bin:$PATH"
blood test
blood check
blood lint
blood build bloodchef.main --release -o ./bloodchef
```
