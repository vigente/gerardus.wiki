# Elastix

Our Matlab function [elastix.m](https://github.com/rcasero/gerardus/blob/master/matlab/ItkToolbox/elastix.m) makes use of the binary [elastix](http://elastix.isi.uu.nl/) developed by Stefan Klein and Marius Staring. This binary needs to have been installed in the system so that it's visible to Matlab.

## Linux

For linux systems:

1. [Download the Linux 64 bit binaries](http://elastix.isi.uu.nl/download.php), provided as a .tar.bz2 file.
1. Uncompress and save all the content to a new directory /tmp/elastix.
1. Move the directory to /opt

        sudo mv /tmp/elastix /opt
1. Change owner to root

        sudo chown -R root:root /opt/elastix
1. Link to the binaries from a system directory so that they are visible to the system, and by extension, to Matlab

        cd /usr/local/bin
        sudo ln -s /opt/elastix/bin/transformix
        sudo ln -s /opt/elastix/bin/elastix
1. Add the directory with the library libANNlib.so to the library path so that the elastix binaries can find it. This will be done automatically when you open a terminal if you add to your .bashrc the line

        export LD_LIBRARY_PATH=/opt/elastix/lib:$LD_LIBRARY_PATH
    From now on, every time you launch Matlab from a new terminal, it will be able to find libANNlib.so. If you have just edited .bashrc without closing the terminal and opening a new one, to enable the new path you need to reload the file running

        source .bashrc
