# Max Loader Custom Device Library

Additional device entries for the `LG.DAT` logic test library used by
[EE Tools](https://www.eetools.com) Max Loader device programmers
(TopMax, TopMax II, ChipMax, ChipMax2, UniMax, ProMax).

Max Loader ships with a library of TTL and CMOS logic test vectors, but its
coverage of older bipolar memory and static RAM is thin. This repository adds
entries for several devices commonly found in arcade, pinball, and vintage
computer hardware.

---

## Background

`LG.DAT` is a plain text file in the Max Loader installation directory, by
default:

```
%ProgramFiles(x86)%\EETools
```

Each device is declared with a header line giving the part name and its DIP pin
count, followed by one test vector per line. Within a vector, **character
position corresponds to physical pin number**, counting from pin 1.

| Character | Meaning |
| :-------: | ------- |
| `0` / `1` | Programmer drives the pin low / high |
| `L` / `H` | Programmer expects to read a low / high level |
| `Z`       | Programmer expects a high-impedance or undriven pin |
| `X`       | Don't care, pin is not tested |
| `C`       | Clock pulse |
| `G`       | Ground |
| `V`       | Vcc |

Lines use CRLF endings. A vector must contain exactly as many characters as the
pin count declared in its header.

---

## Installation

> **Back up your original library before doing anything else.**

1. Close Max Loader.
2. Navigate to the installation directory listed above.
3. Rename the existing `LG.DAT` to `LG.DAT.Original`.
4. Copy the library you want from this repository into that directory.
5. Rename it to `LG.DAT`.
6. Start Max Loader. The new devices appear in the device selection list.

To switch libraries, close Max Loader, swap the files, and reopen. To restore
factory behaviour, rename `LG.DAT.Original` back to `LG.DAT`.

---

## Files

| File | Contents |
| ---- | -------- |
| `LG.DAT.RAM` | Static and bipolar RAM tests for the 82S09, 6116, and 93422 |
| `LG.DAT.KLOV` | Logic device entries collected from the Arcade Museum (KLOV) community thread |

Only one library can be active at a time, which is a consequence of the size
limit described below.

### `LG.DAT.RAM`

| Entry | Device | Package | Organization | Outputs | Vectors |
| ----- | ------ | :-----: | ------------ | ------- | ------: |
| `.82S09` | Signetics 82S09 / 82S19 | 28-pin DIP | 64 x 9 bipolar | Open collector, inverting | 519 |
| `.6116`  | 6116 and compatibles    | 24-pin DIP | 2K x 8 static  | Three-state | 519 |
| `.93422` | AMD Am93422 and compatibles | 22-pin DIP | 256 x 4 bipolar | Three-state, noninverting | 1065 |

**Coverage.** Each entry opens with a settle preamble and a set of
memory-independent chip-disable checks, so a device that is unpowered or
incorrectly seated fails within the first few vectors rather than partway
through the array. A walking-bit section at a fixed address then verifies the
data path one bit at a time. The main body writes the array and reads it back in
a separate read-only pass, which is what gives genuine address decoder coverage.

**Device compatibility notes.**

- The **82S19** uses the same vector set as the 82S09. The two parts differ only
  in whether the outputs blank during a write cycle, and the outputs are marked
  don't-care during writes, so that difference is never exercised. Select
  `82S09` when testing an 82S19.
- The **93412** is the open-collector member of the 93422 family and shares its
  pinout. To convert, replace every `H` with `Z` inside the `.93422` block and
  rename the entry. `H` appears nowhere except as an expected output level, so a
  find-and-replace scoped to that block is the entire change.

### `LG.DAT.KLOV`

Logic device entries gathered from the Arcade Museum forum thread
[Adding chips to Max Loader](https://forums.arcade-museum.com/threads/adding-chips-to-max-loader.276116).
Credit for these belongs to the contributors of that thread.

---

## Technical notes

Two constraints are worth knowing about before you write your own entries.
Neither is documented by the vendor.

### Max Loader has a 64 KB library ceiling

`ml.exe` parses `LG.DAT` into a fixed buffer. Exceeding roughly 65,536 bytes
produces a null-pointer dereference rather than a graceful error:

```
Access violation at address 00526263 in module 'ml.exe'. Read of address 00000000.
```

The failure occurs at load time, not at test time, and the offending entry is
not identified. If you see this dialog after editing the library, check the file
size first. This is why the device families here are distributed as separate
libraries rather than as one combined file.

### RAM entries require guarded writes

The programmer applies each vector by updating its pin drivers, with no
guarantee about the relative order in which individual pins settle. If the
address bus changes state while `/WE` is asserted, the device writes to whatever
intermediate addresses the bus passes through, silently corrupting locations
that were never targeted.

Every write in these entries is therefore a three-vector sequence:

```
0000000001111G0XXXXXXXXX000V    address and data set, /WE high
0000000001110G0XXXXXXXXX000V    /WE pulsed low, address already stable
0000000001111G0XXXXXXXXX000V    /WE returned high before the address moves
```

The address is only ever allowed to change while `/WE` is high. A single
unguarded write is enough to fail a test, including the very first vector of an
entry, where the device may still be settling after power is applied.

With this in place, a write-all-then-read-all structure is safe, and the
readback pass provides address decoder coverage that a simple
write-then-verify-immediately pattern cannot.

---

## Disclaimer

These entries are provided as-is. Verify any pinout against the manufacturer
datasheet before use, and keep a backup of your original `LG.DAT`. Testing a
device with an incorrect vector set can damage it.

## Contributing

Additional device entries are welcome. Please include the manufacturer and part
number, the package and pin count, a note on whether the outputs are three-state
or open collector, and confirmation that the entry has been validated against a
known-good device.
