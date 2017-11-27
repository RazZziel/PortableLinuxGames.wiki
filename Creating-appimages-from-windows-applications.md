Windows applications can be packaged as an AppImage with a minimal wine installation, customized for each specific application. In this case, we'll be packing an OnLive client, located on a subdirectory named **OnLive**.

## Mixing

We'll start off with a directory containing our Windows application. Now we need two things:
* Some glue scripts
* A portable Wine installation

### Glue scripts

First, we need to initialize a AppDir for the application. We do this using the _wine2AppDir_ script 

    wine2AppDir <short name> <Application.exe>

For example:

    $ wine2AppDir onlive OnLive/OnLive.exe

This will create some basic stuff, like:
* The main _AppRun_ script, along with a _utils.sh_ support script
* A _AppRun.desktop_ metadata file
* A default _AppRun.png_ icon

### Portable Wine installation

Then, we need copy a Wine installation. Wine installations are defined by their usr/ directory. We can copy that directory right into our AppDir, and the application will probably work flawlessly, but for most applications we'll find interesting to trim down the Wine installation so that it doesn contain unused libraries, fonts, support files, etc.

    wineTrim <Application.exe> <path to wine installation's usr/>
    Options:
      -mode=[strace|lsof] Use either strace or lsof to extract used files
      -winecfg            Run winecfg instead of wine <Application.exe>

It's recommended to use both strace and lsof methods for each application. Each run of _wineTrim_ will just append more files to our minimal wine installation, so we can run _wineTrim_ many times, testing different execution paths, and our wine installation will aggregate the files used on all the runs.

In this example, we'll run _OnLive/OnLive.exe_ using a wine installation from Slackware, uncompressed on _~/path/to/wine-1.5.26-i486-1sg/usr/_

    $ wineTrim OnLive/OnLive.exe ~/path/to/wine-1.5.26-i486-1sg/usr/ -mode=strace
    $ wineTrim OnLive/OnLive.exe ~/path/to/wine-1.5.26-i486-1sg/usr/ -mode=lsof

## Cooking

Once we have our AppDir ready, we can go on building the AppImage with _buildAppImage_