# QuickSearchN

Instant search of files and folders by name for Windows 10 and 11. QuickSearchN keeps an index of your drives,
folders and network shares, searches millions of entries in milliseconds and keeps the index up to date.
It needs no runtime.

This repository holds only the program files of the latest version; the source code is not public.

## Download QuickSearchN 1.3.1

Click a file name to download it.

| File | For | Size | SHA-256 |
|---|---|---|---|
| [QuickSearchN-Setup.exe](https://github.com/rupturre5/quicksearch-releases/raw/main/QuickSearchN-Setup.exe) | Windows 10 / 11: install or update | 3.3 MB | `72bd1c6ad407820158dfafb92fbc8a762ece16166f2aaa96d4149fb1de0b0b79` |
| [QuickSearchN-Uninstall.exe](https://github.com/rupturre5/quicksearch-releases/raw/main/QuickSearchN-Uninstall.exe) | Windows: remove an installed copy | 0.3 MB | `b5506aea6ecec3ebfd26e975d4f599079f3b7b581c3806de43661cd6dae4e88d` |
| [QuickSearchN-User-Guide.pdf](https://github.com/rupturre5/quicksearch-releases/raw/main/QuickSearchN-User-Guide.pdf) | User guide | 2.1 MB | `f0657b972ceaa4a84d93c076e5bfd6e0d4d4cdc2bbf5055382abc0d999dc24e0` |
| [QuickSearchN.exe](https://github.com/rupturre5/quicksearch-releases/raw/main/QuickSearchN.exe) | Windows: run without installing | 0.5 MB | `51ee5a41089d195ae4f5bc9a8ebaa87977ca4dfeda0339cc7aa58154b2efc462` |

### What's new in 1.3.1

**Fixes**

- **Closing while Settings is open:** if setup or the uninstaller asked QuickSearchN to exit while its Settings window was open, it closed its window but kept running, and setup waited for it in vain. The Settings window now passes the request on, as the other dialogs already did.
- **Empty `content:`:** a search such as `content:"` (often just a moment while typing) read every file, which took minutes on a large folder. It now matches every file without opening any (2 ms instead of 158 s on System32).
- **`qsn scan`** of a folder that does not exist now ends with an error (exit code 2).

**Tested:** 87 engine tests, 34 setup tests (install, update, uninstall), the command line on a real index (repeatable results, damaged index gives an error) and closing on request with and without dialogs open.

Downloads: `QuickSearchN-Setup.exe` (install or update), `QuickSearchN-Uninstall.exe`, `QuickSearchN.exe` (run without installing), `QuickSearchN-User-Guide.pdf`.

## License

QuickSearchN is licensed under the [Apache License 2.0](LICENSE). Copyright 2026 Alexandru Gabriel Vasile; see [NOTICE](NOTICE).
