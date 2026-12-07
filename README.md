# gguf-header-check

Catch broken GGUF model headers (bad magic, truncated tables, tensor offsets that point outside the file) before a loader does.

[![Checks](https://github.com/bde-labs/gguf-header-check/actions/workflows/checks.yml/badge.svg)](https://github.com/bde-labs/gguf-header-check/actions/workflows/checks.yml) ![Python 3.9+](https://img.shields.io/badge/python-3.9%2B-blue) ![Zero Dependencies](https://img.shields.io/badge/dependencies-none-brightgreen) ![MIT License](https://img.shields.io/badge/license-MIT-green)

## Quickstart

```sh
# Run once without installing
uvx --from git+https://github.com/bde-labs/gguf-header-check gguf-header-check model.gguf

# Or install the command
pipx install git+https://github.com/bde-labs/gguf-header-check

# Or run from a clone
git clone https://github.com/bde-labs/gguf-header-check.git && cd gguf-header-check
python3 -B -m gguf_header_check --hex samples/good.hex
bash check    # unit tests plus the two sample runs
```

A clean sample:

```console
$ python3 -B -m gguf_header_check --hex samples/good.hex
summary: 0 findings, 0 info, 3 tensors, 2 metadata entries
$ echo $?
0
```

A sample with bad tensor offsets:

```console
$ python3 -B -m gguf_header_check --hex samples/bad-offsets.hex
offset-misaligned: tensor m.b offset 8 is not a multiple of 32
offset-misaligned: tensor m.c offset 100 is not a multiple of 32
offset-out-of-bounds: tensor m.c ends at 372 but the file has 288 bytes
...
tensor-overlap: tensors m.a and m.b overlap
info size-not-checked: tensor m.q type 2 is not a fixed-width type
summary: 5 findings, 1 info, 5 tensors, 1 metadata entries
$ echo $?
1
```

## Usage

```
gguf-header-check [--hex] FILE
python3 -B -m gguf_header_check [--hex] FILE
python3 -B -m gguf_header_check.cli [--hex] FILE
```

The tool reads one FILE. It has no dependencies outside the Python standard library.

- Without `--hex`, FILE is a binary GGUF file. The tool reads the header from the first 67108864 bytes (64 MiB) and uses the real file size for bounds checks. It does not load tensor data.
- With `--hex`, FILE is a text file of hexadecimal bytes. Lines that begin with `#` are comments. Spaces, tabs and line breaks are ignored. The text must be UTF-8 and at most 1 MiB. The samples in `samples/` use this format. They are synthetic hex text with tiny made-up tensors, not real models.
- Reading from stdin (`-`) is not supported.

Output is one line per finding (`RULE: detail`), then one line per info note (`info RULE: detail`), then a `summary:` line. Each list shows at most 200 lines; the rest are counted in a `... N more ... not shown` line.

Exit codes:

| Code | Meaning |
| ---- | ------- |
| 0 | No findings. Info lines can still appear. |
| 1 | One or more findings. |
| 2 | Input or command error, for example an unknown option, a missing FILE, an unreadable or empty file, or invalid hex. |

## Findings

Some rules stop the parse, because the rest of the header cannot be read safely. The others are collected and the check continues.

| Rule | Stops parse | Meaning |
| ---- | ----------- | ------- |
| `bad-magic` | yes | The first four bytes are not `GGUF`. |
| `possibly-big-endian` | yes | The version field reads as 2 or 3 only in big-endian byte order. |
| `unsupported-version` | yes | The version is not 2 or 3. |
| `table-exceeds-file` | yes | A count, string length or field needs more bytes than the file has. |
| `header-too-large` | yes | The metadata and tensor tables extend past the first 67108864 bytes read. |
| `unknown-value-type` | yes | A metadata value has an unknown type, or arrays nest deeper than 4. |
| `bad-dimensions` | yes | A tensor has `n_dimensions` outside 1 to 4. |
| `bad-bool` | no | A bool value or bool array element is not 0 or 1. |
| `key-too-long` | no | A metadata key is longer than 65535 bytes. |
| `name-too-long` | no | A tensor name is longer than 64 bytes. |
| `size-overflow` | no | A tensor element count or byte size, or the total tensor byte size, is too large to represent. |
| `bad-alignment` | no | `general.alignment` is not a UINT32, or is not a nonzero multiple of 8. |
| `offset-misaligned` | no | A tensor offset is not a multiple of the alignment (default 32). |
| `offset-out-of-bounds` | no | A tensor starts or ends past the end of the file. |
| `tensor-overlap` | no | Two tensor byte ranges overlap. |
| `size-not-checked` | info | The tensor type is not a fixed-width type, so its byte size is not checked. |

## Limits

- This checks header consistency only. A clean result does not mean a model is safe or that a given loader will accept it.
- This is not a malware scanner.
- The tool was written from the GGUF spec text with no code from ggml, llama.cpp, Ollama or `gguf-py`.
- Quantized block sizes are not in the spec text, so those tensors are `size-not-checked`.
- Version 2 files were not compared field by field with version 3.
- Big-endian files cannot be told apart reliably.
- Overlap checks compare adjacent ranges sorted by offset, so a range containing two others can hide an overlap.

## Contributing

Bug reports and sample files that the tool gets wrong are welcome in [issues](https://github.com/bde-labs/gguf-header-check/issues). For questions and ideas, use [discussions](https://github.com/bde-labs/gguf-header-check/discussions). Run `bash check` before you send a change.
