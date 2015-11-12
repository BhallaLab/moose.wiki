## Using brew

MOOSE builds OK with brew. In fact the release posted on release page is created by `homebrew` only. MOOGLI compiles by does not link. 

~~~~~ 
ImportError: dlopen(moogli/core/_moogli.so, 2): Symbol not found: __ZThn248_N9osgViewer14GraphicsWindow13requestRedrawEv
  Referenced from: moogli/core/_moogli.so
  Expected in: flat namespace
 in moogli/core/_moogli.so
~~~~

## Using macport

## Locally using Xcode

Following steps performed by a shell script

### Create dmg file of 3GB.

Create a 3GB dmg file, label is `Moose-3.0.2`. The mount point is not `/Volumes/Moose-3.0.2`. Install everything inside it.

### Install Xcode
Get it from apple site.

### Install cmake

Usual method. __Success__

### Install moose-full

Usual method. __Success__

### Install qt4, openscenegraph, and pyqt4

Usual method. __Success__. See the script in `packaging_scripts` folder for version information: `pyqt-4.11.4`, `sip-4.17` and `openscenegraph-3.2.3`.
