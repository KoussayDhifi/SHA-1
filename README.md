# SHA-1 C Implementation

A standalone C implementation of the SHA-1 cryptographic hash function. This project accepts either a command-line string or a text file, processes the input through SHA-1 padding and compression, and prints the resulting 160-bit digest as 40 lowercase hexadecimal characters.

> **Educational project:** SHA-1 is considered cryptographically broken and is not suitable for security-sensitive applications. Prefer SHA-256 or another modern cryptographic hash function in production systems.

## Features

- Implements SHA-1 from first principles in C
- Supports hashing a string passed on the command line
- Supports hashing the contents of a file
- Performs SHA-1 message padding
- Uses the five SHA-1 working variables and four round constants
- Builds with GCC through a Makefile
- Includes the intermediate stages as separate C modules

## Known output

The SHA-1 digest of `abc` is:

```text
SHA1 = a9993e364706816aba3e25717850c26c9cd0d89d
```

## Requirements

- Linux or another POSIX-like environment
- GCC
- Make
- Standard C libraries
- `libm` (`-lm` is included in the build command)

## Building

From the repository root, run:

```bash
make
```

The Makefile compiles each source file in `src/` into an object file under `build/`, then links the executable as `final`.

To rebuild from scratch:

```bash
make clean
make
```

## Usage

The executable requires exactly two positional arguments:

```text
./final <mode> <value>
```

### Hash a string

Use `-s` followed by the string:

```bash
./final -s abc
```

If the string contains spaces, quote it:

```bash
./final -s "hello world"
```

### Hash a file

Use `-f` followed by the path to a file:

```bash
./final -f README.md
./final -f /path/to/message.txt
```

The file is read as raw bytes and its full content is used as input.

### Example output

```text
$ ./final -s abc
SHA1 = a9993e364706816aba3e25717850c26c9cd0d89d
```

## Command-line behavior

- The program requires an input mode and a value.
- `-s` selects string input.
- `-f` selects file input.
- Strings containing spaces should be enclosed in quotes.
- An empty or nonexistent file is reported through the file-reading code.
- A nonexistent file causes the program to print an error and exit.
- An unknown mode or an incorrect number of arguments causes an error and exit.

## How it works

The implementation follows the main SHA-1 processing pipeline:

```mermaid
flowchart LR
    A[Read string or file] --> B[Encode characters as 8-bit binaries]
    B --> C[Add padding and 64-bit length]
    C --> D[Split into 512-bit blocks]
    D --> E[Initialize five working variables]
    E --> F[Run 80 SHA-1 rounds per block]
    F --> G[Add variables modulo 2^32]
    G --> H[Convert 160 bits to 40 hexadecimal characters]
```

### 1. Input

`src/readingInput.c` handles:

- `-s` string input
- `-f` file input
- basic argument validation
- file size detection and loading

### 2. Encoding

`src/encode.c` converts each input character into an eight-bit binary representation.

### 3. Padding

SHA-1 requires a message whose length is a multiple of 512 bits. The padding process:

1. Appends one `1` bit.
2. Appends enough `0` bits until the message length is 64 bits short of a 512-bit boundary.
3. Appends the original message length as a 64-bit unsigned integer.

The size calculation is implemented in `src/calcPaddedSize.c`, and the padding itself is in `src/padding.c`.

### 4. Block processing

`src/hashComputation.c` splits the padded message into 512-bit blocks and processes each block through 80 rounds using:

- the SHA-1 logical functions
- the four SHA-1 constants
- 32-bit addition modulo $2^{32}$
- cyclic 32-bit left rotations
- a message schedule

### 5. Output

The final five 32-bit working variables are concatenated into a 160-bit digest. `src/decode.c` converts that binary result into a 40-character lowercase hexadecimal string.

## Repository structure

```text
.
├── Makefile                 # Build and cleanup rules
├── README.md
├── build/                   # Generated object files
├── docs/
│   ├── architecture.md
│   └── design.md
├── final                   # Built executable
├── include/                 # Public C header files
│   ├── calcPaddedSize.h
│   ├── decode.h
│   ├── encode.h
│   ├── functions.h
│   ├── hashComputation.h
│   ├── logicalOperators.h
│   ├── padding.h
│   └── readingInput.h
└── src/
    ├── calcPaddedSize.c     # Padded-size calculation
    ├── decode.c             # Binary/hexadecimal conversion
    ├── encode.c             # Character-to-binary conversion
    ├── functions.c          # SHA-1 functions and rotations
    ├── hashComputation.c    # SHA-1 rounds and block processing
    ├── logicalOperators.c   # Basic bitwise operations
    ├── main.c               # Program entry point
    ├── padding.c            # Message padding
    └── readingInput.c       # CLI and file input
```

## Architecture overview

The project is divided around the different stages of SHA-1:

- `main.c` coordinates the complete pipeline and initialization of the initial hash values.
- `readingInput.c` acquires string or file input.
- `encode.c` converts text to binary integers.
- `calcPaddedSize.c` and `padding.c` produce the padded message.
- `logicalOperators.c` provides low-level bit operations.
- `functions.c` implements SHA-1 round functions, modular addition, and rotations.
- `hashComputation.c` implements the SHA-1 message schedule and compression loop.
- `decode.c` converts the final binary digest to hexadecimal text.

## Cleaning build artifacts

```bash
make clean
```

This rule removes object files and legacy build outputs. Re-run `make` afterward to build the executable again.

To manually remove and rebuild everything:

```bash
rm -f final build/*.o
make
```

## Validation

A quick validation is to compare `abc` against the well-known SHA-1 test vector:

```bash
./final -s abc
```

Expected:

```text
SHA1 = a9993e364706816aba3e25717850c26c9cd0d89d
```

You can also compare file output against a system utility:

```bash
./final -f README.md
sha1sum README.md
```

The hash values should match for the same file content, aside from formatting differences.

## Limitations and notes

- This implementation is intended for learning and demonstration, not high-assurance cryptographic use.
- Input handling currently uses `strlen`, so embedded `NUL` bytes in string mode are not meaningful.
- File mode reads the file in binary from the operating system viewpoint, but tests its file size using C file APIs.
- Some source and header files contain legacy comments or sections that are not used by the main pipeline.
- No external SHA-1 library is used: the implementation calculates the digest directly in C.
- SHA-1 collision resistance is broken; do not use this project for signatures, passwords, integrity guarantees, or certificates.

## Contributing

1. Fork the repository.
2. Create a feature branch.
3. Make and test your changes.
4. Open a pull request describing the modification.

For build changes, verify both a clean build and at least the `abc` test vector.

## License

No license is currently included in this repository. All rights remain with the repository owner unless a license is explicitly added.
