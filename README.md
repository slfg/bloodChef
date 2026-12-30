# BloodChef

[![BloodPkg](https://bloodpkg.org/badge/slfg/bloodchef.svg)](https://bloodpkg.org/pkg/slfg/bloodchef/)

CyberChef-inspired reverse-engineering, networking, and forensics CLI written in [Blood](https://github.com/anomalyco/blood). Also available in the browser at [slfg.github.io/bloodChef-web](https://slfg.github.io/bloodChef-web/) ([source](https://github.com/slfg/bloodChef-web)).

> **Pre-alpha:** Blood's `std.crypto`, BLAKE3, and BloodChef's pure-Blood ciphers/KDFs/hashes/public-key ops are unaudited. Do not use them in production.

## Benchmarks vs CyberChef `11.7.0`

macOS arm64 · Blood `0.0.25` release binary (incl. ~2.6 ms process spawn + file I/O) vs CyberChef `11.7.0` warm on Node `v24.22.3` · median of 5 · `13/13` identical outputs.

![BloodChef vs CyberChef 11.7.0 Latency](docs/benchmarks/bloodchef-vs-cyberchef.png)

![BloodChef Speedup vs CyberChef 11.7.0](docs/benchmarks/bloodchef-startup-and-speedup.png)

- **Cold start:** `2.63 ms` vs `1,370.3 ms` (**`521×` faster**).
- **13/13 won** (incl. `1.10×` vs `node-forge` DES-CBC and `1.02×` vs OpenSSL C++ PBKDF2-SHA256).

## Install

**Prebuilt binary** — download from [Releases](https://github.com/slfg/bloodChef/releases):

```sh
chmod +x bloodchef
mv bloodchef ~/.local/bin/bloodchef
bloodchef --version
```

*(macOS Gatekeeper: `xattr -d com.apple.quarantine ~/.local/bin/bloodchef`)*

**From source** (requires [Blood](https://github.com/anomalyco/blood) + Clang 16+):

```sh
git clone https://github.com/slfg/bloodChef.git && cd bloodChef
blood build bloodchef.main --release -o ./bloodchef
```

## Usage

```sh
bloodchef <op> [flags] [-i TEXT | -f FILE] [-o FILE]
bloodchef "<op> | <op> ..." [-i TEXT | -f FILE] [-o FILE] [-v]
```

```sh
bloodchef magic -f ./sample.bin
bloodchef "hex -d | xor -B --top 3" -i "1b37373331363f78151b7f2b783431333d78397828372d363c78373e783a393b3736"
bloodchef "b64 -d | zlib -d | strings -n 6" -f payload.b64
bloodchef hash sha256 -k "Jefe" --kf utf8 -i "what do ya want for nothing?"
bloodchef jwt -i "<header>.<payload>.<sig>"
```

Global flags: `-i TEXT`, `-f FILE`, `-o FILE`, `-v` (step trace), `-h` (all ops & flags), `-V`.

## Categories

- **Data & Encoding:** `hex`, `b64`, `b32`, `b45`, `b58`, `b62`, `b85`, `b92`, `base`, `bin`, `bech32`, `cobs`, `bcd`, `url`, `html`, `qp`, `escape`, `u-escape`, `endian`, `tlv`, `varint`, `proto`, `json`, `jq`, `jpath`, `jsonata`, `csv2json`, `json2csv`, `yaml2json`, `json2yaml`, `cbor*`, `msgpack*`, `bson*`, `amf`, `avro2json`, `rison`, `plist`
- **Crypto & KDF:** `aes`, `des`, `3des`, `blowfish`, `rc4`, `rc2`, `rc6`, `chacha`, `salsa`, `xsalsa20`, `ascon`, `cs2`, `tea`/`xtea`/`xxtea`, `gost`, `present`, `rabbit`, `sm4`, `twofish`, `fernet`, `xor`, `rot`, `rot47`, `vig`, `affine`, `bacon`, `bifid`, `caesar-box`, `ls47`, `kdf`, `bcrypt`, `scrypt`, `argon2`, `rsa`, `ecdsa-*`, `pgp-key`
- **Hashing & Compression:** `hash` (`md5`, `sha1/2/3`, `shake`, `blake2/3`, `xxh64`, `crc32/c`, `adler32`, `fnv1a`), `streebog`, `sm3`, `whirlpool`, `ripemd160`, `md4`, `md2`, `keccak`, `crc`, `fletcher*`, `cmac`, `ssdeep`, `ctph`, `zlib`, `gzip`, `bzip2`, `lz4`, `xz`/`lzma-enc`, `lznt1`, `xpress`, `lzstring`, `tar`, `zip`
- **Forensics, Net & Text:** `magic`, `auto`, `carve`, `extract`, `hexdump`, `strings`, `entropy`, `stats`, `regex`, `yara`, `elf-info`, `disasm-x86`, `disasm-arm`, `exif`, `id3`, `qr`, `defang`, `ip`, `ipgroup`, `pkt`, `ja3`/`ja4`, `hassh`, `pem`, `asn1`, `x509`, `csr`, `crl`, `jwk`, `time`, `sort`, `uniq`, `diff`, `filter`, `head`, `tail`, `split`, `wrap`, `syntax-hl`, `fork`, `subsection`

Run `bloodchef -h` or `bloodchef <op> -h` for exact flags.

## Development

```sh
blood check && blood test && blood lint && bandage
```
