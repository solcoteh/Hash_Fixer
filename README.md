# Hash_Fixer

**Hash_Fixer** is a simple command-line tool written in Python that repairs damaged or corrupted hash values. It detects illegal characters (anything outside `0-9`, `a-f`, `A-F`) and optionally removes them, then handles uppercase hexadecimal characters (`A-F`) by deleting or converting them to lowercase.

This repository is the consolidated version of `Hash_Fixer` and `AzaziL-Hash_Fixer-Tool`, which contained the same functionality.

## Features

- Detects and lists illegal characters that are not valid hexadecimal digits.
- Optionally removes illegal characters from the input.
- Detects uppercase hexadecimal characters (`A-F`).
- Lets you either delete uppercase characters or convert them to lowercase.

## Requirements

- Python 3

## Usage

1. Clone the repository or download `Hash_Fixer.py`.
2. Open a terminal in the directory containing the script.
3. Run:

   ```bash
   python3 Hash_Fixer.py
   ```

4. Enter the hash value when prompted and follow the interactive prompts.

## Example

```text
Enter the text: 1AbCdEf2

Found 3 uppercase characters: A, C, E
Do you want to delete them? (Y/N): y
Text after removing uppercase characters: 1bdf2
```

## Use Cases

- Repairing corrupted hash values during data recovery.
- Cleaning hash input before verification.
- Hash manipulation and analysis in scripts and tooling.

## Disclaimer

The tool is provided as-is without any warranty. Use it at your own risk. The author and contributors are not responsible for any damages or losses caused by the use of this tool.
