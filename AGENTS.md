# AGENTS.md

## Cursor Cloud specific instructions

### What this is
`APK Analyzer Pro v4.0` is a single-file, standalone Python 3 CLI tool for static forensic analysis of Android `.apk` files (`apk_analyzer_pro.py`). There are **no services, servers, databases, or ports** — it is a local command-line program. Setup/usage commands live in `README.md` (written in Uzbek) and the only dependency is in `requirements.txt` (`cryptography`).

### Distribution / source layout (non-obvious)
`apk_analyzer_pro.py` is a "protected" build: the real ~3,100-line source is base85+zlib-compressed into the `_B` string and `exec`'d at runtime. Do **not** try to edit the logic in-place — the readable code is only produced at runtime. To read the actual implementation for reference, decode it:
```bash
python3 - <<'PY'
import base64, zlib, re
src = open('apk_analyzer_pro.py').read()
b = ''.join(re.findall(r"'([^']*)'", re.search(r'_B = \((.*?)\)\n_S', src, re.S).group(1)))
open('/tmp/decoded_source.py','w').write(zlib.decompress(base64.b85decode(b)).decode())
PY
```

### Running / testing
- There is **no build step, no test suite, and no lint config** (no Makefile / pyproject.toml / CI). "Testing" means running the CLI directly.
- License-free modes (always runnable): `--version` and `--decrypt "<base64>" --key <K> --iv <IV>` (AES-256-CBC / PKCS5 C2-payload decryption — the core crypto engine).
- Quick end-to-end smoke test of the decrypt engine (no license required):
  ```bash
  python3 apk_analyzer_pro.py --decrypt "$(python3 -c 'from cryptography.hazmat.primitives.ciphers import Cipher,algorithms,modes; from cryptography.hazmat.backends import default_backend; import base64; k=b"0123456789abcdef0123456789abcdef"; iv=b"abcdef9876543210"; pt=b"hello-c2"; pt+=bytes([16-len(pt)%16])*(16-len(pt)%16); e=Cipher(algorithms.AES(k),modes.CBC(iv),backend=default_backend()).encryptor(); print(base64.b64encode(e.update(pt)+e.finalize()).decode())')" --key 0123456789abcdef0123456789abcdef --iv abcdef9876543210
  ```

### License gate (important blocker)
Full APK analysis (`python3 apk_analyzer_pro.py <app.apk> [--all]`) is gated behind a **one-time license code verified with an Ed25519 signature**. The program ships only the public key (`LICENSE_PUBKEY_HEX`), so valid codes **cannot be generated locally** — they must come from the author. Provide the code via `--license <CODE>`, `-l <CODE>`, or the `AAP_LICENSE` environment variable/secret. Without a valid, unexpired code the analysis path cannot run (it either prompts interactively or exits). Each code allows 2 APKs; usage is tracked in `~/.apk_analyzer_license.json`.
- If you need to run full APK analysis in cloud, set the `AAP_LICENSE` secret to a valid author-issued code.
- When running without a code non-interactively, redirect stdin from `/dev/null` (e.g. `... </dev/null`) so the interactive license prompt does not hang.

### Optional system tools
`openssl` (certificate/PKCS#7 analysis) and `unzip` (dex-extraction fallback) are invoked via `subprocess`; the tool degrades gracefully if they are absent. Both are already present on the base image.
