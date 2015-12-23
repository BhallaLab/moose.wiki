# Installing using packages

These are stable releases of MOOSE simulator. For regular users, it is recommended that you follow next section __Installing from repositories__ to install moose (for easier updates and bug-fixes)

| OS | 64-bit  | 32-bit | remark |
|---| ---------|----- |----|
| Debian/Ubuntu  | [deb](https://github.com/bhallalab/moose/releases/download/ghevar_3.0.2/moose_3.0.2_amd64.deb) | [deb](https://github.com/bhallalab/moose/releases/download/ghevar_3.0.2/moose_3.0.2_i386.deb) | |
| Fedora/Centos | | | |
|MacOSX| [dmg](https://github.com/bhallalab/moose/releases/download/ghevar_3.0.2/moose_3.0.2_osx.dmg) | na |-----|

# Installing from repositories

For regular MOOSErs, we recommend our repositories at [Open Build Service](https://build.opensuse.org/package/show/home:moose/moose). Visit [this page](https://software.opensuse.org/download.html?project=home:moose&package=moose) and follow the instructions there. 

In our repositories `MOOSE` and `moogli` are separate packages. You need to install both of them.
    
On Debian/Ubuntu
    $ sudo apt-get install moose moogli

On Fedora/CentOS/RHEL/ScientificLinux
    $ sudo yum install moose moogli

On OpenSUSE/SLE
    $ sudo zypper install moose moogli

## Only python bindings (for servers/clusters)

In addition to above packages, we also have trimmed down package for
servers/clusters: `moose-python`. This package only provides python scripting
interface and have minimal dependenceis. To install it:

    $ sudo apt-get install moose-python
    $ sudo yum install moose-python
    $ sudo zypper install moose-python

Note that this will replace `moose`. You can also install `moose-gui` with `moose-python` to have full `moose` installation.

# User manual

You can find online documentation
[here](http://moose-corope.readthedocs.org/en/latest/)  as well as at [moose
website](http://moose.ncbs.res.in).
