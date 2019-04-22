Installationsanleitung um die hackrf-Tools mit Visual-Studio zu kompilieren.

Hierfür müssen noch zusätzlich die C++ Module instaliert werden da wir deise später brauchen.

Wir benötigen hierfür folgende zusätzliche Komponenten:

**CMAKE**
http://www.cmake.org/cmake/resources/software.html
Hier die MSI Version installieren da sonst die Pfade nicht sauber gefunden werden beim Aufruf.
Wr sich damit auskennt kann auch die Zip-version nehmen.

**FFTW**
fftw-3.3.5 or größer von http://www.fftw.org/install/windows.html
Hier die 64 bit dll Variante nehmen.

**LIBUSB**
https://github.com/libusb/libusb
Stand jetzt ist libusb-1.0.21 die aktuellste Version

**PTTHREADS**
ftp://sourceware.org/pub/pthreads-win32
Die letzte aktuel ist hier ptThreads 2.9.1

Die Repos FFTW, LIBUS und PTHREADS werden in einzelne Vereichniss kopiert

FFTPW und LIBUSB müssen noch extra kompiliert werden da im Ganzen die fertigen DLL
erwartet werden.

In FFTW eine Batch datei generieren mit folgendem Inhhalt:
_set MSBUILD="c:\Program Files\Microsoft Visual Studio 14.0\VC\bin\lib.exe"_
_%MSBUILD% /machine:x64 /def:src/libfftw3f-3.def_
folgendes Ausführen:


