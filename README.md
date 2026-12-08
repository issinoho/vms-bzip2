<p align="center">
  <img src="docs/images/banner.svg" alt="bzip2 for OpenVMS: a DECterm window compressing a file" width="100%">
</p>

# bzip2 for OpenVMS

[![Release](https://img.shields.io/github/v/release/issinoho/vms-bzip2?label=release)](https://github.com/issinoho/vms-bzip2/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/issinoho/vms-bzip2/total?label=downloads)](https://github.com/issinoho/vms-bzip2/releases)
![OpenVMS](https://img.shields.io/badge/OpenVMS-IA64%20%7C%20x86--64%20%7C%20Alpha%20%7C%20VAX-blue)
[![License](https://img.shields.io/badge/license-bzip2--1.0.6-blue)](LICENSE)

[bzip2](https://sourceware.org/bzip2/) (**1.0.8**), the block-sorting compressor, built natively for
OpenVMS on **IA64**, **x86-64**, **Alpha** and **VAX**, following its own releases. It belongs to the same family as
[GNU grep](https://github.com/issinoho/vms-grep), [GNU sed](https://github.com/issinoho/vms-sed),
[GNU awk](https://github.com/issinoho/vms-awk), [GNU make](https://github.com/issinoho/vms-make),
[GNU diffutils](https://github.com/issinoho/vms-diffutils),
[GNU patch](https://github.com/issinoho/vms-patch), [GNU m4](https://github.com/issinoho/vms-m4),
[GNU Bison](https://github.com/issinoho/vms-bison), [flex](https://github.com/issinoho/vms-flex),
[GNU Wget](https://github.com/issinoho/vms-wget), [curl](https://github.com/issinoho/vms-curl),
[PCRE2](https://github.com/issinoho/vms-pcre2), [zlib](https://github.com/issinoho/vms-zlib),
[XZ Utils](https://github.com/issinoho/vms-xz), [Zstandard](https://github.com/issinoho/vms-zstd)
and [MariaDB](https://github.com/issinoho/vms-mariadb) for OpenVMS.

This repository holds **only our changes**: every build starts from the signed release tarball (Mark
Wielaard's key, pinned in `keys/`), applies our patches and adds our VMS files. bzip2 has no
configure; `vms/descrip.mms` compiles the sources its Makefile lists (`prepare.sh` checks they
agree).

## Status

**Released: [v1.0.8-vms2](https://github.com/issinoho/vms-bzip2/releases/tag/v1.0.8-vms2)** (stdout redirected to a file, below) for x86-64 and Alpha;
IA64 (its build node unavailable) and VAX stay on [v1.0.8-vms1](https://github.com/issinoho/vms-bzip2/releases/tag/v1.0.8-vms1) for now.

| | IA64 (OpenVMS V8.4-2L3, VSI C 7.4) | x86-64 (OpenVMS E9.2-4, VSI C 7.7) | Alpha (OpenVMS V8.4-2L2, VSI C 7.4) | VAX (OpenVMS V7.3, Compaq C 6.4) |
|---|---|---|---|---|
| Kit version | vms1 | **vms2** | **vms2** | vms1 |
| Builds | yes | yes | yes | yes (patch 0005) |
| Smoke test: upstream's own test (sample1-3 decompress to the reference files and compress at -1, -2, -3 to the reference `.bz2` files byte for byte), a text-file round trip, `-t`, `bzip2recover`, a `/NAMES=UPPERCASE` program linking with `LIBBZ2.OLB`, error statuses; from vms2, stdout redirected to a file (`--version`, `-dc` of text, `-c` of text and of an image) | 12/12 | 16/16 | 16/16 | 12/12 (the stdout checks are not run on VAX) |
| Kit install, smoke test on the installed kit, remove | clean | clean | clean | clean |
| PCSI kit (`BZIP2`) | [v1.0.8-vms1](https://github.com/issinoho/vms-bzip2/releases/tag/v1.0.8-vms1): `ISSINOHO-I64VMS-BZIP2-V0100-8E1-1.PCSI` (`V1.0-8E1`) | [v1.0.8-vms2](https://github.com/issinoho/vms-bzip2/releases/tag/v1.0.8-vms2): `ISSINOHO-X86VMS-BZIP2-V0100-8E2-1.PCSI` (`V1.0-8E2`) | [v1.0.8-vms2](https://github.com/issinoho/vms-bzip2/releases/tag/v1.0.8-vms2): `ISSINOHO-AXPVMS-BZIP2-V0100-8E2-1.PCSI` (`V1.0-8E2`) | [v1.0.8-vms1](https://github.com/issinoho/vms-bzip2/releases/tag/v1.0.8-vms1): `ISSINOHO-VMS-BZIP2-V0100-8E1-1.PCSI` (`V1.0-8E1`) |

**vms2** fixes bzip2 with stdout redirected to a file by DCL (`PIPE bzip2 ... > file`), which
makes a VFC record file. In vms1, `bzip2 -dc` wrote text there one character per record, and a
file made by `bzip2 -c` was rejected by `bzip2 -d`, `-dc` and `-t` ("not a bzip2 file"). The
four new smoke checks fail with the vms1 kit.

On **VAX** (ODS-2 disks, a C library without `lstat()` or `fchmod()`), bzip2 compresses
`file` to `file.bz2`: a name such as `file.txt.bz2` needs ODS-5, so give bzip2 files without a
type or use `-c`. A compressed file gets the default protection rather than the original's.
Files over 2 GB are not supported. The VAX tree was built and tested over Telnet/FTP, as the
VAX has no SSH.

## Installing the kit

Download the kit for your architecture from the
[latest release](https://github.com/issinoho/vms-bzip2/releases/latest) and check it against the
release's `SHA256SUMS`. A kit downloaded through a non-VMS system loses its record format, so
restore that first, then install it:

```
$ SET FILE/ATTRIBUTE=(RFM:FIX,LRL:8192,MRS:8192,RAT:NONE) ISSINOHO-*-BZIP2-V0100-8E2-1.PCSI
$ PRODUCT INSTALL BZIP2 /PRODUCER=ISSINOHO /SOURCE=dev:[dir]
$ @BZIP2$ROOT:[000000]BZIP2$SETUP.COM
$ bzip2 "-k" file.txt
```

It installs `bzip2` and `bzip2recover` in `[BZIP2.BIN]`, `LIBBZ2.OLB` (libbz2) in `[BZIP2.LIB]`,
`BZLIB.H` in `[BZIP2.INCLUDE]`, `BZIP2$SETUP.COM`, the documentation and `README.VMS` in
`[BZIP2.DOC]`, and `SYS$STARTUP:BZIP2$STARTUP.COM`, which defines `BZIP2$ROOT` (add it to
`SYS$MANAGER:SYSTARTUP_VMS.COM`). `PRODUCT REMOVE BZIP2` removes it.

## On VMS

- **Commands:** `BZIP2$SETUP.COM` defines `bzip2`, `bunzip2` (`bzip2 -d`), `bzcat`
  (`bzip2 -dc`) and `bzip2recover`.
- **Text files:** a VMS text file (variable-length or VFC records) is compressed as text:
  its records become LF-terminated lines, as on Unix, and decompressing gives a Stream_LF
  file with the same lines. Any other file (stream, fixed-length records: executables, kits)
  is compressed byte for byte.
- **Redirected output:** DCL redirection (`PIPE bzip2 -dc x.bz2 > x.txt`) makes a VFC record
  file; text goes there one record per line, and a `.bz2` written there
  (`PIPE bzip2 -c x.txt > x.txt.bz2`) decompresses and tests with bzip2. Such a file holds
  the compressed bytes in records: to copy a `.bz2` to another system, make it with `-k`.
- **`--version`** prints its banner on stderr and then, as upstream does, compresses standard
  input to standard output: with stdout redirected it reads SYS$INPUT, so add `< NLA0:`
  (`PIPE bzip2 --version < NLA0: > x.bz2`) to get an empty `.bz2` stream.
- **The library:** compile with `/INCLUDE=BZIP2$ROOT:[INCLUDE]` and link with
  `BZIP2$ROOT:[LIB]LIBBZ2.OLB/LIBRARY`. It is compiled `/NAMES=(AS_IS,SHORTENED)` and its
  headers declare the API so, so programs compiled with any `/NAMES` link with it.
- **File names** such as `file.txt.bz2` need an ODS-5 disk.
- **Exit status:** a failed run has error severity under DCL, so `ON ERROR` works; under a
  GNV shell, `$?` is the exit code as on Unix.
- **Upper-case options in batch jobs:** under the TRADITIONAL DCL parse style unquoted
  options reach the program in lower case; quote them, use the long forms, or
  `$ SET PROCESS/PARSE_STYLE=EXTENDED` first.

## Patches

| Patch | Purpose |
|---|---|
| 0001 | `bzlib.h`: declare the API under `#pragma names as_is, shortened`, so programs compiled with any `/NAMES` link with the library. |
| 0002 | `bzip2.c`, `bzip2recover.c`: `exit()` through `vms_exit()` (an error severity under DCL); `main` ends with `exit()`. |
| 0003 | `bzip2.c`: a `BZIP2`/`BZIP` value starting with `$` is the foreign command that runs bzip2, not options (`getenv()` returns DCL symbols). |
| 0004 | `bzip2.c`: read a text file (variable-length or VFC records) as text, so its lines survive. |
| 0005 | `bzip2.c`: on VAX, `stat()` for `lstat()` (no symbolic links), no `fchmod()`, and `fdopen()` without `"b"` (the VAX C RTL refuses it). |
| 0006 | `bzip2.c`: decompress and test a VAR or VFC file (a `.bz2` made by DCL redirection) in text mode; in binary mode the C RTL returns each VFC record's control bytes with the data. |

## How to build

Set up `tools/nodes.conf` as described in
[vms-grep's README](https://github.com/issinoho/vms-grep#2b-build-on-vms-from-the-host-over-ssh).
The smoke tests compare files with VSI Perl, or with a small C program where there is no
Perl (Alpha, VAX).

```sh
git clone https://github.com/issinoho/vms-bzip2.git
cd vms-bzip2
tools/prepare.sh            # fetch + verify, patch, MMS lists, kit inputs
tools/build.sh ia64         # upload, then @[.VMS]BUILD on the node (MMS)
tools/test.sh ia64          # smoke test
tools/kit.sh ia64           # PCSI kit -> out/kits/
```

## Roadmap

1. Link this library into the other ports where they can use it (Wget, curl).
2. Offer the patches upstream.

## The family

This port is one of a family of ports and tools for OpenVMS, each following its upstream
releases. [openvms.issinoho.com](https://openvms.issinoho.com) lists them all, with the
newest kit for each architecture taken from their GitHub releases.

## Artwork

`docs/images/banner.svg` and `docs/images/icon.svg` were made for this project in the style
of classic DECwindows and VT terminals, like those of its sibling ports.

## Licence

bzip2 is free software under a BSD-style licence; see `LICENSE`. Our patches and VMS files are
distributed under the same terms.

OpenVMS is a trademark of VMS Software, Inc. This project is not affiliated with VMS
Software, Inc. or with the bzip2 project.
