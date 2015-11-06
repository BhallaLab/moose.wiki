## Linux 

We recommend that you use package manager to install MOOSE. You can also [[download packages|download]].

### Ubuntu/Debian (deb packages)

In terminal,

    $ sudo -E add-apt-repository ppa:bhallalab/moose
    $ sudo apt-get update
    $ sudo apt-get install moose-python moose-gui

Optionally,
    $ sudo apt-get install moogli

    $ python
    Python 2.7.6 (default, Jun 22 2015, 17:58:13) 
    [GCC 4.8.2] on linux2
    Type "help", "copyright", "credits" or "license" for more information.
    >>> import moose
    >>> import moogli

To launch gui,
    $ moosegui

See our [[Troubleshooting]] page.

### Fedora/CentOS/OpenSuse/RHEL/Scientific Linux/SLE  (RPM packages)
    
See the instructions on Open Build Service page
[here](https://software.opensuse.org/download.html?project=home:moose&package=moose) on how to add repository to your package manager. Package `moogli` may not be available on many of these distributions for unavailability of its dependencies (list of which is huge). 

Once the repositories are added, you can install `moose-python` and `moose-gui` package using `yum`.

    $ sudo yum install moose-python moose-gui

See our [[Troubleshooting]] page.

### MacOSX (10.9, 10.0, and 10.11)

Download [dmg installer](https://github.com/BhallaLab/moose/releases/download/ghevar_3.0.2-beta.1). [*Under construction*, issue [#181](BhallaLab/moose/issues/181)]

*You should have XCode installed on your MacOSX*. Double click on the DMG to
mount it. Open it, and double click on `Moose.app` to launch GUI. It should also
set `PYTHONPATH` on your system. After that, you should be able to `import
moose` inside `python`.

See our [[Troubleshooting]] page.


MOOSE will be available via [homebrew](https://brew.sh) and [macports](https://www.macports.org). 

NOTE: _We are in process of making moose available via macports and homebrew._ 

#### Using brew 

Status: *Not yet available in homebrew*. Check the status of [pull request](https://github.com/Homebrew/homebrew-science/pull/2958).


    $ brew install moose 


#### Using macports

Status: *Not yet available in macports*. See the status of [ticket 49556)[https://trac.macports.org/ticket/49557].


    $ sudo port install moose
