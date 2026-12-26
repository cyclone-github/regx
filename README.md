[![Readme Card](https://github-readme-stats-fast.vercel.app/api/pin/?username=cyclone-github&repo=regx&theme=gruvbox)](https://github.com/cyclone-github/regx/)

[![GitHub issues](https://img.shields.io/github/issues/cyclone-github/regx.svg)](https://github.com/cyclone-github/regx/issues)
[![License](https://img.shields.io/github/license/cyclone-github/regx.svg)](LICENSE)
[![GitHub release](https://img.shields.io/github/release/cyclone-github/regx.svg)](https://github.com/cyclone-github/regx/releases)
[![Go Reference](https://pkg.go.dev/badge/github.com/cyclone-github/regx.svg)](https://pkg.go.dev/github.com/cyclone-github/regx)
[![CI](https://github.com/cyclone-github/regx/actions/workflows/deps-ci.yml/badge.svg?branch=main)](https://github.com/cyclone-github/regx/actions/workflows/deps-ci.yml)

# RegX - A Flexible Potfile Parsing Tool

*Pronounced "Reg-X" as in Regex eXtractor.*

RegX is a multithreaded CLI tool written in pure Go for parsing hashcat potfiles and text files using built-in hash patterns or custom regular expressions.

### Why use RegX instead of grep, ripgrep, etc?

Unlike general-purpose tools like grep or ripgrep, RegX offers a more specialized approach that was developed specifically for parsing hashcat potfiles that contain multiple hash algorithms.

While this can be done with grep, writing and testing regular expressions, especially for more complex hashes, can be cumbersome and error-prone. See examples below.

## Installation

RegX can be downloaded as a ready-to-use executable or compiled from source code using Go.

### Option 1: Download the latest release (recommended for most users)

Download: https://github.com/cyclone-github/regx/releases/latest

### Option 2: Install the latest available version using Go

If you have Go installed, the following command will automatically download, compile and install RegX.

```bash
go install -trimpath -ldflags="-s -w" github.com/cyclone-github/regx@latest
```

### Option 3: Install the latest development version using Go

If you want the newest features and improvements before they are officially released, use the following command to download, compile and install RegX directly from the repository's main branch.

```bash
go install -trimpath -ldflags="-s -w" github.com/cyclone-github/regx@main
```

### Features:

- Hashcat potfile and text file parsing
- Built-in regular expressions for popular hash algorithms
- Supports hashcat mode numbers and algorithm names
- Supports custom hexadecimal hash lengths
- Supports custom RE2-compatible regular expressions
- Multithreaded file processing
- Buffered file input and output
- Outputs complete matching lines to stdout
- Linux and Windows executables
- Pure Go implementation with no third-party Go module dependencies

### RegX vs grep (egrep):

#### Parse MD5 (hex32) hashes

grep:

```bash
egrep '[a-f0-9]{32}' file.txt
```

RegX:

```bash
./regx.bin -f file.txt -m hex32
```

#### Parse bcrypt hashes

grep:

```bash
egrep '\$2[a-zA-Z]{1}\$[0-9]{2}\$[[:print:]]{53}' file.txt
```

RegX:

```bash
./regx.bin -f file.txt -m 3200
```

#### Parse Django (PBKDF2-SHA256) hashes

grep:

```bash
egrep 'pbkdf2_sha256\$[0-9]{1,6}\$[[:print:]]{57}' file.txt
```

RegX:

```bash
./regx.bin -f file.txt -m 10000
```

#### Parse Bitcoin hashes

grep:

```bash
egrep '\$bitcoin\$[0-9]{1,3}\$[a-f0-9]{40,}\$[0-9]{2}\$[a-f0-9]{2,}\$[0-9]{2,}\$[0-9]{1,}\$[0-9]{1,}\$[0-9]{1,}\$[0-9]{1,}' file.txt
```

RegX:

```bash
./regx.bin -f file.txt -m 11300
```

As shown in the examples above, RegX's built-in support for popular hashcat algorithms makes parsing hashes seamless.

RegX also supports a wide range of regex patterns compatible with RE2 by using the `-r {regex_pattern}` option.

More info on RE2: https://github.com/google/re2/wiki/Syntax

### Usage Examples:

| Usage | Command Line |
|---|---|
| Parse all hex32 hashes (MD5, MD4, NTLM, etc.), both salted and non-salted | `./regx.bin -f file.txt -m hex32` |
| Parse bcrypt hashes by hashcat mode | `./regx.bin -f file.txt -m 3200` |
| Parse bcrypt hashes by algorithm name | `./regx.bin -f file.txt -m bcrypt` |
| Parse a custom hexadecimal hash length | `./regx.bin -f file.txt -m hex{nth}` |
| Use a custom RE2 regex | `./regx.bin -f file.txt -r '[a-fA-F0-9]{32}'` |
| Save matching lines to a file | `./regx.bin -f file.txt -m hex32 > output.txt` |
| Display version information | `./regx.bin -version` |
| Display help menu | `./regx.bin -help` |

### Supported Options:

| Flag | Description |
|---|---|
| -f | Input file containing hashes (required) |
| -m | Built-in hash mode, algorithm name or hexadecimal length |
| -r | Custom RE2-compatible regular expression |
| -version | Displays version information |
| -help | Displays help menu |

The `-f` flag is required along with either `-m` or `-r`. The `-m` and `-r` flags cannot be used together.

### Supported Hash Algorithms (more will be added):

RegX supports custom hexadecimal hash lengths:

- `-m hex32` covers HEX32 hashes such as MD5, MD4 and NTLM.
- `-m hex40` covers HEX40 hashes such as SHA1, MySQL5 and RIPEMD-160.
- Custom hexadecimal lengths can also be specified. For example, `-m hex56` covers SHA224 hashes.

| Mode | Hashcat Mode | HEX |
|---|---|---|
| crc32 | 11500 | hex8 |
| crc64 | 28000 | hex16 |
| hex32 (MD4) | 900* | hex32 |
| md5 | 0 | hex32 |
| ntlm | 1000 | hex32 |
| ripemd160 | 6000 | hex40 |
| sha1 | 100 | hex40 |
| mysql | 300 | hex40 |
| sha224 | 1300 | hex56 |
| sha256 | 1400 | hex64 |
| sha384 | 10800 | hex96 |
| sha512 | 1700 | hex128 |
| metamask | 26600 | |
| bitcoin | 11300 | |
| pbkdf2sha256 | 10000 | |
| bcrypt | 3200 | |
| sha512crypt | 1800 | |
| md5crypt | 500 | |
| phpass | 400 | |

\* MD4 hashes are supported through `-m hex32`. The `md4` and `900` mode aliases are not currently implemented.

Additional supported algorithm aliases:

| Algorithm | Aliases |
|---|---|
| phpass | phpbb3, joomla, wordpress |
| pbkdf2sha256 | pbkdf2-sha256, pbkdf2_sha256 |
| sha512crypt | sha512-crypt, sha512_crypt |

### Notes:

- RegX outputs complete matching lines, including salts and plaintexts when present.
- Hexadecimal patterns match both uppercase and lowercase characters.
- Hash algorithms that share the same hexadecimal length cannot be distinguished by length alone.
- Output order may differ from input order due to multithreaded processing.
- Input files should end with a newline.

### Compile from source:

If you want the latest features and improvements, you can compile RegX directly from source code.

Requirements:

- Git
- Go (see [go.mod](go.mod) for the minimum required Go version)

Clone the repository:

```bash
git clone https://github.com/cyclone-github/regx.git
cd regx
```

Compile the binary:

```bash
go build -trimpath -ldflags="-s -w" .
```

To compile and install the binary to your Go binary directory:

```bash
go install -trimpath -ldflags="-s -w" .
```

Compile from source code how-to:

- https://github.com/cyclone-github/scripts/blob/main/intro_to_go.txt

### Changelog:

- https://github.com/cyclone-github/regx/blob/main/CHANGELOG.md

### Related Projects:

- [hashgen](https://github.com/cyclone-github/hashgen) - High-performance hash generator written in Go
- [crackmon](https://github.com/cyclone-github/crackmon) - Hashcat and mdxfind crack rate monitoring tool

### References:

- RE2 regex syntax: https://github.com/google/re2/wiki/Syntax
- Go regexp package: https://pkg.go.dev/regexp
- Hashcat example hashes: https://hashcat.net/wiki/doku.php?id=example_hashes

### License:

GNU General Public License v2.0.

See [LICENSE](LICENSE) for licensing information.

If you found RegX to be helpful, please consider giving this repository a star!
