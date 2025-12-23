### Overview

#### Obtaining Source
If you just want to download the source code without using Git, you can do so by clicking on the green Code button on the Github homepage and choosing the "Download ZIP" option.  Typically though, you will probably want to clone or fork the pyodbc Git repository to your local computer.  If your intention is to create improvements to pyodbc in the form of a Pull Request, fork the repository rather than clone it.

#### Compiling
If you have the appropriate C++ compiler installed (see below), run the following in the pyodbc top-level directory (i.e. where `pyproject.toml` lives):

```
# it's generally best to use the latest pip and setuptools, so first:
python -m pip install --upgrade pip setuptools

# install pyodbc using the contents of the current directory (".")
python -m pip install --force-reinstall .
```

These days, the legacy install command `python setup.py install` should not typically be used. There is a good article on why not [here](https://blog.ganssle.io/articles/2021/10/setup-py-deprecated.html).

If you wish to build the install files first before installing them in the `site-packages` directory, use the `build` module.  There are many options when building so see [here](https://pypa-build.readthedocs.io/en/latest/) for the documentation:

```
python -m pip install --upgrade build wheel

python -m build .
python -m pip install --force-reinstall <path-to-the-wheel-in-the-dist-folder>
```

#### Module Version
pyodbc uses [standard semantic versioning](https://packaging.python.org/en/latest/discussions/versioning/#semantic-versioning) in the format _major.minor.patch_.  The build script will use the `project.version` value in the `pyproject.toml` file, e.g. "5.2.1".


### Operating Systems

#### Windows

To compile pyodbc, you must use the appropriate Microsoft Visual C++ compiler for the version of Python you wish to compile.  See the following wiki page for reference: https://wiki.python.org/moin/WindowsCompilers

- To build Python 2.4 or 2.5 versions, you will need the Visual Studio 2003 .NET compiler. Unfortunately there is no free version of this.
- For Python 2.6, 2.7, 3.0, 3.1 and 3.2, use the Visual C++ 2008 compiler (version 9). There is a free version of this, Visual C++ 2008 Express.
- For Python 3.3 and 3.4, use the Visual C++ 2010 compiler (version 10). There is a free version of this, Visual C++ 2010 Express, although that version does not inherently allow 64-bit builds to be compiled. To compile 64-bit builds with Visual C++ 2010 Express, follow these instructions: http://blog.ionelmc.ro/2014/12/21/compiling-python-extensions-on-windows/
- For Python 3.5+, use the Visual C++ 2019 compiler (version 16).

On Windows 10/11, you shouldn't typically need to install a compiler, you should already have _Visual Studio 2019_ installed on your PC. If not though, install _Build Tools for Visual Studio 2019_ by logging into https://my.visualstudio.com/ (create a Microsoft account if necessary), searching for "Build Tools for Visual Studio 2019", downloading and running the executable. This will initially install _Visual Studio Installer_ if you don't already have it. Eventually you should see a window with a "Workloads" tab highlighted. (If you see "Visual Studio Build Tools 2019" as a box within an "Installed" tab, click the "Modify" button.) In the "Desktop development with C++" section, click the checkbox in the top right of that box. On the right, make sure "MSVC v142 - VS 2019 C++ x64/x86 build tools" is checked and at least one "Windows 10 SDK" is also checked, then click Install.  To build pyodbc, you may also need to compile from a specific Windows VS 2019 prompt. In this case, go to the Start menu, open the "Visual Studio 2019" folder, then open up an "x64 Native Tools Command Prompt for VS 2019" command prompt (or "x86" for a 32-bit compilation, but NOT an ordinary command prompt). If you need to open the command prompt with admin privileges (see below), do this by right-clicking on the icon, choosing "More" then "Run as administrator".

Install pyodbc from a command prompt using the commands in the "Compiling" section above. Check the new version of pyodbc by running:

`python -c "import pyodbc; print(pyodbc.version)"`.

#### macOS

You'll need ODBC header files (sqlext.h, etc.) before you can compile pyodbc.  The easiest way to get these is by installing the driver manager unixODBC (which you will need anyway to call your database), hence:

```
brew install unixodbc
```

#### Other
To build on other operating systems, use the gcc compiler.

On Linux, pyodbc is typically built using the unixODBC headers, so you will need unixODBC and its headers installed. 

On Ubuntu and Debian based systems: `sudo apt install python3-dev unixodbc-dev`

On a RedHat/CentOS/Fedora box, this means you would need to install unixODBC-devel:

`yum install unixODBC-devel`

On Fedora, you may see this error: `gcc: error: /usr/lib/rpm/redhat/redhat-hardened-cc1: No such file or directory`.  You'll need to install the `redhat-rpm-config` package.

```
sudo dnf install redhat-rpm-config
```