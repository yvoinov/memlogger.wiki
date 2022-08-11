On some platforms/compilers (like CentOS 7, GCC 7 for example) possible occurs error

```
symbol lookup error: ./libmemlogger.so: undefined symbol: pthread_create
```

In such cases just add -pthread option to CXXFLAGS manually and rebuild library.