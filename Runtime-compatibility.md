Memlogger now fully compatible with any allocator and/or preloaded library and can be used cometogether.

To do that just add memlogger library into LD_PRELOAD list with required order:

`LD_PRELOAD=/usr/local/lib/libmemlogger.so:libjemalloc.so`

or similar.

Thats all, now it will be preloaded first (example):

```
# pldd `pgrep prstat`
7849:   prstat
/usr/local/lib/libmemlogger.so.2.0.7
/usr/local/lib/libjemalloc.so.0.3.5
/lib/amd64/libc.so.1
...
```
**Note:** Preloading the memlogger together with a custom allocator can lead to the crash of the profiled program if the terminal session is interrupted. If the application being profiled crashes in this situation, use a memlogger with a system allocator.