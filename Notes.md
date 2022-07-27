Please remember that using a logger can slow down the application being profiled.

Also remember that timing is implemented in its simplest form as the ratio of the number of calls to the allocation function divided by the difference between the timestamps of the first and last function calls. This is quite enough for a rough estimate of the number of allocations per second during the logging period. This ratio, in addition to the distribution of allocations by chunk size, is of interest to us to assess the possible overhead from memory allocations.

Note: inner malloc calls (inside realloc/calloc/dlsym/fprintf etc.) will not logged, so they will not count.

To make logger library statically linked with libstdc++, do the follows:

```
cd src
export CXXFLAGS=-m64
ln -s `g++ $CXXFLAGS -print-file-name=libstdc++.a` libstdc++.a
unset CXXFLAGS
cd ..

./configure 'CXXFLAGS=-m64' 'LDFLAGS=-static-libstdc++ -L.'
```

then make and install.