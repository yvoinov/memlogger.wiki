This library was tested and should works on following platforms:

* Solaris 10
* Solaris 11
* OpenSolaris
* All Linuxes with kernels 5.x/6.x
* FreeBSD 13.x/14.x

Not works (yet):

* OpenBSD 7.x
* NetBSD 10.x

**Important note:** On Linux kernels lower than 6.x, there is an issue in the libC that does not allow interposition of calloc() due to global ABI cxa_guard_acquire call deadlock. For these versions, calloc() interposition is not performed; underlying malloc allocations are registered as malloc() calls.

Compatible compilers:

Oracle Developer Studio (SunStudio) 12.5+\
x86-64 gcc 5.1+\
x86-64 clang 3.7+\
x86-64 icc 18.0.0+\
x86-64 icx 2021.1.2+\
ARM64 gcc 5.4+\
ARM gcc 5.4+\
armv7-a clang 9.0.0+\
loongarch64 gcc 12.2.0+\
mips64 gcc 5.4+\
mips gcc 5.4+\
mips64el gcc 5.4+\
mipsel gcc 5.4+\
x86 nvc++ 22.7+\
power64 gcc 11.2.0+\
power gcc 11.2.0+\
power64le gcc 6.3.0+\
RISC-V (64) gcc 8.2.0+\
RISC-V rv64gc clang 9.0.0+\
SPARC64 gcc 12.2.0+\
SPARC gcc 12.2.0+\
SPARC LEON gcc 12.2.0+\
VAX gcc NetBSD ELF 10.4.0+\
z86-64 Zapcc 190308

**Note:** To build with Oracle Developer Studio, use following configuration options:
```sh
export CXX=`which CC`

# x86_64
./configure 'CXXFLAGS=-m64 -L/opt/developerstudio12.6/lib/compilers/amd64 -L/opt/developerstudio12.6/lib/compilers/CC-gcc/lib/amd64 -lstdc++ -lgcc_s -lCrunG3' --libdir=/usr/local/lib/64

# x86_32
./configure 'CXXFLAGS=-m32 -L/opt/developerstudio12.6/lib/compilers -L/opt/developerstudio12.6/lib/compilers/CC-gcc/lib -lstdc++ -lgcc_s -lCrunG3' --libdir=/usr/local/lib

# SPARC 64
./configure 'CXXFLAGS=-m64 -L/opt/developerstudio12.6/lib/compilers/sparcv9 -L/opt/developerstudio12.6/lib/compilers/CC-gcc/lib/sparcv9 -L/opt/developerstudio12.6/lib/compilers/atomic/sparcv9 -lstdc++ -lgcc_s -lCrunG3 -latomic' --libdir=/usr/local/lib/64

# SPARC 32
./configure 'CXXFLAGS=-m32 -L/opt/developerstudio12.6/lib/compilers -L/opt/developerstudio12.6/lib/compilers/CC-gcc/lib -L/opt/developerstudio12.6/lib/compilers/atomic -lstdc++ -lgcc_s -lCrunG3 -latomic' --libdir=/usr/local/lib
```
