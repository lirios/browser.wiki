# Getting Started with Development
Writing code is one of the best ways to contribute to Liri Browser.
This guide leads you through setting up your development environment.

## Prerequisites
Liri Browser builds upon a certain set of dependencies you need to
install in order to hack on it:

### Qt
[Qt][qt-io] is a framework for cross-platform application development and
device creation. If you're on GNU/Linux, your distribution most probably
provides Qt packages. Some distributions like Ubuntu or Debian unfortunately
often ship with older versions for stability reasons.
If that's the case or you're running Windows or macOS,
you are most probably best of with using the official packages provided
by the Qt Company, so head over to their [download page][qt-io-downloads].
Make sure you install at least the minimum required version (check the
[readme][readme-dependencies] for that). Also make sure you install all
required submodules which you will also find in the
[relevant readme section][readme-dependencies].
[QtCreator][qt-io-ide] is the preferred IDE for Qt, so you will probably
want to make sure to install it as well.
When using the online installer, make sure the option to install
QtWebEngine is selected.

### Fluid
[Fluid][fluid-gh] is a collection of cross-platform QtQuick components 
for building fluid and dynamic applications. Fluid not only provides 
fundamental user interface components the browser builds upon but offers 
a decent set of useful helper classes which make your life easier. 
As Fluid is already bundled as Git submodule with the Browser repository,
 you don't need to worry about setting it up.

### Windows notes
To build Liri Browser on Windows you need to have 
Microsoft Visual Studio 2015 and the Windows 10 SDK installed.
This is necessary because QtWebEngine only supports this configuration.
To clone the repository, you  need to have [Git][git-scm-com] installed.
If you are familiar with GNU/Linux tools you might want to use
[Bash on Ubuntu on Windows][msdn-wsl] instead of Git for Windows
for a better experience.

---

## Build and Development Setup
Now to the subject in hand: Let's get ready for hacking on the browser.

### GNU/Linux notes
It is recommended to start by creating a directory for Liri development:
```sh
mkdir -p ~/Dev/Liri/
cd ~/Dev/Liri  # ... and change the directory
```
---

### Windows notes
If you decided to use [Bash on Ubuntu on Windows][msdn-wsl], start by
opening Bash on Ubuntu on Windows from the start menu. Then,
navigate to a directory of your choice on the `C` drive:
```sh
cd /mnt/c  # This is where the C drive is mounted to in Ubuntu on Windows
cd Users/You/Dev/Liri  # Or wherever you want to clone the repository to.
```
---

We need to get a clone of the source code repository. Make sure to use the 
`--recursive` flag with `git clone` to clone and initialize all
submodules:
```
git clone --recursive https://github.com/lirios/browser
```

Once done, open QtCreator and open the file `browser.qbs`. This is
the main project file.
QtCreator will then guide you through creating a build kit.

### GNU/Linux notes
If you're on GNU/Linux, make sure you add `project.withFluid:true` to `Projects > Build Settings > Build Steps > Properties`:
![QtCreator project configuration](images/qtcreator_project_config_linux.png)
This step is not required if you are using Windows or macOS.

---

### Windows notes
Make sure to use the correct build kit (`Desktop Qt 5.X.Y MSVC2015` to build with Microsoft Visual Studio 2015):
![QtCreator project configuration](images/qtcreator_project_config_windows.png)

---

Now, simply press the green run button and the project should build and run.

Liri Browser uses [Qbs](http://doc.qt.io/qbs/) as build system. If you want to learn more about Qbs, please read the [Qbs manual](http://doc.qt.io/qbs/index.html),
especially the [setup guide](http://doc.qt.io/qbs/configuring.html) and how to install artifacts
from the [installation guide](http://doc.qt.io/qbs/installing-files.html).

You can perform the same steps in the command line as well. For that, please refer to the [relevant readme section][liri-browser-github-build].

That's it!

## Troubleshooting
If you run into any problems, don't hesitate to [get in touch][wiki-contact].

[qt-io]: https://www.qt.io/
[qt-io-ide]: https://www.qt.io/ide/
[qt-io-downloads]: https://www.qt.io/download-open-source/
[readme-dependencies]: https://github.com/lirios/browser#dependencies
[fluid-gh]: https://github.com/lirios/fluid
[msdn-wsl]: https://msdn.microsoft.com/en-us/commandline/wsl/about
[git-scm-com]: https://git-scm.com/
[qtwebengine-qt-code]: http://code.qt.io/cgit/qt/qtwebengine.git/
[liri-browser-github-build]: https://github.com/lirios/browser#build
[wiki-contact]: Contact