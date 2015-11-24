# Linux 

We recommend to use your package-manager to install MOOSE. Package manager takes care of dependencies. You can also [[download packages|download]].

## Ubuntu

MOOSE has a ppa on launchpad `ppa:bhallalab/moose`. Add this ppa to your package manager ([What are PPAs and how to use them](http://askubuntu.com/questions/4983/what-are-ppas-and-how-do-i-use-them)). Or alternatively, in terminal:

    $ sudo -E add-apt-repository ppa:bhallalab/moose
    $ sudo apt-get update
    $ sudo apt-get install moose-python moose-gui

The __3-d viewer__ moogli is also available from the same ppa:
 
    $ sudo apt-get install moogli

After successful installation, you should be able to `import moose` and `import moogli` in your `python` shell.

    $ python
    Python 2.7.6 (default, Jun 22 2015, 17:58:13) 
    [GCC 4.8.2] on linux2
    Type "help", "copyright", "credits" or "license" for more information.
    >>> import moose
    >>> import moogli

To launch the moose GUI,

    $ moosegui

## Debian/Fedora/CentOS/OpenSuse/RHEL/Scientific Linux/SLE  (RPM packages)

| Package | URL |
|---------|------|
| MOOSE |    https://software.opensuse.org/download.html?project=home:moose&package=moose |
| moogli |   https://software.opensuse.org/download.html?project=home:moose&package=moogli |


See the instructions on our Open Build Service page
[here](https://software.opensuse.org/download.html?project=home:moose&package=moose) on how to add repository to your package manager. Package `moogli` may not be available on many of these distributions for unavailability of its dependencies (list of which is huge). 

Once the repositories are added, you can install `moose-python` and `moose-gui` packages using `yum`.

    $ sudo yum install moose-python moose-gui

See our [[Troubleshooting]] page.

### MacOSX (10.9, 10.0, and 10.11)

[Download the dmg file](https://github.com/BhallaLab/moose/releases). Double
click to mount it. Open the folder `Moose_3.0.2`, and double click on `moosegui` to launch the GUI.
Launcher `moosegui` also sets `PYTHONPATH` on your system ( by appending it to `~/.bash_profile`). After that, you should be able to `import moose` inside `python`.

[Download image file](https://github.com/BhallaLab/moose/releases).

Please have a look at the following issues.
[*Known issues on MacOSX*](https://github.com/BhallaLab/moose/labels/MacOSX)

Also see our [[Troubleshooting]] page.

__TODO/IN PROGRESS__

MOOSE will be available via [homebrew](https://brew.sh) and [macports](https://www.macports.org). 

NOTE: _We are in process of making moose available via macports and homebrew._ 

#### Using brew 

Status: *Not yet available in homebrew*. Check the status of [pull request](https://github.com/Homebrew/homebrew-science/pull/2958).


    $ brew install moose 


#### Using macports

Status: *Not yet available in macports*. See the status of [ticket 49556)[https://trac.macports.org/ticket/49557].


    $ sudo port install moose
