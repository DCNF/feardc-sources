# FearDC source archive

FearDC is a Windows client for the Direct Connect network: a fork of
DC++ 0.883 with TLS-encrypted NMDC (NMDCS) support and NMDC extension
support. Upstream: https://github.com/RoLex/feardc

This repository is an archive of the upstream Git history as it was last
published. The upstream repository was removed and FearDC was replaced by
a closed-source client, so this copy is kept to keep the GPLv3 sources
available.

## What is here

- `main` — the upstream history, unmodified. Last commit `59515c0a`
  (2026-06-20).
- `dcnf` — `main` plus this file.
- Tags — `pre-1.3.0.0`, `pre-1.3.2.0`, `1.3.2.1`. The last published build,
  1.3.2.2 (2026-02-28), was not tagged; `main` also contains commits made
  after that release.

## License

GNU GPLv3. See `License.txt` (DC++ copyright Jacek Sieka and contributors,
with the OpenSSL linking exception) and `ThirdPartyLicenses.txt` for the
bundled components.

## Building

See `Compile.txt` (SConstruct, MinGW/MSVC).

## Links

- DC++: https://dcplusplus.sourceforge.io
- DCNF: https://dcnf.github.io
