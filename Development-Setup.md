# Getting Started with Development
Writing code is one of the best ways to contribute to Liri Browser.
This guide leads you through setting up your development environment.

## Prerequisites
Liri Browser builds upon a certain set of dependencies you need to
install in order to hack on it:

### 1. Qt:
[Qt][qt-io] is a framework for cross-platform application development and
device creation. If you're on GNU/Linux, your distribution most probably
provides Qt packages. Some distributions like Ubuntu or Debian unfortunately
often ship with older versions for stability reasons. If that's the case,
you are most probably best of with using the official packages provided
by the Qt Company, so head over to their [download page][qt-io-downloads].
Make sure you install at least the minimum required version (check the
[readme][readme-dependencies] for that). Also make sure you install all
required submodules which you will also find in the
[relevant readme section][readme-dependencies].
[QtCreator][qt-io-ide] is the preferred IDE for Qt, so you will probably
want to make sure to install it as well.
When using the online installer, make sure the option to install
QtWebEngine is selected. You will find further details about the
supported webengines in the [section about slime engine](#3-slimeengine).

After installing Qt, you also need to build and install some additional
libraries:

### 2. Fluid
[Fluid][fluid-github] is a collection of cross-platform QtQuick components for
building fluid and dynamic applications. Fluid not only provides fundamental
user interface components the browser builds upon but offers a decent set
of useful helper classes which make your life easier.
You will have to build fluid yourself on your development machine.
For that, you'll need to have [Git][git-scm-com], [CMake][cmake-org] and
[Extra CMake Modules (ECM)][ecm-docs] installed.

If you're using Ubuntu, you can skim over this section and use
[this setup script][fluid-ubuntu-setup-gist] instead.

On Ubuntu you can install those with the following command:
```
sudo apt install git cmake extra-cmake-modules
```

Start with cloning the repository:
```
git clone https://github.com/lirios/fluid
cd fluid  # and switch to the directory
```

Liri Browser uses some of Google's Material Design icons. Fluid offers a
nice way to install them. Go on and run:
```
./scripts/fetch_icons.sh
```
This will clone the Google repository holding the icons and
copy the SVG icons into the icons directory.

Let's prepare to actually build the library components:
```
mkdir build  # create a build directory
cd build     # and switch to it
```

Now we're running `cmake` to generate our Makefiles:
```
cmake ..
```
There are a bunch of options you can specify according to your environment:
 * `-DCMAKE_PREFIX_PATH` Specify the path to the cmake files of your Qt installation
  (e.g `~/Qt/5.X/gcc_64/lib/cmake`)
 * `-DKDE_INSTALL_QMLDIR=/path/to/install/qml/` (e.g. `~/Qt/5.X/gcc_64/qml`)
 * `-DCMAKE_INSTALL_PREFIX=/path/to/install` (for example, `/opt/liri` or `/usr`)
 * `-DCMAKE_BUILD_TYPE=<build_type>`, where `<build_type>` is one of:
   * **Debug:** debug build
   * **Release:** release build
   * **RelWithDebInfo:** release build with debugging information

This might feel a bit overwhelming for now, so let's concentrate on the most
common use cases.
If you're going to use a Qt installation provided by your system:
```
cmake .. -DKDE_INSTALL_USE_QT_SYS_PATHS=ON \
         -DCMAKE_BUILD_TYPE=Debug   # For debugging
```
If you're using a custom installation (e.g. the installation provided by the
online installer):
```
cmake .. \  # Path to source
      -DCMAKE_PREFIX_PATH=<qt_install_dir>/<qt_platform>/lib/cmake \
      -DKDE_INSTALL_QMLDIR=<qt_install_dir>/<qt_platform>/qml \
      -DCMAKE_BUILD_TYPE=Debug  # For debugging
```
With `DCMAKE_PREFIX_PATH` you make sure that `cmake` finds the cmake files
provided by Qt (e.g `~/Qt/5.X/gcc_64/lib/cmake`). With `DKDE_INSTALL_QMLDIR`
you set the install path of generated
QML and object files (e.g. `~/Qt/5.X/gcc_64/qml`).

