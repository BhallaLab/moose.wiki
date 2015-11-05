## Linux 

We recommend that you use package manager to install MOOSE. Package
managers install required dependencies as well. 

Or, you can also [[download packages|download]].

### Ubuntu/Debian (deb packages)

Open the terminal, and execute the following commands:

    $ sudo -E add-apt-repository ppa:bhallalab/moose
    $ sudo apt-get update
    $ sudo apt-get install moose-python moose-gui

Optinally,

    $ sudo apt-get install moogli

Package `moogli` is 3-D viewer of neuronal morphology during simulation It is
needed to run some demo and examples which involves 3-d display of neuronal
morphology. If you just need the python interface, package `moose-python` and
`moose-gui` are sufficient.

To launch, GUI front-end for simulating chemical kinetics:

    $ moosegui


### Fedora/CentOS/OpenSuse/RHEL/Scientific Linux/SLE  (RPM packages)
    
See the instructions on Open Build Service page
[here](https://software.opensuse.org/download.html?project=home:moose&package=moose) on how to add repository to your package manager. Package `moogli` may not be available on many of these distributions for unavailability of its dependencies (list of which is huge). 

Once the repository is added to `yum` package manager, you can install `moose-python` and `moose-gui` package using `yum`.

    $ sudo yum install moose-python moose-gui

### MacOSX (10.9, 10.0, and 10.11)

Download [dmg installer](https://github.com/BhallaLab/moose/releases/download/ghevar_3.0.2-beta.1/moose-3.0.2.dmg). 


MOOSE will be available via [homebrew](https://brew.sh) and [macports](https://www.macports.org). 
NOTE: _We are in process of making moose available via macports and homebrew._ 

#### Using brew 

Status: *Not available yet in homebrew-science*. Check the status of [pull request](https://github.com/Homebrew/homebrew-science/pull/2958).


    $ brew install moose 

#### Using macports

Status: *Not available yet in macports*. See the status of [ticket 49556)[https://trac.macports.org/ticket/49557].

    $ sudo port install moose
