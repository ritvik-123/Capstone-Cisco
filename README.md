# Capstone-Cisco

An IP address checker and base converter, built as a capstone project for a Cisco-affiliated Python course.

## What it does

- Prompts the user to enter 10 IPv4 addresses, validating each against a regex (`a.b.c.d` with each octet in `0-255`) and re-prompting until a valid address is entered.
- Converts every valid address into:
  - **Binary** (8 bits per octet)
  - **Octal** (3 digits per octet)
  - **Hexadecimal** (2 digits per octet)
- Writes the decimal, binary, octal, and hex forms of all 10 addresses to `IP.txt`.

## Built with

- Python 3
- [`inflect`](https://pypi.org/project/inflect/)

## Running it

```bash
pip install inflect
python IP.py
```

Enter 10 IP addresses when prompted. Results print to the console and are saved to `IP.txt`.

> Note: `IP.py` currently writes output to a hardcoded local path — update the `open(...)` path in the script if running outside the original author's machine.
