Examples:
```sh
# 32 bit (GCC, Clang) or multilib
mkdir build
cd build
CXXFLAGS="-m32" cmake -G "Unix Makefiles" -DCMAKE_INSTALL_LIBDIR=/usr/local/lib ..
make
make install

# 64 bit (GCC, Clang)
mkdir build
cd build
CXXFLAGS="-m64" cmake -G "Unix Makefiles" -DCMAKE_INSTALL_LIBDIR=/usr/local/lib/64 ..
make
make install
```
To build with another or specific compiler, define the environment variable СХХ before cmake. Release builds is enabled by default.