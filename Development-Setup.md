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
QtWebEngine is selected.

## Build and Development Setup
Now to the subject in hand: Let's get ready for hacking on the browser.

```
mkdir -p ~/dev/liri/  # Choose a custom project directory
cd ~/dev/liri/        # keeping everything organized
```

First, we need to get a clone of the code base. Make sure to use the 
`--recursive` flag with `git clone` to clone and initialize all
submodules:
```
git clone --recursive https://github.com/lirios/browser
cd browser    # and switch to the directory
```
Once done, open QtCreator and open the file `browser.qbs`. This is
the main project file.
QtCreator will then guide you through creating a build kit.

Make sure you add `project.withFluid: true` to `Projects > Build Settings > Build Steps > Properties`:
![QtCreator project configuration](images/qtcreator_project_config.png)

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
[fluid-github]: https://github.com/lirios/fluid
[fluid-github-installation]: https://github.com/lirios/fluid#system-wide-installation
[fluid-ubuntu-setup-gist]: https://gist.github.com/tim-sueberkrueb/bc60f3318878d6889622237cd19fc9db
[ecm-docs]: https://api.kde.org/ecm/manual/ecm.7.html
[git-scm-com]: https://git-scm.com/
[cmake-org]: https://cmake.org/
[oxide-launchpad]: https://launchpad.net/oxide
[qtwebengine-qt-code]: http://code.qt.io/cgit/qt/qtwebengine.git/
[liri-browser-github-build]: https://github.com/lirios/browser#build
[wiki-contact]: Contact