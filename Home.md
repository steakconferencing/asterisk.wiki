How to build Asterisk with STEAK extensions
===

In the following it is explained how to build the STEAK-enhanced Asterisk (v13.6.0).
This guide was tested on [Ubuntu 16.04](http://releases.ubuntu.com/16.04/).

For details about Asterisk and its building procedure please see [here](https://wiki.asterisk.org/wiki/display/AST/Building+and+Installing+Asterisk).

Please make sure that you can compile the unmodified version Asterisk itself.

Additional software requirements
---
* [PJSIP](http://www.pjsip.org/) (v2.4.5) ([download](http://svn.pjsip.org/repos/pjproject/tags/2.4.5/))
* [Opus](https://www.opus-codec.org/) (v1.1)
* [libfftw](http://www.fftw.org/) (v3.3.4)

__ATTENTION:__ PJSIP must be used in version 2.4.5!
Some patches for required in Asterisk to work with newer versions were not backported to v13.6.0.

###Install requirements
```shell
sudo apt install build-essential subversion git
sudo apt build-dep asterisk
sudo apt install libopus-dev libfftw3-dev 
```

__ATTENTION:__ For `build-dep` it is required to enable the source repositories. See /etc/apt/sources.lists.
After editing run `sudo apt update`.

###Build and install PJSIP

Download, compile, and install PJSIP v2.4.5:

```shell
svn co http://svn.pjsip.org/repos/pjproject/tags/2.4.5/
cd 2.4.5
./configure --prefix=/usr --enable-shared --disable-sound --disable-resample --disable-video --disable-opencore-amr CFLAGS='-O2 -DNDEBUG'
make dep && make && sudo make install
```

Building STEAK-enhanced Asterisk
---

###Download STEAK-enhanced Asterisk source code:
```shell
git clone -b steak-13.6.0 --single-branch https://github.com/steakconferencing/asterisk
```

###Prepare building:
```shell
cd asterisk
./bootstrap && ./configure
```

###Configure
Disable `chan_sip` and enable `chan_pjsip`
```shell
make menuselect 
```

###Build and install:
```shell
make && sudo make install
```