<!-- markdown-toc start - Don't edit this section. Run M-x markdown-toc-refresh-toc -->
**Table of Contents**

- [Let people know of a pending release](#let-people-knowof-a-pending-release)
- [Set version](#set-version)
- [Test](#test)
- [Build tarball](#build-tarball)
- [Update News](#update-news)
- [Build](#build)
- [Make Doxygen documentation](#make-doxygen-documentation)
- [Update release](#update-release)

<!-- markdown-toc end -->
# Let people know of a pending release

For example mailto:libcdio-devel@gnu.org;

No major changes before release, please.

# Set version

go over `configure.ac` and bump version if necessary

```
  export RELEASE_NUM=2.0.2  # what it says in configure.ac
  export PARANOIA_VERSION_STR=10.2 # what it says in configure.ac
  export LIBCDIO_PARANOIA_VERSION=${PARANOIA_VERSION_STR}+${RELEASE_NUM}
```

Then:

```
 $ git commit -m"Get ready for release $LIBCDIO_PARANOIA_VERSION" .
```

# Test

```
 $ make check
```

Check CircleCI.

Test on Windows

Test on lots of platforms; sourceforge compile farm, for example.

# Build tarball

```
 $ make distcheck
```

should work.

# Update News

Go over Changelog and add NEWS. Update date of release.

# Build

```
 $ bash ./autogen.sh && make && make check
```


# Make Doxygen documentation

```
 $ (cd doc/doxygen && ./run_doxygen)
```

Remove any errors.

# Update release

## On github

https://github.com/rocky/libcdio-paranoia/releases

```
 $ git pull --tags
```


### Check github release

```
 $ pushd /tmp/
 $ wget https://github.com/rocky/libcdio-paranoia/releases/download/release-${PARANOIA_VERSION_STR}%2B${RELEASE_NUM}/libcdio-paranoia-${LIBCDIO_PARANOIA_VERSION}.tar.bz2
 $ tar -xpf libcdio-paranoia-${LIBCDIO_PARANOIA_VERSION}.tar.bz2
 $ cd libcdio-paranoia-${LIBCDIO_PARANOIA_VERSION}
 $ ./configure && make && make check
 $ popd
```

## For savannah

- Make sure sources are current and checked in:
    git pull

- Get onto ftp.gnu.org. I use my perl program in ../
   ./gnu-ftp-upload libcdio-paranoia ${LIBCDIO_PARANOIA_VERSION} libcdio

   Also gnupload from the automake distribution.
   /src/external-vcs/gnulib/build-aux/gnupload --to ftp.gnu.org:libcdio libcdio-paranoia-${LIBCDIO_PARANOIA_VERSION}.tar.gz  (Use "is" password)

- copy doxygen html to web pages:
  cd ... (in savannah) libcdio-www/doxygen/libcdio-paranoia
  rm *.html
  cp /src/external-vcs/github/rocky/libcdio-paranoia/doc/doxygen/html/*.html .

  export CVS_RSH=ssh
  eval `ssh-agent -c`
  ssh-add *appropriate-key*

   cvs update .

    for each "U" html *except libcdio.html* that is put back, remove it
    with "rm" and then "cvs remove". For example,
    put in file /tmp/libcdio-remove.txt

       cvs remove `cat /tmp/libcdio-remove.txt`

    for each new "?" html add it. For example:
    put in file /tmp/libcdio-new.txt and run:
       cvs add `cat /tmp/libcdio-new.txt`


  cvs commit .

- Bump version in configure.ac and add "git". See place above in
  removal.
    ...
