# ppdeep-blood: a port of the Python library ppdeep in Blood

ppdeep-blood is an independent port of part of the Python library [ppdeep](https://github.com/elceef/ppdeep) 20260221 to [Blood](https://github.com/anomalyco/blood), called from Python. What the library is for: fuzzy hashes that show how alike two files are, compatible with ssdeep. Blood is pre-alpha, so keep the original installed.

Part of [Mac on Blood](https://github.com/Angroys/mac-on-blood) · [Similar libraries](https://github.com/Angroys/mac-on-blood/blob/main/libraries/topics/encoding.md) · [Port](port.py) · [Tests and benchmarks](suite.py)

## What it covers

`hash`, `hash_from_file` and `compare`, which is the whole library

**Limits:** `hash_from_file` reads the whole file into memory. `compare` finds common parts with a better method.

## Use

You need Blood 0.0.23, Clang 16 or later and Python 3.11 or later. It is not on PyPI yet.

```sh
git clone https://github.com/Angroys/ppdeep-blood.git
cd ppdeep-blood
python3 run.py build
```

Then, from Python in that folder:

```python
import mor_ffi
port = mor_ffi.load("ppdeep")
```

## Tests

3 tests in Blood, and 391 cases with the same result as the original. The port refused 1 more cases, because it does not cover them.

To run them yourself, and the benchmarks too:

```sh
pip install -r requirements.txt   # the original
python3 run.py all
```

## Benchmarks

Processor time in milliseconds. Lower is better.

| Task | Python | Blood | Result |
| --- | ---: | ---: | --- |
| Hash 50 KB | 38.3 | 0.502 | 76 times faster |
| Compare two hashes | 2.28 | 0.011 | 208 times faster |
| Hash 100 bytes | 0.0472 | 0.00234 | 20 times faster |

Linux x86_64, Python 3.11.2. [How it was measured](https://github.com/Angroys/mac-on-blood/blob/main/libraries/README.md#how-the-ports-were-measured)

## Questions

### Can ppdeep-blood replace the Python library ppdeep?

Only for the part it covers: `hash`, `hash_from_file` and `compare`, which is the whole library. `hash_from_file` reads the whole file into memory. `compare` finds common parts with a better method. For input it does not cover it stops with an error. You build it yourself, and importing ppdeep still loads the original.

### Is ppdeep-blood faster than ppdeep?

In the main task (Hash 50 KB) this project measured 38.3 ms for the original and 0.502 ms for the Blood version, which is 76 times faster. No measured task was slower.

### Does ppdeep-blood run on Linux and macOS?

It was built and tested on Linux x86-64 and on a Mac with Apple silicon. The speed was measured on Linux only. Windows was not tried.

## License

The original is under Apache-2.0, and its license text is in [LICENSE](LICENSE). The port keeps that license. This project is not affiliated with the original project.
