# BloodChef

A CyberChef-inspired reverse-engineering, networking, and forensics CLI written in [Blood](https://github.com/anomalyco/blood).

> **Pre-alpha notice:** Blood itself is early pre-alpha, and `std.crypto` (AES-GCM, digests, HMAC) and BLAKE3 are **unaudited — do not use them in production**.

## Benchmarks vs CyberChef `11.7.0`

Measured on macOS 26.4.1 (Apple Silicon `arm64`), Blood `0.0.25` release binary vs CyberChef `11.7.0` running warm in-process on Node `v24.22.3` (`1` warmup + `5` timed runs, median reported; `13/13` outputs verified identical). Every BloodChef timing **includes ~2.63 ms fresh CLI process spawn + file I/O**.

![BloodChef vs CyberChef 11.7.0 End-to-End Latency](docs/benchmarks/bloodchef-vs-cyberchef.png)

![BloodChef Speedup & Startup Summary](docs/benchmarks/bloodchef-startup-and-speedup.png)

- **Cold start:** BloodChef CLI **`2.63 ms`** vs CyberChef `import("cyberchef")` **`1,370.3 ms`** (**`521×` faster**).
- **Highlights:** `To Hex (1 MiB)` `30.8×`, `SHA-256 (1 MiB)` `20.4×`, `Gzip Compress (1 MiB)` `18.8×`, `To Base64 (1 MiB)` `13.1×`, `From Base64 (1.33 MiB)` `11.9×`, `Entropy (1 MiB)` `9.31×`, `XOR Brute Force (8 KiB)` `8.08×`, `DES-CBC (256 KiB)` `1.10×` (vs `node-forge`), `PBKDF2-SHA256 (200k iters)` `1.02×` (vs Node OpenSSL C++ `pbkdf2Sync`).
- **Pure-Blood microbenchmarks (incl. startup):** `Streebog-512 (1 MiB)` `9.77 ms`, `Streebog-256 (1 MiB)` `9.74 ms`, `Fork + regex replace (5,000 lines)` `3.29 ms`, `ROT --all --byte (1 MiB)` `2.68 ms`.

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
package.blood         Package manifest (pinned to Blood 0.0.26; 15 pure-Blood deps)
bandage.toml          Bandage static analyzer configuration (unused code, deps, duplication, complexity)
src/
  main.blood          CLI entry point and file/stdio I/O
  cli.blood           Flag parser, alias mapping, and help text
  cli_p2.blood        P2 CLI parser and help summary
  cli_p3.blood        P3 / extra-parity CLI parser and help summary
  error.blood         ChefError and shared key/number/JSON helpers
  recipe.blood        Pipeline tokenizer, exec cache, and executor
  ops/
    hex.blood         Hex encode/decode
    base64.blood      Base64 encode/decode
    base32.blood      Base32 / Base32hex encode/decode
    base58.blood      Base58 / Base58Check encode/decode (Bitcoin, Flickr, Ripple)
    base85.blood      Ascii85, Z85, and RFC 1924 Base85 encode/decode
    base.blood        Arbitrary-precision radix conversion (bases 2..=36)
    binary.blood      Binary, octal, and decimal byte encoding/decoding
    html.blood        HTML entity encode/decode (named, decimal, hex)
    qp.blood          Quoted-Printable & RFC 2047 Q-encoding
    escape.blood      String escape/unescape (\n, \xHH, \uHHHH, \u{...}, octal)
    endian.blood      Byte-order word swapping (16/32/64-bit)
    tlv.blood         Binary TLV stream parser
    json_op.blood     JSON beautify and minify (std.json)
    xor.blood         Repeating-key XOR + single-/multi-byte brute force
    rc4.blood         RC4 / RC4-drop[N] stream cipher (analysis/CTF only)
    stream_crypto.blood ChaCha20, ChaCha20-Poly1305, and Salsa20
    kdf.blood         PBKDF2, HKDF, and OpenSSL EVP_BytesToKey
    vigenere.blood    Vigenère encode/decode + IoC/chi-square brute force
    stats.blood       IoC, chi-square, byte & bigram frequency analysis
    rot.blood         ROT/Caesar, byte ADD/SUB, and bit ROL/ROR
    aes.blood         AES-128/256-GCM encrypt/decrypt
    zlib.blood        zlib, gzip, and raw DEFLATE compress/decompress
    bzip2.blood       Pure-Blood Bzip2 decompressor (BZh1..9)
    compress_extra.blood LZ4 (pkg/lz4) and XZ/LZMA2 (pkg/xz)
    archives.blood    TAR (pkg/tar) and ZIP (pkg/zip) create/list/extract
    pem_asn1.blood    PEM encode/decode and recursive ASN.1 BER/DER parser
    x509.blood        X.509 certificate parser (PEM/DER/hex)
    proto_op.blood    Protobuf wire-format decoder (pkg/proto) and LEB128/ZigZag varint
    extract.blood     IOC extractors (IPs, URLs, domains, emails, hashes, MACs, paths)
    carve.blood       Embedded file signature scanner and carver
    auto_magic.blood  Heuristic CyberChef Magic auto-decoder
    p1_encodings.blood Base45/62/92, Bech32/m, COBS, Hex Content, Caret, Float, text enc, Unicode norm
    p1_bitwise.blood  Byte-level AND, OR, NOT, SHL, SHR
    p1_utils.blood    Take/drop/nth, strip-nulls, rev, replace/count, distances, perms, ObjectID, color
    p1_classic.blood  Morse, ROT47 (+ brute), Atbash, A1Z26, Rail Fence, CTX1
    p1_crypto_ext.blood TEA, XTEA, XXTEA, XSalsa20, Flask session decode
    p1_aes_modes.blood AES-128/192/256 ECB, CBC, CTR, and RFC 3394 Key Wrap/Unwrap
    p1_gf_tables.blood Precomputed GF(2^8) (AES/Whirlpool) and Bzip2 CRC-32 lookup tables
    p2_cipher_tables.blood Precomputed DES S/P, PRESENT S/P, and Twofish MDS lookup tables
    p2_streebog_tables.blood Precomputed Streebog (RFC 6986) fused S+P+L lookup table
    p3_utils.blood    Line/text utils, LCS diff, filter, sort, table, wrap, syntax-hl, and jq
    p3_forensics.blood YARA-lite matcher, binary/XML plist viewer, ELF32/64 security info, and QR code generator
    p1_hashes.blood   Keccak-256, MD4, NT Hash, RIPEMD-160, MurmurHash3, Luhn, TCP/IP & XOR checksum, bcrypt parse
    p1_net.blood      HTTP strip/dechunk, Eth/IPv4/TCP/UDP/TLS/JA3, MAC, NetBIOS, UA, IP grouping
    p1_pki_ext.blood  OID hex, X.509 bundle, SPKI pubkey, SSH key, CSR, dates/delta
    p1_compress_ext.blood Windows LZNT1, plain XPRESS LZ77, and LZString decompress
    p1_forensics.blood HTML/ANSI strip, EXIF/ID3, UUID, De Bruijn, TOTP, JS beautify, PHP unserialize, Fork, Subsection
    p1_datafmt.blood  Markdown, XML beautify, CSV/YAML/CBOR/MessagePack to JSON (Blood pkgs)
    p1w2_formats.blood JSON-to-CSV/YAML, CBOR/MessagePack encoders, BSON decode, JPath
    p1w2_net_pki.blood JA4, IPv6 transition, Protobuf encode, MIME decode, CRL, JWK, time translate
    p1w2_crypto.blood Fernet, DES, 3DES, Blowfish, and Microsoft Script Decoder (.vbe/.jse)
    p1w2_comp_hash.blood SSDEEP fuzzy hash/compare and pure-Blood Bzip2 compressor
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
| Encoding | `b85` | `-d`, `--z85` \| `--rfc1924`, `--wrap` |
| Encoding | `base` | `--from N`, `--to M`, `--bytes [-d]`, `-u` |
| Encoding | `bin` | `-d`, `--oct` \| `--dec`, `-s SEP`, `-w N` (aliases: `binary`, `oct`, `charcode`) |
| Encoding | `html` | `-d`, `--all`, `--hex` |
| Encoding | `qp` | `-d`, `--header` |
| Encoding | `escape` | `-d`, `--all`, `--json-safe` (alias: `unescape`) |
| Data | `endian` | `-w N`, `--pad` |
| Data | `tlv` | `-t N`, `-l N`, `--le`, `--json` |
| Data | `json` | `-m` (minify), `--indent N` |
| Crypto | `xor` | `-k KEY [--kf fmt] [--null]` or `-B [--key-len N] [--top N] [--crib STR] [--raw \| --json]` |
| Crypto | `rc4` | `-d`, `-k KEY`, `--kf hex\|utf8\|b64`, `--drop N` *(legacy/CTF only)* |
| Crypto | `chacha` | `-d`, `-k KEY`, `--kf fmt`, `--nonce HEX`, `--counter N`, `--salsa`, `--aead [--aad S]` |
| Crypto | `kdf` | `[pbkdf2\|hkdf\|evp]`, `--algo A`, `-s SALT [--sf fmt]`, `--info S`, `-c N`, `--len N`, `--raw \| --json` |
| Crypto | `vig` | `-d`, `-k KEY` \| `-B [--max-len N] [--json]` |
| Crypto | `rot` | `-d`, `-n N`, `--byte` \| `--rol` \| `--ror`, `--all` |
| Crypto | `aes` | `-d`, `-k KEY`, `--kf hex\|utf8\|b64`, `--iv HEX`, `--aad TEXT` |
| Packing | `zlib` | `-d`, `-m zlib\|gzip\|raw` (64 MiB safety cap) |
| Packing | `bzip2` | Decompress `BZh1..9` (64 MiB safety cap) |
| Packing | `lz4` | `-d` \| `-c`, `--block` (`pkg/lz4`) |
| Packing | `xz` | `-d` \| `-c` (`pkg/xz`) |
| Archives | `tar` | `-c --name P` \| `-x P` \| `--idx N`, `--json` (`pkg/tar`) |
| Archives | `zip` | `-c --name P [--store]` \| `-x P` \| `--idx N`, `--json` (`pkg/zip`) |
| Hashing | `hash` | `[ALGO \| all]` (`md5`, `sha1`, `sha256`, `sha384`, `sha512`, `sha3-224/256/512`, `shake128/256`, `blake2b/s`, `blake3`, `xxh64`, `crc32/c`, `adler32`, `fnv1a/32`), `-u`, `-k KEY [--kf fmt]`, `--len N`, `--id` |
| Network | `url` | `-d`, `--form`, `--parse`, `--puny`, `--json` |
| Network | `defang` | `-d` (refang) |
| Network | `ip` | `--contains IP`, `--json` |
| Network | `jwt` | `--json` (decode-only; does not verify signature) |
| PKI | `pem` | `-d --label TYPE`, `--hex` |
| PKI | `asn1` | `--hex`, `--depth N` (BER/DER recursive parser + OID names) |
| PKI | `x509` | `--json` (PEM/DER/hex X.509 certificate inspector) |
| Binary | `proto` | `--hex`, `--depth N`, `--json` (`pkg/proto` schemaless decoder) |
| Binary | `varint` | `-d`, `--zigzag`, `--raw` (LEB128/Protobuf varint) |
| Forensics | `magic` | `--json` (signatures, entropy, and `pkg/binfmt` binary headers) |
| Forensics | `auto` | `--depth N`, `--top N`, `--raw \| --json` (CyberChef Magic auto-decoder) |
| Forensics | `carve` | `-x IDX`, `--json` (scan & extract embedded files) |
| Forensics | `extract` | `[ips\|urls\|domains\|emails\|hashes\|macs\|paths\|all]`, `-u`, `--count`, `--defang`, `--json` |
| Forensics | `hexdump` | `-d`, `-w N`, `-n LEN`, `--skip OFF` |
| Forensics | `strings` | `-n MIN`, `--enc ascii\|utf16le\|utf16be\|all`, `--offsets`, `--null` |
| Forensics | `time` | `-u auto\|s\|ms\|us\|ns\|filetime` (also parses RFC 3339 / ISO dates) |
| Analysis | `stats` | `--mode all\|ioc\|chi\|freq`, `--top N`, `--no-bigrams`, `--json` (aliases: `ioc`, `chi`, `freq`) |
| Analysis | `regex` | `<PAT>` (or `-p PAT`), `--icase`, `-m`, `--dotall`, `-w`, `--longest`, `--bytes`, `--sep S`, `--caps` \| `--both` \| `--spans` \| `--count` \| `--hl` \| `--json` |
| Analysis | `entropy` | `-r` \| `--json` \| `--table`, `-H`, `-b N`, `-p N` |

Global I/O flags: `-i TEXT` (inline input; default stdin), `-f FILE` (`-` for stdin), `-o FILE` (default stdout), `-v` (trace recipe steps on stderr), `-h` (help), `-V` (version).

> **Note:** Blood's pre-alpha `std.crypto` (AES-GCM, digests, HMAC, Argon2, Ed25519), BLAKE3, and BloodChef's pure-Blood ciphers/KDFs/hashes/public-key ops are **unaudited — do not use them in production**.

## P2 Operations (`v0.8.0`)

All CyberChef P2 operations are implemented in pure Blood (see `bloodchef -h` for exact flags):
- **Data format:** `amf` (AMF0/AMF3), `avro2json`, `smart-ascii`, `u-escape` (JS/CSS/HTML/Python/`%uXXXX`), `bcd`, `braille`, `modhex`, `rison`, `txt2int`
- **Language & Utils:** `leet`, `nato`, `unaccent`, `uni-fmt`, `altcaps`, `swapcase`, `all-casings`, `alpha-range`, `pad-lines`, `filetree`, `fuzzy`, `ci-regex`, `coords`, `unit-data`/`unit-dist`/`unit-area`/`unit-mass`/`unit-speed`
- **Code tidy:** `camel`, `kebab`, `snake`, `bson-enc`, `php-ser`, `css-fmt`/`css-min`, `js-min`, `js-ast`, `code-fmt`, `sql-fmt`/`sql-min`, `xml-min`
- **Math, Logic & Other:** `sum`/`sub`/`mul`/`div`/`mod`/`mean`/`median`/`stddev`, `union`/`intersect`/`set-diff`/`symdiff`, `cartesian`, `powerset`, `egcd`/`modinv`/`modpow`, `hotp`, `haversine`, `rand-int`, `prng`, `rand-prime`
- **Time, Extractors & Flow:** `now`, `parse-time`, `to-filetime`, `css-sel`, `xpath`, `audio-meta`, `jsonata`, `rake`, `template`, `label`/`jump`/`cjump`/`reg`/`ret`
- **Classic & Modern Ciphers:** `affine`, `bacon`, `bifid`, `caesar-box`, `cetacean`, `ls47`, `rot13-brute`, `rot8000`, `ror13`, `substitute`, `ascon`, `cs2`, `gost`, `present`, `rabbit`, `rc2`, `rc6`, `sm4`, `twofish`
- **KDFs & Public Key:** `bcrypt`/`bcrypt-cmp`, `scrypt`, `argon2`/`argon2-cmp`, `ecdsa-sig`, `pgp-key`, `pub-from-priv`, `rsa-keygen`, `rsa`, `ecdsa-keygen`
- **Networking, Compression & Hashes:** `hassh`/`hassh-s`, `ja3s`, `ja4s`, `lzma-enc`, `lzstring-enc`, `crc`, `fletcher8`/`16`/`32`/`64`, `checksums`, `parity`, `cmac`, `ascon-hash`/`ascon-mac`, `hmac-ext`, `sha224`, `sha512-224`, `sha512-256`, `md2`, `sha0`, `has160`, `sm3`, `streebog`/`gost-hash`, `whirlpool`, `snefru128`/`256`, `md6`, `lmhash`, `ctph`/`ctph-cmp`

## P3 & Extra Parity Operations

- **Utils:** `add-ln` (`--start`, `--sep`, `--width`), `rm-ln`, `rm-ws` (`--spaces`, `--tabs`, `--cr`, `--lf`), `diff` (`--other` or `\n---\n`), `filter` (`--regex`, `--invert`, `--icase`, `--literal`; `-v` inside recipes), `head` (`-n`, `--bytes`), `tail` (`-n`, `--bytes`), `sort` (`--rev`, `--num`, `--icase`), `split` (`-d`, `--join`), `uniq` (`--count`, `--icase`), `shuffle`, `sleep` (`--ms`, capped at 10 s), `lower`, `upper`, `to-table` (`-d`), `wrap` (`-w`)
- **Code & JSON:** `syntax-hl` (ANSI terminal syntax highlighting), `jq` (pretty-print, `.foo`/`$.foo` JPath, or JSONata expression)
- **Forensics & RE:** `yara` (`--rule TEXT`, `--json`; YARA-lite text/nocase, hex `??`, regex, parenthesized `and`/`or`/`not` & `all/any/N of ($a*|them)` conditions), `plist` (Apple `bplist00` binary plist & XML plist), `elf-info` (`--syms`; ELF32/64 `NX`, `PIE`, `RELRO`, canary, `INTERP`, `DT_NEEDED`, `.dynsym`/`.symtab`), `qr` (`--ascii`; Byte mode, versions 1–4, EC-L, Unicode half-blocks)
- **Compression update:** `xpress` now supports both plain LZ77 and Windows LZ77+Huffman (`xpress --huff [--size N]` / `xpress-huff`, MS-XCA §2.2)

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
bandage               # optional: https://github.com/anveld-dev/bandage
blood build bloodchef.main --release -o ./bloodchef
```
