[static-get](https://github.com/minos-org/minos-static) builds on top of several amazing projects, as such, it's desirable to report to them when appropriated or to its minos deltas when in doubt.

* bifrost-autobuild
  * https://github.com/jelaas/bifrost-build
  * https://github.com/minos-org/bifrost-build/ (if upstream doesn't reply)
* morpheus-autobuild
  * http://git.2f30.org/ports/
  * https://github.com/minos-org/morpheus-ports-delta (if upstream doesn't reply)
* rlsd2-autobuild
  * https://github.com/dimkr/rlsd2
  * https://github.com/minos-org/rlsd2-delta (if upstream doesn't reply)

---

This page, however will also discuss how to create new packages for inclusion on [static-get](https://github.com/minos-org/minos-static/) as fast as possible.

Even, when [static-get](https://github.com/minos-org/minos-static/) uses several upstreams, most of its packages come from [bifrost](https://github.com/jelaas/bifrost-build) and therefore it's the preferred platform for new packages.

On this example, we'll package [fdupes](https://github.com/adrianlopezroche/fdupes), a deduplication program, from scratch. This process involves:

1. Environment initialization
2. Recipe creation
   2.1 Source fetching