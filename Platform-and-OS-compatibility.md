This library was tested and should works on following platforms:

* Solaris 10
* Solaris 11
* OpenSolaris
* All Linuxes with kernels 4.x+/5.x/6.x
* FreeBSD 13.x

Not works (yet):

* OpenBSD 7.x

**Important note:** On Linux kernels lower than 6.x, there is an issue in the libC that does not allow interposition of calloc() due to global ABI cxa_guard_acquire call deadlock. For these versions, calloc() interposition is not performed; underlying malloc allocations are registered as malloc() calls.