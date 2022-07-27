# Runtime compatibility

Memlogger now fully compatible with any allocator and/or preloaded library and can be used cometogether.

To do that just add memlogger library into LD_PRELOAD list with required order:

`LD_PRELOAD=/usr/local/lib/libmemlogger.so:libjemalloc.so`

or similar.

Thats all, now it will be preloaded first (example):

```sh
# pldd `pgrep prstat`
7849:   prstat
/usr/local/lib/libmemlogger.so.2.0.7
/usr/local/lib/libjemalloc.so.0.3.5
/lib/amd64/libc.so.1
...
```
