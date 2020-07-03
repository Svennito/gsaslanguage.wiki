When executing GSAS commands such as expedt results in file not found error messages despite the executable file being clearly there, likely the 32 bit executables are running on a 64 bit Linux (Ubuntu Bionic Beaver in my case). It took a while to get the right libraries to install and it seems like

`sudo dpkg --add-architecture i386`

`sudo apt update`

`sudo apt install libx11-6:i386`

does the trick to run them (I tried several other packages without getting rid of the second error "expedt: error while loading shared libraries: libX11.so.6: cannot open shared object file: No such file or directory").