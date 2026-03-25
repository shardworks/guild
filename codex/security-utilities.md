# Security-Sensitive Utilities

Do not hand-roll security-sensitive utilities when established standard library functions or well-maintained packages exist. This includes:

- **HTML encoding/escaping** — use a proven library, not a custom regex or replace chain
- **URL encoding** — use built-in `encodeURIComponent` / `URL` APIs
- **Cryptographic operations** — use Node's `crypto` module or established libraries
- **Input sanitization** — use purpose-built sanitization libraries

A lightweight dependency footprint does not mean reimplementing solved problems. A one-line dependency on a proven escaping library is better than a four-line hand-rolled function with subtle correctness gaps.
