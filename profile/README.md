```
██                                  ██
██                                  ██
██                                  ██
██████████▄                ▄██████████
██       ▀██              ██▀       ██
██        ██              ██        ██
██        ██              ██        ██
██        ██              ██        ██
██       ▄██  ▄████████▄  ██▄       ██
██████████▀  ██▀      ▀▀▀  ▀██████████
             ██▄
              ▀████████▄
                      ▀██
             ▄▄▄      ▄██
              ▀████████▀
```

# BSDnas

**A community fork of TrueNAS CORE, kept on a FreeBSD that still gets security fixes.**

iXsystems shipped the last TrueNAS CORE release, 13.3-U1.2, in April 2025 and moved on
to Linux. That final release sits on FreeBSD 13.3, a branch that has since gone out of
support — so a CORE box today runs a base system nobody patches any more.

BSDnas picks the code up from there. The base has been rebased onto **FreeBSD stable/15**,
the tree tracks upstream continuously, and the parts that phoned home to a vendor were
either pointed at our own services or removed.

## What it is

- FreeBSD **stable/15** base with the BSDnas patch set, rebased rather than frozen
- **OpenZFS 2.4.3**, boot environments, boot pool mirrored across several disks
- The familiar web interface and **REST API v2.0**
- Network installation and updates: a machine can be installed and updated end to end
  without touching it
- Built from source, in the open, by the same build system that produces the images

## Repositories

| | |
|---|---|
| [`os`](https://github.com/bsdnas/os) | FreeBSD base with the BSDnas patch set |
| [`middleware`](https://github.com/bsdnas/middleware) | middleware daemon, installer, NAS ports |
| [`webui`](https://github.com/bsdnas/webui) | web interface |
| [`core-build`](https://github.com/bsdnas/core-build) | build system that produces the images |
| [`pkgtools`](https://github.com/bsdnas/pkgtools) | packaging, update and installation tools |

## Status

Early development. Images are development previews: they install, update and serve data,
but they have not seen the years of field use that a storage system deserves. Do not put
data you care about on a build you have not tested yourself.

Website: **[bsdnas.com](https://bsdnas.com)**

## Not affiliated with iXsystems

This project is not affiliated with, endorsed by, or supported by iXsystems, Inc.
TrueNAS and FreeNAS are trademarks of iXsystems, Inc.; they are used here only to
describe where this code comes from. Every component ships with its own license, and
the full text plus a written offer of source is installed on the system itself.
