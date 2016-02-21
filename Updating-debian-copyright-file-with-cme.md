## Updating debian copyright file with cme ##

The command `cme update dpkg-copyright` relies on `licensecheck` to
mine source files to extract copyright and license
information. Unfortunately, the result can be lackluster:

* some file types are not known by licensecheck
* some files do not contain information
* some files are not parsed correctly and the legal information
contain garbage,

Let's see how to improve the results.

For what it's worth, the examples shown are coming from `moarvm`
package.

## Getting started

First install [libonfig-model-dpkg-perl](https://packages.qa.debian.org/libc/libconfig-model-dpkg-perl.html) at least at version 2.074.

Then, run `scan-copyrights` in your source package file. The command
will probably issue a lot of messages like:

    skipped file ./debian/README.source
    skipped file ./lib/MAST/Ops.nqp
    skipped file ./build/config.h.in
    skipped file ./3rdparty/libatomic_ops/config.guess
    skipped file ./3rdparty/dyncall/dyncall/dyncall_call_mips_n64_gas.s
    skipped file ./3rdparty/dyncall/dyncall/dyncall_call_x64_generic_masm.asm
    skipped file ./3rdparty/dyncall/test/call_suite/mk-cases.lua

These warnings are shown by `licensecheck` when a file type is not
parsed. This may usual expected for files like `config.guess` or
`README.source`, but is definitely a problem for `lua` or assembly
files (`s` or `asm` suffixes). In the first case, we want to suppres
the warning. In the latter case, we want to force licensecheck to
parse the files.

This can be done with `debian/copyright-scan-patterns.yml` file. This
files contains a list of suffixes (or patterns) to scan or to
skip. This list of patterns is *added* to `licensecheck` default
list. For instance `moarvm` package contains something like:

    ---
    check:
      suffixes:
      - asm
      - lua
      - nqp
      - s
      - template
    ignore:
      pattern:
      - /debian/
      - Makefile
      - MANIFEST
      - /config(.guess|ure|.h.in)
      suffixes:
      - generic
      - rst
      - jpg
      - txt
      - install
      - M
      - m4

This file forces `licensecheck` to parse `asm`, `lua`, `nqp` and
others files. The files matching a pattern in the ignore section are
silently skipped. You should edit a similar file until the list if
skipped files shown by `scan-copyrights` is reduced to a reasonable
size (or empty, depending of your definition of "reasonable").

You can edit this YAML file with your favorite editor.

You can also use the GUI provided by `cme edit dpkg`:

![cme-dpkg-scan-cop-patterns](images/cme-dpkg-scan-cop-patterns.png)



