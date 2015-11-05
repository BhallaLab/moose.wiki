# Packages

## For debian package

Our PPA (Personal Package Archive) is *ppa:bhallalab/moose* [url](https://launchpad.net/~bhallalab/+archive/ubuntu/moose) can be added to package manager. Following [these instructions](http://askubuntu.com/questions/4983/what-are-ppas-and-how-do-i-use-them). In short, 

    $ sudo add-apt-repository ppa:bhallalab/moose
    $ sudo apt-get update
    $ sudo apt-get install moose-gui moogli

## RPM Packages

RPM packages are built for Fedora, CentOS, RHEL, SLE, Scientific Linux, openSUSE.
You can browse and download packages from [this repository](http://download.opensuse.org/repositories/home:/moose/). Or better, add the repository information to your package manager and use 
    
    $ sudo yum install moose-gui moose-python

NOTICE: *moogli is not available on most of these distributions*.

# Source code

## Using git
    
    $ git clone --recursive https://github.com/BhallaLab/moose

The option `--recursive` is convenient: it forces `git` to checkout/download [submodules](https://git-scm.com/book/v2/Git-Tools-Submodules).

If you forget `--recursive` option, below is what you should do:

    $ git clone https://github.com/BhallaLab/moose
    $ cd moose
    $ git submodule init
    $ git submodule update
               or
    $ git clone https://github.com/BhallaLab/moose
    $ cd moose
    $ ./update-repository

## Not using git

Don't use this. [Download ZIP](https://github.com/BhallaLab/moose/archive/master.zip).

If you click on above link, you will get many empty subdirectories.
Unfortunately github is yet to figure out how to put submodules into the
downloadable zip file.

You need to go to the submodule repositories (these are
[moose-core](https://github.com/BhallaLab/moose-core),
[moose-gui](https://github.com/BhallaLab/moose-gui),
[moose-examples](https://github.com/moose-examples), and
[moogli](https://github.com/aviralg/moogli) and download the zip file from
there. Each of them have their own installation script.

There is another repisitory [moose-full](https://github.com/BhallaLab/moose-full). 
We use it to build packages; it is usually behind the main repository. If you are happy
with this, than use it to download the souce code, either with `git` or [Download Zip](https://github.com/BhallaLab/moose-full/archive/master.zip).
