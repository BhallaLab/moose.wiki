# Packages

Operating Sysmte | Version  | Architecture | Dowload link |
-----------------|----------|--------------|--------------|
Ubuntu           | 12.04, Precise | 


# Source code

## Using git
    
    $ git clone --recursive https://github.com/BhallaLab/moose

The option `--recursive` is convenient: it forces `git` to checkout/download [submodules](https://git-scm.com/book/v2/Git-Tools-Submodules).

If you forget `--recursive` option, below is what you should do:

    $ git clone https://github.com/BhallaLab/moose
    $ cd moose
    $ git submodule init
    $ git submodule update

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
