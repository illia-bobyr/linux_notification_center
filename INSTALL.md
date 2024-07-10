# Install on Ubuntu

## Depenendencies

```bash
sudo apt install \
    pkgconf \
    gobject-introspection \
    libgtk-3-dev \
    libxml2-dev \
    libpango1.0-dev \
    zlib1g-dev \
    libgirepository1.0-dev \
    libgdk-pixbuf-2.0-dev
```

## Install

```bash
make
sudo make install
```

Ubuntu 26.10 (`gir1.2-glib-2.0-dev` 2.90) installs `GLib-2.0.gir` in the
multiarch directory `/usr/lib/x86_64-linux-gnu/gir-1.0`. `haskell-gi` does not
search there, and the `gi-glib` build stops with "Did not find a GI repository
for GLib-2.0". Add that directory to the search path for the build:

```bash
HASKELL_GI_GIR_SEARCH_PATH=/usr/lib/x86_64-linux-gnu/gir-1.0 make
```
