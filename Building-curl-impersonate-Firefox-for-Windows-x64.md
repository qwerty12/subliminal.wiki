(Note: this was originally a copy of my comment [here](https://github.com/lwthiker/curl-impersonate/issues/37#issuecomment-1098278748). Hopefully it won't be needed soon!)

Hi,

Thanks for this, and for the recent switch to an autotools-based system. I managed to build the Firefox variant of this (curl-impersonate-ff.exe and libcurl-impersonate-ff-4.dll) on 64-bit Windows 11 with MSYS 2. The way I did it has some problems, though:

* ~~not at all suited for automation~~ somewhat true currently

* for the life of me, I could not build NSS statically, so this relies on a bunch of DLLs in the same folder

    * NSS being ancient doesn't help; I bet BoringSSL is more amenable to this.

* relies on MSYS-provided libraries, and NSS to be built with its packaging

~~I wonder if it would be easier to build everything with MSVC/VS. I might try at some point, but~~ I doubt I'll be successful. In any case, I hope this helps someone while waiting for something better to come along.

#### Preparation:

1. Install [MSYS2](https://www.msys2.org/).

2. In the MSYS2 MSYS session, run `pacman -Syu --noconfirm` and let MSYS2 be closed

3. Run MSYS2 MSYS from the start menu and run `pacman -Su --noconfirm`

4. Close the MSYS2 console and run MSYS2 MinGW x64 from the start menu

5. `pacman -S --needed base-devel mingw-w64-x86_64-toolchain mingw-w64-x86_64-autotools git mingw-w64-x86_64-brotli mingw-w64-x86_64-nghttp2 --ignore mingw-w64-x86_64-gcc-ada,mingw-w64-x86_64-gcc-fortran,mingw-w64-x86_64-gcc-libgfortran,mingw-w64-x86_64-gcc-objc,mingw-w64-x86_64-gdb-multiarch`

Let the packages be excluded (unless you need them) and just press Enter when asked to select packages

#### Building NSPR & NSS

NSS has a GYP-based build system, and also one based on Makefiles. GYP is useless in MSYS2 because it sees Windows and absolutely insists MSVC is used. The MSYS2 team, after a ton of patching, managed to get the latter to work. Replicating their work in the curl-impersonate Makefiles is possible, but it's easier to just use their setup in the first place. I couldn't build NSS statically with the Makefiles, in spite of that patching. Undefined symbols and after linking with the library that provided them, other things became defined twice...

As of this writing, MSYS2 packages NSS version 3.81. This project currently uses 3.77. While it would be prudent to stick with the same version for consistency's sake, Firefox on my system uses the latest NSS version, 3.81, so I went with that. It's rare MSYS2 has the latest NSPR/NSS packaged so we'll just unconditionally build it from source. If you don't really care about the version, run `pacman -S --needed mingw-w64-x86_64-nss` and move onto the next section.

1. In your MSYS MinGW x64 session, run `curl -L https://github.com/msys2/MINGW-packages/archive/refs/heads/master.tar.gz | tar -xz -C "$HOME" MINGW-packages-master/mingw-w64-nspr/ MINGW-packages-master/mingw-w64-nss/`

2. `cd ~/MINGW-packages-master/mingw-w64-nspr`

3. `sed -i -e 's/pkgver=.*$/pkgver=4.34.1/' -e 's/pkgrel=.*$/pkgrel=1/' PKGBUILD` to update the NSPR version (see https://ftp.mozilla.org/pub/nspr/releases/ for the latest version)

4. `updpkgsums && makepkg -si --noconfirm` to update the PKGBUILD's checksums on account of the new version and to build NSPR's dependencies and NSPR itself

5. `cd ~/MINGW-packages-master/mingw-w64-nss`

6. `sed -i -e 's/pkgver=.*$/pkgver=3.82/' -e 's/_nsprver=.*$/_nsprver=4.34.1/' -e 's/pkgrel=.*$/pkgrel=1/' PKGBUILD` (`pkgver` should be the latest version from https://ftp.mozilla.org/pub/security/nss/releases/ and `nsprver` should match the `pkgver` you used in step 3)

7. `updpkgsums && makepkg -si --noconfirm`

### Building curl-impersonate (Firefox)

1. `cd ~ && git clone https://github.com/lwthiker/curl-impersonate.git && cd curl-impersonate`

2. `curl -L https://raw.githubusercontent.com/qwerty12/subliminal/develop/misc_/curl-impersonate-firefox-windows.patch | patch -p1`

<details><summary>Because we're not building statically and are using MSYS2-provided libraries, some changes need to be made. This patch does the following:</summary>

* Stops Brotli, NSS and Nghttp2 from being built and used because we are using the shared MSYS2 versions

* Patches cURL to avoid a dependency on libwinpthread but still keep its multithreaded DNS resolver enabled by having it use the threading WinAPIs directly

* Removes a runtime dependency on libzstd, libidn, libpsl and openldap

* Builds cURL with MSYS2's standard package optimisations (as per /etc/makepkg.conf)

* Points cURL to the right library containing NSS' `SSL_VersionRangeSet`

</details>

3. Follow [INSTALL.md](https://github.com/lwthiker/curl-impersonate/blob/main/INSTALL.md#ubuntu) from "Configure and compile:" onwards. I didn't run `make firefox-install`, but this instead:

4. To "install" cURL (i.e. enabling it to be ran outside of MSYS2), run the following:

```
cd ~/curl-impersonate/build/curl-7.84.0
mkdir "$HOME/ci-dist"
make install DESTDIR="$HOME/ci-dist"
cd "$HOME/ci-dist/mingw64/bin/"
rm curl-impersonate-ff-config
cp /mingw64/bin/{freebl3,libbrotlicommon,libbrotlidec,libnghttp2-14,libnspr4,libplc4,libplds4,libsqlite3-0,nss3,nssckbi,nssutil3,softokn3,ssl3,zlib1}.dll .
cp ~/curl-impersonate/firefox/curl_ff* .
```

I also had to unset the `SSL_CERT_FILE` environment variable in my case (without nss-pem, cURL/NSS will crash with it set). Oh, and NSS tries to look for additional certificates in C:\etc\pkg\nssdb...

### Building nss-pem (optional)

This will allow cURL to load additional certificates from its [pem bundle](https://curl.se/docs/caextract.html). Building this means you don't need to rebuild NSS every time a cert expires.

1. `pacman -S --needed mingw-w64-x86_64-cmake mingw-w64-x86_64-ninja`

2. `cd ~ && wget https://github.com/kdudka/nss-pem/releases/download/nss-pem-1.0.8/nss-pem-1.0.8.tar.xz && tar xf nss-pem-1.0.8.tar.xz && cd nss-pem-1.0.8`

3. `cp ~/MINGW-packages-master/mingw-w64-nss/src/build-MINGW64/dist/private/nss/{blapi,cmac,alghmac}.h ~/MINGW-packages-master/mingw-w64-nss/src/build-MINGW64/dist/public/nss/nssck.api "$(cygpath $(nss-config --includedir))"`

4. `curl -L https://raw.githubusercontent.com/qwerty12/subliminal/develop/misc_/nss-pem-build-fixes.patch | patch -p1`

5. `mkdir build && cd build`

6. `cmake ../src -DCMAKE_BUILD_TYPE=Release -GNinja && cmake --build .`

7. `install -s libnsspem.dll "$HOME/ci-dist/mingw64/bin/nsspem.dll"`