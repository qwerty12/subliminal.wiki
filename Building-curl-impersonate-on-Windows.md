(Note: this was originally a copy of my comment [here](https://github.com/lwthiker/curl-impersonate/issues/37#issuecomment-1098278748). Hopefully it won't be needed soon!)

Hi,

Thanks for this, and for the recent switch to an autotools-based system. I managed to build the Firefox variant of this (curl-impersonate-ff.exe and libcurl-impersonate-ff-4.dll) on 64-bit Windows 11 with MSYS 2. The way I did it has some problems, though:

* ~~not at all suited for automation~~ somewhat true currently

* for the life of me, I could not build NSS statically, so this relies on a bunch of DLLs in the same folder

    * NSS being ancient doesn't help; I bet BoringSSL is more amenable to this.

* relies on MSYS-provided libraries, and NSS to be built with its packaging

~~I wonder if it would be easier to build everything with MSVC/VS. I might try at some point, but~~ I doubt I'll be successful. In any case, I hope this helps someone while waiting for something better to come along.

#### Preparation:

1. Install [MSYS2](https://www.msys2.org/) and follow all of its instructions right to the very end to update it and install a toolchain

2. Run `pacman -S mingw-w64-x86_64-nghttp2 mingw-w64-x86_64-brotli` to get those libraries installed. They're up to date.

3. Run MSYS MinGW x64

#### Building NSPR & NSS

NSS has a GYP-based build system, and also one based on Makefiles. The former is useless in MSYS2 because it sees Windows and absolutely insists MSVC is used. The MSYS2 team, after a ton of patching, managed to get the latter to work. Replicating their work in the curl-impersonate Makefiles is possible, but it's honestly easier to just use their setup in the first place.

I couldn't build NSS statically with the Makefiles, in spite of that patching. Undefined symbols and after linking with the library that provided them, other things became defined twice...

MSYS2 packages NSS version 3.73. This project currently uses 3.75. While it would be prudent to stick with the same version for consistency's sake, Firefox on my system uses the latest NSS version, 3.80, so I went with that.

1. Download [MINGW-packages-master.tar.gz](https://github.com/msys2/MINGW-packages/archive/refs/heads/master.tar.gz) and extract the `mingw-w64-nspr` and `mingw-w64-nss` folders from it into `C:\msys64\home\%USERNAME%`

2. As the MSYS2-packaged version of NSPR is currently the latest version, in your MSYS MinGW x64 session, run `pacman -S mingw-w64-x86_64-nspr mingw-w64-x86_64-autotools`

<details><summary>These steps are not currently needed because MSYS2 currently packages the latest NSPR</summary>
2. In your MSYS MinGW x64 session, `cd ~/mingw-w64-nspr`

3. Run `sed -i 's/pkgver=.*$/pkgver=4.33/' PKGBUILD` to change the NSPR version to 4.33 (which is the latest version at the time of writing this)

4. Run `updpkgsums` to have the checksum in the PKGBUILD match the new version's

5. Run `makepkg -si --noconfirm` which will install NSPR's build dependencies and then NSPR itself at the end.
</details>

6. `cd ~/mingw-w64-nss`

7. `sed -i -e 's/pkgver=.*$/pkgver=3.80/' -e 's/_nsprver=.*$/_nsprver=4.34/' PKGBUILD` # Update these as necessary

9. `updpkgsums && makepkg -si --noconfirm`

### Building curl-impersonate (Firefox)

1. `cd ~` and `git clone https://github.com/lwthiker/curl-impersonate.git` # Either `pacman -S git` or clone it outside of MSYS2 into C:\msys64\home\%USERNAME%

2. Because we're not building statically and using MSYS2-provided libraries, some changes need to be made:

##### Makefile.in:

* Make `firefox_libs` an empty variable to avoid Brotli etc. being built

* In `firefox-build: $(CURL_VERSION)/.firefox ## Build the Firefox version of curl-impersonate`, optionally add `-j4` after the `make` command to speed up building cURL a bit

* Optionally, in the `$(CURL_VERSION)/.patched-ff: $(srcdir)/firefox/patches/curl-*.patch` section, add `sed -i 's/AC_CHECK_HEADER(pthread.h/AC_CHECK_HEADER(akoapowwqpk12010d.h/' configure.ac` after `for p in $^; do patch -p1 < $$p; done`. This will keep cURL's multithreaded resolver enabled, but have it use the Windows threading APIs directly. 

* In the `$(CURL_VERSION)/.firefox: $(firefox_libs) $(CURL_VERSION).tar.xz $(CURL_VERSION)/.patched-ff` section, change the following:

`--with-nghttp2=`, `--with-brotli=` and `--with-nss=` should all be equalling `${MINGW_PREFIX}` and not `$(*_install_dir)` so the MSYS2-provided libraries are used

* Add this above `USE_CURL_SSLKEYLOGFILE=true \`:

```
				--with-default-ssl-backend=nss \
				--without-openssl \
				--without-zstd \
				--with-winidn \
				--with-ldap-lib=wldap32 \
				--without-libpsl \
```

(Stops CURL's `configure` if NSS can't be found. Zstandard is left out because it adds an extra DLL requirement, and Firefox doesn't even request Zstd-compressed contents from servers. The rest cuts down on the amount of DLLs needed/gets cURL to use functions provided by Windows)

* Replace the `CFLAGS` line with this:

```
				CFLAGS="-march=x86-64 -mtune=generic -O2 -pipe" \
				CPPFLAGS="-D__USE_MINGW_ANSI_STDIO=1" \
				CXXFLAGS="-march=x86-64 -mtune=generic -O2 -pipe" \
				LDFLAGS="-pipe"
```

This enables optimisations. The values are taken from MSYS2's /etc/makepkg.conf.

##### firefox/patches/curl-impersonate.patch:

* Find the `diff --git a/configure.ac b/configure.ac` section and yank out the changes pertaining to Brotli and static linking

* Find the `diff --git a/m4/curl-nss.m4 b/m4/curl-nss.m4` section and:

    * take out the section that changes the `addlib` variable for static linking and the "# curl-impersonate: Link NSS statically" block

    * change `AC_CHECK_LIB(nss_static, SSL_VersionRangeSet,` to `AC_CHECK_LIB(ssl3, SSL_VersionRangeSet,`

    * Remove the section that changes the `CFLAGS` etc. variables to `AC_MSG_ERROR([Failed linking NSS statically])`

<details><summary>diff with the above changes to curl-impersonate</summary>

```diff --git a/Makefile.in b/Makefile.in
index 6e6d956..bf6e853 100644
--- a/Makefile.in
+++ b/Makefile.in
@@ -28,7 +28,7 @@ nghttp2_install_dir := $(abspath $(NGHTTP2_VERSION)/installed)
 nghttp2_static_libs := $(nghttp2_install_dir)/lib/libnghttp2.a
 
 # Dependencies needed to compile the Firefox version
-firefox_libs := $(brotli_static_libs) $(nss_static_libs) $(nghttp2_static_libs)
+firefox_libs := 
 # Dependencies needed to compile the Chrome version
 chrome_libs := $(brotli_static_libs) $(boringssl_static_libs) $(nghttp2_static_libs)
 
@@ -47,7 +47,7 @@ help: ## Show this help message
 firefox-build: $(CURL_VERSION)/.firefox ## Build the Firefox version of curl-impersonate
 	cd $(CURL_VERSION)
 	# Don't pass this Makefile's MAKEFLAGS
-	$(MAKE) MAKEFLAGS=
+	$(MAKE) -j7 MAKEFLAGS=
 .PHONY: firefox-build
 
 firefox-checkbuild: ## Run basic checks on the built binary
@@ -225,6 +225,7 @@ $(CURL_VERSION)/.patched-ff: $(srcdir)/firefox/patches/curl-*.patch
 	tar -xf $(CURL_VERSION).tar.xz
 	cd $(CURL_VERSION)
 	for p in $^; do patch -p1 < $$p; done
+	sed -i 's/AC_CHECK_HEADER(pthread.h/AC_CHECK_HEADER(akoapowwqpk12010d.h/' configure.ac
 	# Re-generate the configure script
 	autoreconf -fi
 	touch .patched-ff
@@ -246,11 +247,20 @@ $(CURL_VERSION)/.firefox: $(firefox_libs) $(CURL_VERSION).tar.xz $(CURL_VERSION)
 	cd $(CURL_VERSION)
 	./configure @curl_configure_options@ \
 				--prefix=@prefix@ \
-				--with-nghttp2=$(nghttp2_install_dir) \
-				--with-brotli=$(brotli_install_dir) \
-				--with-nss=$(nss_install_dir) \
+				--with-nghttp2=${MINGW_PREFIX} \
+				--with-brotli=${MINGW_PREFIX} \
+				--with-nss=${MINGW_PREFIX} \
+				--with-default-ssl-backend=nss \
+				--without-openssl \
+				--without-zstd \
+				--with-winidn \
+				--with-ldap-lib=wldap32 \
+				--without-libpsl \
 				USE_CURL_SSLKEYLOGFILE=true \
-				CFLAGS="-I$(nss_install_dir)/../public/nss -I$(nss_install_dir)/include/nspr"
+				CFLAGS="-march=x86-64 -mtune=generic -O2 -pipe" \
+				CPPFLAGS="-D__USE_MINGW_ANSI_STDIO=1" \
+				CXXFLAGS="-march=x86-64 -mtune=generic -O2 -pipe" \
+				LDFLAGS="-pipe"
 	# Remove possible leftovers from a previous compilation
 	$(MAKE) clean MAKEFLAGS=
 	touch .firefox
diff --git a/firefox/patches/curl-impersonate.patch b/firefox/patches/curl-impersonate.patch
index 3ccaa71..45882bc 100644
--- a/firefox/patches/curl-impersonate.patch
+++ b/firefox/patches/curl-impersonate.patch
@@ -22,48 +22,6 @@ diff --git a/configure.ac b/configure.ac
 index 63e320236..40f67f137 100644
 --- a/configure.ac
 +++ b/configure.ac
-@@ -1331,7 +1331,8 @@ if test X"$OPT_BROTLI" != Xno; then
- 
-   dnl if given with a prefix, we set -L and -I based on that
-   if test -n "$PREFIX_BROTLI"; then
--    LIB_BROTLI="-lbrotlidec"
-+    # curl-impersonate: Use static libbrotli
-+    LIB_BROTLI="-lbrotlidec-static -lbrotlicommon-static"
-     LD_BROTLI=-L${PREFIX_BROTLI}/lib$libsuff
-     CPP_BROTLI=-I${PREFIX_BROTLI}/include
-     DIR_BROTLI=${PREFIX_BROTLI}/lib$libsuff
-@@ -1341,7 +1342,11 @@ if test X"$OPT_BROTLI" != Xno; then
-   CPPFLAGS="$CPPFLAGS $CPP_BROTLI"
-   LIBS="$LIB_BROTLI $LIBS"
- 
--  AC_CHECK_LIB(brotlidec, BrotliDecoderDecompress)
-+  AC_CHECK_LIB(brotlidec, BrotliDecoderDecompress,
-+    # curl-impersonate: Define 'action-if-found' explicitly to prevent
-+    # -lbrotlidec from being added to LIBS (already added before)
-+    AC_DEFINE(HAVE_LIBBROTLI, 1, [Define to 1 if libbrotli exists])
-+  )
- 
-   AC_CHECK_HEADERS(brotli/decode.h,
-     curl_brotli_msg="enabled (libbrotlidec)"
-@@ -2573,15 +2578,15 @@ if test X"$want_nghttp2" != Xno; then
- 
-   if test "$PKGCONFIG" != "no" ; then
-     LIB_H2=`CURL_EXPORT_PCDIR([$want_nghttp2_path])
--      $PKGCONFIG --libs-only-l libnghttp2`
-+      $PKGCONFIG --static --libs-only-l libnghttp2`
-     AC_MSG_NOTICE([-l is $LIB_H2])
- 
-     CPP_H2=`CURL_EXPORT_PCDIR([$want_nghttp2_path]) dnl
--      $PKGCONFIG --cflags-only-I libnghttp2`
-+      $PKGCONFIG --static --cflags-only-I libnghttp2`
-     AC_MSG_NOTICE([-I is $CPP_H2])
- 
-     LD_H2=`CURL_EXPORT_PCDIR([$want_nghttp2_path])
--      $PKGCONFIG --libs-only-L libnghttp2`
-+      $PKGCONFIG --static --libs-only-L libnghttp2`
-     AC_MSG_NOTICE([-L is $LD_H2])
- 
-     LDFLAGS="$LDFLAGS $LD_H2"
 @@ -4255,8 +4260,8 @@ AC_CONFIG_FILES([Makefile \
             tests/unit/Makefile \
             packages/Makefile \
@@ -1249,135 +1207,15 @@ diff --git a/m4/curl-nss.m4 b/m4/curl-nss.m4
 index 397ba71b1..d2a8fc1f2 100644
 --- a/m4/curl-nss.m4
 +++ b/m4/curl-nss.m4
-@@ -74,7 +74,107 @@ if test "x$OPT_NSS" != xno; then
-       # Without pkg-config, we'll kludge in some defaults
-       AC_MSG_WARN([Using hard-wired libraries and compilation flags for NSS.])
-       addld="-L$OPT_NSS/lib"
--      addlib="-lssl3 -lsmime3 -lnss3 -lplds4 -lplc4 -lnspr4"
-+
-+      # curl-impersonate: Link NSS statically.
-+      # NSS is poorly documented in this regard and a lot of trial and error
-+      # was made to come up with the correct list of linking flags. The
-+      # libraries have circular dependencies which makes their order extremely
-+      # difficult to find out.
-+
-+      # Some references:
-+      # https://github.com/mozilla/application-services/blob/b2690fd2e4cc3e8e10b6868ab0de8b79c89d3a93/components/support/rc_crypto/nss/nss_build_common/src/lib.rs#L94
-+      # and
-+      # https://hg.mozilla.org/mozilla-central/file/tip/security/nss/lib/freebl/freebl.gyp
-+
-+      # On Linux we can use special linker flags to force static linking
-+      # (-l:libplc4.a etc.), otherwise the linker will prefer to use
-+      # libplc4.so. On other systems the dynamic libraries would have to be
-+      # removed manually from the NSS directory before building curl.
-+      case $host_os in
-+        linux*)
-+          addlib="-lssl -lnss_static -lpk11wrap_static -lcertdb -lcerthi -lnsspki -lnssdev -lsoftokn_static -lfreebl_static -lnssutil -lnssb -lcryptohi -l:libplc4.a -l:libplds4.a -l:libnspr4.a -lsqlite"
-+          ;;
-+        darwin*)
-+          addlib="-lssl -lnss_static -lpk11wrap_static -lcertdb -lcerthi -lnsspki -lnssdev -lsoftokn_static -lfreebl_static -lnssutil -lnssb -lcryptohi -lplc4 -lplds4 -lnspr4"
-+          ;;
-+        *)
-+          addlib="-lssl -lnss_static -lpk11wrap_static -lcertdb -lcerthi -lnsspki -lnssdev -lsoftokn_static -lfreebl_static -lnssutil -lnssb -lcryptohi -lplc4 -lplds4 -lnspr4 -lsqlite"
-+          ;;
-+      esac
-+
-+      case $host_cpu in
-+        arm)
-+          addlib="$addlib -larmv8_c_lib"
-+          ;;
-+        aarch64)
-+          addlib="$addlib -larmv8_c_lib -lgcm-aes-aarch64_c_lib"
-+          ;;
-+        x86)
-+          addlib="$addlib -lgcm-aes-x86_c_lib"
-+          ;;
-+        x86_64)
-+          addlib="$addlib -lgcm-aes-x86_c_lib -lhw-acc-crypto-avx -lhw-acc-crypto-avx2 -lsha-x86_c_lib"
-+          case $host_os in
-+            linux*)
-+              addlib="$addlib -lintel-gcm-wrap_c_lib -lintel-gcm-s_lib"
-+              ;;
-+          esac
-+          ;;
-+      esac
-+
-+      # curl-impersonate:
-+      # On Linux these linker flags are necessary to resolve
-+      # the symbol mess and circular dependencies of NSS .a libraries
-+      # to make the AC_CHECK_LIB test below pass.
-+      case $host_os in
-+        linux*)
-+          addlib="-Wl,--start-group $addlib -Wl,--end-group"
-+          ;;
-+      esac
-+
-+      # External dependencies for nss
-+      case $host_os in
-+        linux*)
-+          addlib="$addlib -pthread -ldl"
-+          ;;
-+        darwin*)
-+          addlib="$addlib -lsqlite3"
-+          ;;
-+      esac
-+
-+      # Attempt to locate libnssckbi.
-+      # This library file contains the trusted certificates and nss loads it
-+      # at runtime using dlopen. If it's not in a path findable by dlopen
-+      # we have to add that path explicitly using -rpath so it may find it.
-+      # On Ubuntu and Mac M1 it is in a non-standard location.
-+      AC_MSG_CHECKING([if libnssckbi is in a non-standard location])
-+      case $host_os in
-+        linux*)
-+          search_paths="/usr/lib/$host /usr/lib/$host/nss"
-+          search_paths="$search_paths /usr/lib/$host_cpu-$host_os"
-+          search_paths="$search_paths /usr/lib/$host_cpu-$host_os/nss"
-+          search_ext="so"
-+          ;;
-+        darwin*)
-+          search_paths="/opt/homebrew/lib"
-+          search_ext="dylib"
-+          ;;
-+      esac
-+
-+      found="no"
-+      for path in $search_paths; do
-+        if test -f "$path/libnssckbi.$search_ext"; then
-+          AC_MSG_RESULT([$path])
-+          addld="$addld -Wl,-rpath,$path"
-+          found="yes"
-+          break
-+        fi
-+      done
-+
-+      if test "$found" = "no"; then
-+        AC_MSG_RESULT([no])
-+      fi
-+
-       addcflags="-I$OPT_NSS/include"
-       version="unknown"
-       nssprefix=$OPT_NSS
 @@ -91,7 +191,7 @@ if test "x$OPT_NSS" != xno; then
      fi
  
      dnl The function SSL_VersionRangeSet() is needed to enable TLS > 1.0
 -    AC_CHECK_LIB(nss3, SSL_VersionRangeSet,
-+    AC_CHECK_LIB(nss_static, SSL_VersionRangeSet,
++    AC_CHECK_LIB(ssl3, SSL_VersionRangeSet,
       [
       AC_DEFINE(USE_NSS, 1, [if NSS is enabled])
       AC_SUBST(USE_NSS, [1])
-@@ -101,9 +201,7 @@ if test "x$OPT_NSS" != xno; then
-      test nss != "$DEFAULT_SSL_BACKEND" || VALID_DEFAULT_SSL_BACKEND=yes
-      ],
-      [
--       LDFLAGS="$CLEANLDFLAGS"
--       LIBS="$CLEANLIBS"
--       CPPFLAGS="$CLEANCPPFLAGS"
-+       AC_MSG_ERROR([Failed linking NSS statically])
-      ])
- 
-     if test "x$USE_NSS" = "xyes"; then
 diff --git a/src/Makefile.am b/src/Makefile.am
 index c8abc93b1..fcecb10d0 100644
 --- a/src/Makefile.am

```
</details>

3. Follow [INSTALL.md](https://github.com/lwthiker/curl-impersonate/blob/main/INSTALL.md#ubuntu) from "Generate the configure script:" onwards.

    I didn't run `make firefox-install`, but this instead:

4. To "install" cURL (i.e. enabling it to be ran outside of MSYS2), I did the following:

```
cd curl-7.81.0 # pwd == ~/curl-impersonate/build
mkdir "$HOME/ci"
make install DESTDIR="$HOME/ci"
cd "$HOME/ci/mingw64/bin/"
rm curl-impersonate-ff-config
for i in freebl3.dll libbrotlicommon.dll libbrotlidec.dll libnghttp2-14.dll libnspr4.dll libplc4.dll libplds4.dll libsqlite3-0.dll nss3.dll nssckbi.dll nssutil3.dll softokn3.dll ssl3.dll zlib1.dll; do cp "/mingw64/bin/$i" .; done
```

You might want to copy the curl_ff* scripts from curl-impersonate\firefox too.

I also had to unset the SSL_CERT_FILE environment variable in my case (without nss-pem, cURL/NSS will crash with it set). Oh, and I think NSS tries to look for additional certificates in C:\etc\pkg\nssdb...

### Building nss-pem (optional)

This will allow cURL to load additional certificates from its pem bundle.

1. `pacman -S mingw-w64-x86_64-cmake mingw-w64-x86_64-ninja`

2. `cd ~ && wget https://github.com/kdudka/nss-pem/releases/download/nss-pem-1.0.8/nss-pem-1.0.8.tar.xz`

<details><summary>3. Save this patch as "~/nss-pem-build-fixes.patch":</summary>

```diff
diff -Naurp nss-pem-1.0.8.orig/src/prsa.c nss-pem-1.0.8/src/prsa.c
--- nss-pem-1.0.8.orig/src/prsa.c	2021-08-17 08:51:32.000000000 +0100
+++ nss-pem-1.0.8/src/prsa.c	2022-04-16 18:23:55.763280900 +0100
@@ -48,6 +48,9 @@
 #include <secdert.h>
 #include <secoid.h>
 
+SEC_ASN1_MKSUB(SEC_AnyTemplate)
+SEC_ASN1_MKSUB(SECOID_AlgorithmIDTemplate)
+
 #define SSL3_SHAMD5_HASH_SIZE  36       /* LEN_MD5 (16) + LEN_SHA1 (20) */
 
 #ifdef HAVE_LOWKEYTI_H
diff -Naurp nss-pem-1.0.8.orig/src/ptoken.c nss-pem-1.0.8/src/ptoken.c
--- nss-pem-1.0.8.orig/src/ptoken.c	2021-08-17 08:51:32.000000000 +0100
+++ nss-pem-1.0.8/src/ptoken.c	2022-04-16 18:41:44.944957400 +0100
@@ -236,6 +236,9 @@ pem_mdToken_GetLoginRequired
     label = pem_mdToken_GetLabel(mdToken, fwToken, mdInstance, fwInstance,
                              &pError);
 
+    if (slotID <= 0 || slotID - 1 > NUM_SLOTS)
+        return CK_FALSE;
+
     plog("pem_mdToken_GetLoginRequired %s: %d\n", label,
          token_needsLogin[slotID - 1]);
 
```
</details>

4. `tar xf nss-pem-1.0.8.tar.xz`

5. `cd nss-pem-1.0.8`

6. `cp ~/mingw-w64-nss/src/build-x86_64/dist/private/nss/{blapi,cmac,alghmac}.h ~/mingw-w64-nss/src/build-x86_64/dist/public/nss/nssck.api "$(cygpath $(nss-config --includedir))"`

7. `patch -Np1 -i "$HOME/nss-pem-build-fixes.patch"`

9. `mkdir build && cd build`

10. `cmake ../src -DCMAKE_BUILD_TYPE=Release`

11. `ninja`

12. `cp -f libnsspem.dll "$HOME/ci/mingw64/bin/nsspem.dll"`