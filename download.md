# Packages



# Source code

## Using git
    
    $ git clone --recursive https://github.com/BhallaLab/moose

The option `--recursive` is convenient for it checkout the submodules as well.
If you forget to give `--recursive` option, 

    $ git clone https://github.com/BhallaLab/moose
    $ cd moose
    $ git submodule init
    $ git submodule update

## Not using git

If you click on [Download ZIP](https://github.com/BhallaLab/archive/master.zip),
you will get many empty subdirectories. Unfortunately github still to figure out
how to put submodule into the downloadable zip file.

You need to go to the submodule repositories (these are
[moose-core](https://github.com/BhallaLab/moose-core),
[moose-gui](https://github.com/BhallaLab/moose-gui),
[moose-examples](https://github.com/moose-examples), and
[moogli](https://github.com/aviralg/moogli) and download the zip file from
there. Each of them have their own installation script.


