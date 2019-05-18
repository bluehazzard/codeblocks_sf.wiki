# Building codeblocks on windows with mingw64
## Required downloads:
###  Mingw64: 
* Download: https://netix.dl.sourceforge.net/project/mingw-w64/Toolchains%20targetting%20Win32/Personal%20Builds/mingw-builds/installer/mingw-w64-install.exe
* Install the mingw64 compiler in a folder without spaces or other non ASCII characters
* Select `Architecture:x86_64` and `Exception:seh` in the installer

### wxWidgets: 
* Download: https://github.com/wxWidgets/wxWidgets/releases/download/v3.1.2/wxWidgets-3.1.2.7z
* Extract it to a folder with write privilege and no spaces or other non ASCII characters

### Codeblocks soure code:
* Download latest source from here: https://sourceforge.net/p/codeblocks/code/HEAD/tarball
* Extract it to a folder with write privilege and no spaces or other non ASCII characters

## Prepare the environemnt
* Open a cmd window by pressing the <kbd>![Windows Key](http://i.stack.imgur.com/B8Zit.png)</kbd>+<kbd>R</kbd> on the keyboard. In the opening window you enter `cmd` and press <kbd>enter</kbd>
* In the opening black window you type `set PATH=%PATH%;pathToCompilerBindFolder` where you have to replace `pathToCompilerBindFolder` with the path to the `bin` folder of your installed compiler. For example if you have installed mingw64 to `C:\mingw64` then the command will look like this:
`set PATH=%PATH%;C:\mingw64` 
press <kbd>enter</kbd>. You can check if everything worked by typing `echo %PATH%` and pressing enter. There should be shown a lot paths and at the end there should be the path to your compiler.
* Go to the extraction direcotry of the wxWidgets source code by using the cd command. For example if you have extracted wxWidgets to `g:\wxWidgets` then type `cd g:\wxWidgets\build\msw`

## Building wxWidgets
* You should be in the msw build folder of wxWidgets. Now you can build wxWidgets by typing:
`mingw32-make.exe -fmakefile.gcc  BUILD=debug MONOLTIHIC=1 SHARED=1` and pressing <kbd>enter</kbd>. This can take quite some time to finish. Go drink a coffee :). If you have a multicore machine you can add `-jn` where n is the number of your cores to speed up the process. So if you have 4 cpu cores the command line should be:
`mingw32-make.exe -j4 -fmakefile.gcc  BUILD=debug MONOLTIHIC=1 SHARED=1`
**NOTE:** this will build the debug version of wxWidgets. It takes some more space, but allows to give good feedback to the forum.


## Building wxWidgets trunk
* If you want to build the latest wxWidgets trunk: Download the source from github by making a swallow clone:
`git clone --depth 1 https://github.com/wxWidgets/wxWidgets.git`
* init submodules:
`git submodule update --init`
* copy the file `include/wx/msw/setup0.h` to `include/wx/msw/setup.h`
* You should be in the msw build folder of wxWidgets.
* Now you can build wxWidgets by typing:
`mingw32-make.exe -fmakefile.gcc  BUILD=debug MONOLTIHIC=1 SHARED=1` and pressing <kbd>enter</kbd>. This can take quite some time to finish. Go drink a coffee :). If you have a multicore machine you can add `-jn` where n is the number of your cores to speed up the process. So if you have 4 cpu cores the command line should be:
`mingw32-make.exe -j4 -fmakefile.gcc  BUILD=debug MONOLTIHIC=1 SHARED=1`
**NOTE:** If you get some error about wx/setup.h not found if you use -j option: There is a bug in the makefile. You have to start the compilation without the -j option. After some time you can stop the compilation with <kbd>ctrl</kbd>+<kbd>C</kbd> and resume it with the -j command..
**NOTE:** this will build the debug version of wxWidgets. It takes some more space, but allows to give good feedback to the forum.

