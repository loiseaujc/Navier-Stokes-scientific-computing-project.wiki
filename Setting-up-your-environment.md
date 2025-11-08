## **Getting a `Fortran` compiler**

In contrast to `Python` which can be used directly off-the-shelf with an interpreter, `Fortran` code requires to be compiled before being able to run. Many such compilers exist and an exhaustive list can be found on the [fortran-lang](https://fortran-lang.org/compilers/) website. Among this list, a large number of them are free to use. These include: [`GFortran`](https://gcc.gnu.org/wiki/GFortran), [`Flang`](https://flang.llvm.org/docs/), and [`LFortran`](https://lfortran.org/) for instance. Here, we will show you how to get started with the open-source compiler `GFortran`.

### **Windows**

**If you're not familiar with UNIX -** The easiest way to install `GFortran` on Windows is to used one of the three following sources:
- [Equation](http://www.equation.com/servlet/equation.cmd?fa=fortran): 32 and 64-bit x86 executables for the GNU Compiler Collection (`gcc`, `gfortran` and `g++`). The latest release includes version 15.2.0 of this compiler suite.
- [TDM GCC](https://jmeubank.github.io/tdm-gcc/articles/2021-05/10.3.0-release): 32 and 64-bit x86 executables for the GNU Compiler Collection (version 10.3)
- [MinGW-w64](https://www.mingw-w64.org/downloads/#mingw-builds): 64-bit x86 executable for the GNU Compiler Collection (version 15.1.0)

No matter the choice, the process is straightforward. Simply download the installer and follow the installation wizard.

**If you're familiar with UNIX -** Different options are available on Windows to emulate a unix-like development environement. These include:
- **Cygwin**: A runtim environment providing POSIX compatibility to Windows.
- **MSYS2**: A collection of unix-like development tools based on modern Cygwin and MinGW-w64.
- **Windows Subsystem for Linux (WSL)**: An official compatibility layer for running Linux binary executables on Windows. Coupled with [Windows Subsystem for Linux GUI](https://github.com/microsoft/wslg), one can run text editors and other graphical programs.

All of these options provide access to common shells (e.g. `bash`) and development tools including GNU coreutils, Make, CMake, autotools, git, etc. We recommend the WSL environment.

### **macOS**

Different package managers exist for macOS. For instance, with [Homebrew](https://brew.sh/), simply open a terminal and type

```bash
brew install gcc
```

With [MacPorts](https://www.macports.org/), you can find available versions using

```bash
port search gcc
```

and install a specific version with

```bash
sudo port install gcc10
```

For more details, please refer to the documentation of the specific package manager you use.

### Linux (Debian, Ubuntu, Mint, etc)

It is very likely that `gfortran` is already available to you. To check whether it already is installed on your system, open a terminal and type

```bash
which gfortran
```

If nothing is returned, `gfortran` is not installed. To install it, type

```bash
sudo apt install gfortran
```

and you should be set.

### **Make sure it works**

Now that you have installed `gfortran`, let us make sure it works properly. Create a new file named `hello.f90` for your first `Fortran` program. Open it with your favorite text editor and copy the following lines

```fortran
program hello
    print *, "Hello World!"
end program hello
```

Save it and open a new terminal. Type the following command to compile your code

```bash
$> gfortran hello.f90 -o hello && ./hello
```

If everything works correctly, you should see the text `Hellow World!` printed in your terminal. Congratulations, you've written, compiled and run your first `Fortran` program!

## **The Fortran Package Manager**

The next bit you'll need for this project is the Fortran Package Manager `fpm`. As the name suggest, it is a package manager for `Fortran`. Think of it as `pip` in `Python`. Please refer to the [`fpm` GitHub repo](https://github.com/fortran-lang/fpm) for installation instructions.