Please remember that using a logger can slow down the application being profiled.

Also remember that timing is implemented in its simplest form as the ratio of the number of calls to the allocation function divided by the difference between the timestamps of the first and last function calls. This is quite enough for a rough estimate of the number of allocations per second during the logging period. This ratio, in addition to the distribution of allocations by chunk size, is of interest to us to assess the possible overhead from memory allocations.

Note: inner malloc calls (inside realloc/calloc/fprintf) will not logged, so they will not count.

Option `--enable-static-libs` specially designed for cases when the target OS has several C++ runtimes, often incompatible with each other, which makes it impossible to execute memlogger-report. This option allows you to build memlogger-report statically to avoid this incompatibility.

You can use it as follows:

```sh
# ./configure 'CXXFLAGS=-m64' --enable-static-libs
```
then make and install.

To make logger library also statically linked with libstdc++, do the follows:

```
# cd src
# export CXXFLAGS=-m64
# ln -s `g++ $CXXFLAGS -print-file-name=libstdc++.a` libstdc++.a
# unset CXXFLAGS
# cd ..

# ./configure 'CXXFLAGS=-m64' 'LDFLAGS=-static-libstdc++ -L.' --enable-static-libs
```

then make and install. Both - logger library and reporter - will be statically linked.