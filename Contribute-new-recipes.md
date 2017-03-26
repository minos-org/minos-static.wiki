# Upstreams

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

# New package

This page however also discuss how to create new packages for inclusion on [static-get](https://github.com/minos-org/minos-static/) as fast as possible.

Even, when [static-get](https://github.com/minos-org/minos-static/) uses several upstreams, most of its packages come from [bifrost](https://github.com/jelaas/bifrost-build) and therefore it's the preferred platform for new recipes.

On this example, we'll package [fdupes](https://github.com/adrianlopezroche/fdupes), a deduplication program, from scratch. This process involves:

1. Environment initialization
2. Recipe creation
  * Source Retrieval
  * Build | Compilation
3. Package testing
4. Contribution

This guide has been tested on:

* Ubuntu 12.04 / 14.04 / 16.04

## Environment initialization

All minos upstream environments are self hosted, this means they require minimal requirements to bootstrap themselves, usually only `wget`/`git`/`chroot` and won't modify the filesystem besides the directories below `minos-static/`.

```sh
  $ git clone https://github.com/minos-org/minos-static && cd minos-static`
  $ sudo ./bifrost-autobuild init && cd bifrost-build
```

## Recipe

Once the environment has been initialized, it's time to create the new recipe:

```sh
  $ sudo mkdir mini-native-i586/var/lib/build/all/fdupes-1.51-1/
```

Bifrost packages are reproducible and immutable, once a package is defined future modifications require to use a different name, usually it's enough to use the specific upstream version plus the bifrost build. Future fdupes packages could look like these:

* fdupes-1.51-2      #fixing a non critical upstream bug
* fdupes-1.51-3      #enabling an optional feature
* fdupes-1.60-1      #using a new version
* opt-fdupes-1.60-1  #installing in /opt instead of /bin
* musl-fdupes-1.60-1 #linking against musl instead of libc

### Source Retrieval

Minos uses [wget-finder](https://github.com/minos-org/bifrost-build/blob/master/wget-finder) to checksum and retrieve source packages. Although it's common practice to use MD5 (because of its speed and low common denominator), it can also use other algorithms, such as SHA1, SHA256 or SHA512. It's usually a good idea to provide several mirror sites before leaving wget-finder alone since the process of searching and downloading in automatic mode is slower.

```sh
  $ sudo vi mini-native-i586/var/lib/build/all/fdupes-1.51-1/Fetch-source.sh
#!/bin/bash

SRC=fdupes-1.51.tar.gz
DST=/var/spool/src/"${SRC}"
MD5=47d0410c90c9e51e450933ba35a32b62

[ -s "${DST}" ] || ../../wget-finder --checksum "${MD5}" -O "${DST}" http://pkgs.fedoraproject.org/lookaside/pkgs/fdupes/fdupes-1.51.tar.gz/47d0410c90c9e51e450933ba35a32b62/"${SRC}" \
                || ../../wget-finder --checksum "${MD5}" -O "${DST}" http://her.gr.distfiles.macports.org/fdupes/1.51_1/"${SRC}" \
                || ../../wget-finder --checksum "${MD5}" -O "${DST}" http://sources.openelec.tv/mirror/fdupes/"${SRC}" \
                || ../../wget-finder --checksum "${MD5}" -O "${DST}" http://www.mirrorservice.org/sites/distfiles.macports.org/fdupes/1.51_1/"${SRC}" \
                || ../../wget-finder --checksum "${MD5}" -O "${DST}" http://slackware.uk/sbosrcarch/by-md5/c/c/cc90047dea9f1e0a849c3c1a6e8b2d68/"${SRC}" \
                || ../../wget-finder --checksum "${MD5}" -O "${DST}" http://ftp.twaren.net/FreeBSD/ports/distfiles/"${SRC}" \
                || ../../wget-finder --checksum "${MD5}" -O "${DST}" http://sources.libreelec.tv/mirror/fdupes/"${SRC}" \
                || ../../wget-finder --checksum "${MD5}" -O "${DST}" https://ftp.heanet.ie/mirrors/ftp.openbsd.org/distfiles/"${SRC}" \
                || ../../wget-finder -O "${DST}" "${SRC}:${MD5}"

```

### Build

Once the Fetch-source.sh script has been defined, it's time to define the build process. Creating static binaries is not an exact science, some packages require more work than others, fortunately there are plenty of examples on https://github.com/minos-org/bifrost-build

On this example, it's enough to modify the upstream Makefile to add `-static` and define the installation path.

```sh
  $ sudo vi mini-native-i586/var/lib/build/all/fdupes-1.51-1/Build.sh
#!/bin/bash

SRCVER=fdupes-1.51
PKG="${SRCVER}"-1 # with build version

PKGDIR="${PKGDIR:-/var/lib/build/all/$PKG}"
SRC=/var/spool/src/"${SRCVER}".tar.gz
BUILDDIR=/var/tmp/src/"${SRCVER}"
DST=/var/tmp/install/"${PKG}"

#########
# Simple inplace edit with sed.
# Usage: sedit 's/find/replace/g' Filename
sedit() {
    sed "${1}" "${2}" > /tmp/sedit."${$}"
    cp /tmp/sedit."${$}" "${2}"
    rm /tmp/sedit."${$}"
}

#########
# Fetch sources
./Fetch-source.sh || exit 1
pkg_uninstall # Uninstall any dependencies used by Fetch-source.sh

#########
# Install dependencies:
#pkg_install pkg-version-build || exit 2
pkg_install  file-5.04-1 || exit 2

#########
# Unpack sources into dir under /var/tmp/src
cd "$(dirname "${BUILDDIR}")"; tar xf "${SRC}"

#########
# Patch
cd "${SRCVER}"
sedit "s:= /usr/local:= ${DST}:g" Makefile || exit 2
sedit 's:-Wall -O -g:-Wall -O -g -static:g' Makefile || exit 2
# patch -p1 < $PKGDIR/mypatch.pat

#########
# Configure
#B-configure-2 --prefix=/ --mandir="/" || exit 1

#########
# Compile
make || exit 1

#########
# Install into dir under /var/tmp/install
rm -rf "${DST}"
make install || exit 1

#########
# Check result
cd "${DST}"
[ -f bin/fdupes ]   || exit 1
(file bin/fdupes | grep "statically linked" >/dev/null 2>&1) || exit 1

#########
# Clean up
cd "${DST}"
[ -d bin ] && strip bin/fdupes
rm -rf man/

#########
# Make package
cd "${DST}"
tar czf /var/spool/pkg/"${PKG}".tar.gz .

#########
# Cleanup after a success
cd /var/lib/build
[ "${DEVEL}" ] || rm -rf "${DST}"
[ "${DEVEL}" ] || rm -rf "${BUILDDIR}"
pkg_uninstall
exit 0
```

It's mandatory to enable execution permissions on the build scripts.

```sh
  $ sudo chmod +x  mini-native-i586/var/lib/build/all/fdupes-1.51-1/*.sh
```

At this point, the build can be tested, the `chroot-i586-build.sh` script will retrieve and build any defined dependency so it could take a while the first time, later invocations will be faster since the system will cache and reuse components.

```sh
  $ sudo ./chroot-i586-build.sh fdupes-1.51-1
```

## Package testing

Once the package builds correctly, it's a good idea to decompress and test it to ensure it works as expected.

```sh
  $ cp mini-native-i586/var/spool/pkg/fdupes-1.51-1.tar.gz /tmp
  $ tar zxvf /tmp/fdupes-1.51-1.tar.gz
  $ ./bin/fdupes -h
```

## Contribution

Finally if you want to contribute your package to other [static-get](https://github.com/minos-org/minos-static) users, you can open an pull request against [bifrost-build](https://github.com/minos-org/bifrost-build)

```sh
$ sudo chown -R "${USER}":"${USER}" minos-bifrost && cd minos-bifrost
$ vi .git/config
    #use the url of your own fork
    url = https://github.com/your-username/bifrost-build.git
$ git add minos-bifrost/all/fdupes-1.51-1/
$ git commit -m "add fdupes-1.51-1"
$ git push
#open a browser and go to https://github.com/your-username/bifrost-build
#click the 'Pull Request' button.
```

* https://help.github.com/articles/creating-a-pull-request-from-a-fork/

Happy :package:ing!