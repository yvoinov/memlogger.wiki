Memlogger now fully compatible with any allocator and/or preloaded library and can be used cometogether.

To do that just add memlogger library into LD_PRELOAD list with required order:

`LD_PRELOAD=/usr/local/lib/libmemlogger.so:libjemalloc.so`

or similar.

Thats all, now it will be preloaded first (example):

```
# pldd `pgrep prstat`
7849:   prstat
/usr/local/lib/libmemlogger.so.2.1.0
/usr/local/lib/libjemalloc.so.0.3.5
/lib/amd64/libc.so.1
...
```
**Note 1:** Preloading the memlogger together with a non-default allocator can lead to the crash of the profiled program when terminal session is interrupted. If the application being profiled crashes in this situation, use a memlogger with a system default allocator.

**Note 2:** If the platform does not support malloc_usable_size(), free() logging will not be performed. However, if a third-party allocator has a malloc_usable_size() function, it is detected at runtime. In such a situation, free() calls will be logged. Keep in mind, If neither the platform nor the third-party allocator has the malloc_usable_size() function, the statistics will show the message 'No free calls found', meaning that no free() calls were logged. 