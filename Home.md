__These pages are outdated. The updated documentation is [here](https://moose.readthedocs.io/en/latest/)__
# Linux

## Installing from repositories

For regular MOOSErs, we recommend our repositories at [Open Build Service](https://build.opensuse.org/package/show/home:moose/moose). Visit [this page](https://software.opensuse.org/download.html?project=home:moose&package=moose) and follow the instructions there. 

In our repositories `moose` and `moogli` are separate packages. You need to install `moogli` if you wish to use 3-d visualizer. Some demo/examples/snippets requires `moogli` to be installed. We recommend that you install both of them.
    
On Debian/Ubuntu

    $ sudo apt-get install moose moogli

On Fedora/CentOS/RHEL/ScientificLinux

    $ sudo yum install moose moogli

On OpenSUSE/SLE

    $ sudo zypper install moose moogli

### Only python bindings (for servers/clusters)

In addition to above packages, we also have trimmed down package for
servers/clusters: `moose-python`. This package only provides python scripting
interface and has fewer dependenceis. To install it:

    $ sudo apt-get install moose-python
    $ sudo yum install moose-python
    $ sudo zypper install moose-python

Note that this will replace `moose`. You can also install `moose-gui` with `moose-python` to have full `moose` installation.


## MacOSX (10.9, 10.0, and 10.11)

[Download the dmg file](https://github.com/BhallaLab/moose/releases). Double
click to mount it. Open the folder `Moose_3.0.2`, and double click on `moosegui` to launch the GUI.
Launcher `moosegui` also sets `PYTHONPATH` on your system ( by appending it to `~/.bash_profile`). After that, you should be able to `import moose` inside `python`.

Please have a look at the following issues.
[*Known issues on MacOSX*](https://github.com/BhallaLab/moose/labels/MacOSX)

Also see our [[Troubleshooting]] page.

MOOSE will be available via [homebrew](https://brew.sh) and [macports](https://www.macports.org). 

#### Using brew 

Status: *Not yet available in homebrew*. Check the status of [pull request](https://github.com/Homebrew/homebrew-science/pull/2958).

    $ brew install moose 


#### Using macports

Status: *Not yet available in macports*. See the status of [ticket 49556)[https://trac.macports.org/ticket/49557].


    $ sudo port install moose

# Building from source code 

Make sure that you have installed the [[dependencies]].

- Fetch the code 

~~~~
$ git clone https://github.com/BhallaLab/moose
$ cd moose
$ git submodule init 
$ git submodule update
~~~~

To enable SBML support, download libSBML-5.9.0 from [here](https://sourceforge.net/projects/sbml/files/libsbml/5.9.0/stable/libSBML-5.9.0-core-src.zip/download). Unzip the code to a folder e.g. `libSBML-5.9.0`. 

~~~~
$ cd /path/to/libSBML-5.9.0
$ ./configure --with-libxml --with-zlib 
$ make && sudo make install
~~~~

- Use cmake to build/install
~~~~
$ cmake .
$ make 
$ sudo make install
~~~~

Thats all. If run into troubles, let us know.
