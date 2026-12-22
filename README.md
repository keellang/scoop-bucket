# Scoop Bucket for Keel

Official [Scoop](https://scoop.sh) bucket for the **[Keel](https://github.com/keellang/keel)** programming language on Windows (`x86_64`).

## Install

```powershell
scoop bucket add keellang https://github.com/keellang/scoop-bucket
scoop install keellang/keel
```

For native compilation (`keel build` / `keel run`), ensure `clang` is available on your `PATH` (for example via `scoop install llvm` or Visual Studio Build Tools).

## Verify

```powershell
keel --version
```

## License

MIT + NO CLAUDE License (MITNC-1.0, `LicenseRef-MITNC-1.0`) — see [LICENSE](LICENSE).
