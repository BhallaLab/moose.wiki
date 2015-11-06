# On MacOSX

### 1. ImportError: No module named moose

- Make sure that moose dmg file you have downloaded is mounted. If not, double
click on it, and click on `Moose.app` inside it. This will setup `PYTHONPATH`
and launch the gui. Close the gui if you don't need it. If GUI launches, everything 
is fine (except for bugs ofcourse :p)

- Open terminal and execute `python -c "import moose"`. If you see the same
error again, check your `PYTHONPATH`. 

- In terminal `echo $PYTHONPATH`. You should see something like
`/Volumes/moose_3.0.2/lib/python2.7/site-packages/moose`. If not, add this value
to your `PYTHONPATH` e.g. `export
PYTHONPATH=/Volumes/moose_3.0.2/lib/python2.7/site-packages/moose:$PYTHONPATH`. 

- If you still can't `import moose` in python shell, try using the `python` which is shipped
with Moose. 
    $ /Volumes/moose_3.0.2/bin/python -c 'import moose'

If this works, great! Else we are in trouble. Please report it on https://github.com/BhallaLab/moose/issues 