Finally, we build and install everything to our system:
```
make
make install  # use sudo if necessary
```

You'll find further information about the setup process for Fluid in the
[relevant section of its readme][fluid-github-installation].

### 3. SlimeEngine
[SlimeEngine][slime-engine-github] is a fairly simple QML wrapper to support
both [QtWebEngine][qtwebengine-qt-code] and
[Oxide][oxide-launchpad] WebViews using one QML API.
Both Oxide and QtWebEngine are web engine libraries based on Chromium.
QtWebEngine is an official part of Qt while Oxide is developed by Canonical
and is mostly used on Ubuntu platforms only.
You should concentrate on QtWebEngine for the beginning.
So make sure to install it through your system repositories or by using the
Qt Maintenance Tool if you installed Qt using the online installer.

Then, start again with cloning the repository:
```
git clone https://github.com/tim-sueberkrueb/slime-engine
cd slime-engine # and switch to the directory
```
Create the build directory:
```
mkdir build
cd build    # and switch to it
```
Run `qmake`, which is a Makefile generator for Qt. If you are using
a Qt installation provided by your system, simply run:
```
qmake ..
```
When using a custom Qt installation:
```
<qt_install_dir>/<qt_platform>/bin/qmake ..
```
for example
```
~/Qt/5.X/gcc_64/bin/qmake ..
```

## Build and Development Setup
Now to the subject in hand: Let's get ready for hacking on the browser.

```
mkdir -p ~/dev/liri/  # Choose a custom project directory
cd ~/dev/liri/        # keeping everything organized
```

First, we need to get a clone of the code base:
```
git clone https://github.com/lirios/browser
cd browser    # and switch to the directory
```

Once done, open QtCreator and open the file `liri-browser.pro`. This is
the main project file.
QtCreator will then guide you through creating a build kit.

Go to the "Projects" tab and expand the "qmake" item below "Build Steps".
Add `CONFIG+=QTWEBENGINE_ENABLED` to the "Additional arguments" field.

This will configure the browser to build against QtWebEngine. If you want to
use Oxide, simply remove this configuration argument.

![QtCreator Project Configuration](images/qtcreator_project_config.png)

Now, simply press the green run button and the project should build and run.

You can perform the same steps in the command line as well:
```
mkdir build && cd build
qmake .. CONFIG+=QTWEBENGINE_ENABLED
make
```
If you're using a custom Qt installation, remember to specify the complete
path to qmake, e.g.:
```
~/Qt/5.X/gcc_64/bin/qmake .. CONFIG+=QTWEBENGINE_ENABLED
```
You'll find further information in the
[relevant readme section][liri-browser-github-build].

That's it!

## Troubleshooting
If you run into any problems, don't hesitate to [get in touch][wiki-contact].

[qt-io]: https://www.qt.io/
[qt-io-ide]: https://www.qt.io/ide/
[qt-io-downloads]: https://www.qt.io/download-open-source/
[readme-dependencies]: https://github.com/lirios/browser#dependencies
[fluid-github]: https://github.com/lirios/fluid
[fluid-github-installation]: https://github.com/lirios/fluid#system-wide-installation
[fluid-ubuntu-setup-gist]: https://gist.github.com/tim-sueberkrueb/bc60f3318878d6889622237cd19fc9db
[ecm-docs]: https://api.kde.org/ecm/manual/ecm.7.html
[git-scm-com]: https://git-scm.com/
[cmake-org]: https://cmake.org/
[slime-engine-github]: https://github.com/tim-sueberkrueb/slime-engine
[oxide-launchpad]: https://launchpad.net/oxide
[qtwebengine-qt-code]: http://code.qt.io/cgit/qt/qtwebengine.git/
[liri-browser-github-build]: https://github.com/lirios/browser#build
[wiki-contact]: Contact