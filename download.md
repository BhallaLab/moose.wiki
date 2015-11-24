# DEB/RPM packages

Please select the appropriate distribution from our repository [http://download.opensuse.org/repositories/home:/moose/](http://download.opensuse.org/repositories/home:/moose/). Package `moogli` may not be available for some distributions.

# Source code

## Using git
    
    $ git clone --recursive https://github.com/BhallaLab/moose

The option `--recursive` is convenient: it forces `git` to checkout/download [submodules](https://git-scm.com/book/v2/Git-Tools-Submodules).

If you forget `--recursive` option, below is what you should do:

    $ git clone https://github.com/BhallaLab/moose
    $ cd moose
    $ git submodule init
    $ git submodule update
or,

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
[moose-examples](https://github.com/BhallaLab/moose-examples), and
[moogli](https://github.com/aviralg/moogli) and download the zip file from
there. Each of them have their own installation script.

There is another repisitory [moose-full](https://github.com/BhallaLab/moose-full). 
which we use to build packages. This is often behind the main repository. You can also use it to download the souce code, either with `git` or [Download Zip](https://github.com/BhallaLab/moose-full/archive/master.zip). The installation scripts here are different than the main repositories. Unless you are comfortable with `cmake` system, this is not a good idea. 
