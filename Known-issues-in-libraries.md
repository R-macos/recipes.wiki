### hdf5 1.12.0

There is a bug in the examples - `install-examples` target ignores `$(DESTDIR)` and thus fails. Using `make install-recursive` instead of `make install` works as `install` is simply deferring to `install-recursive` and `install-examples`.

