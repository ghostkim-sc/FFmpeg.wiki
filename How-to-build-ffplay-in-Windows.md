I want to do some personal projects with ffplay and my current development system is a Windows system. Ubuntu is also installed in the system, but I'm too lazy to switch to Ubuntu for my projects. So I just want to build / modify ffmpeg in Windows.

Windows support is basically described in https://trac.ffmpeg.org/wiki/CompilationGuide/MSVC and https://trac.ffmpeg.org/wiki/CompilationGuide/WinRT, but they're not saying about ffplay. I also followed a direction described in https://blog.csdn.net/qq_36113711/article/details/72778496 (I had to run google translate), but it didn't work for me. Building was successful, but ffplay crashed while playing a video.

Here's what I did in order to build & run **ffplay** in **Windows 10** and **Visual Studio** 2017 community.

### 1. My configuraiton
* Windows 10 x64 ver 1709
* Visual Studio Community 2017 (version 15.6.4)
* FFMpeg 3.4
* SDL 2.0.8

### 2. Download msys2
Download from http://repo.msys2.org/distrib/x86_64/msys2-x86_64-20161025.exe and install it on a local path. I installed to c:\msys64.

### 3. Set up msys2
* Open shell by clicking c:\msys64\msys2_shell.cmd
* Install make by 'pacman -S make'
* Install gcc by 'pacman -S gcc'
* Install perl by 'pacman -S perl'
* Install diffutils by 'pacman -S diffutils'
* Download yasm from http://www.tortall.net/projects/yasm/releases/yasm-1.3.0-win64.exe and copy it to c:\msys64\usr\bin\yasm.exe
* Rename c:\msys64\usr\bin\link.exe to avoid conflict with Visual Studio's link.exe.

### 4. Download ffmpeg 3.4
git clone or download ffmpeg 3.4 from https://github.com/ghostkim-sc/FFmpeg or https://github.com/FFmpeg/FFmpeg

### 5. Download SDL 2.0.8 
* Download from https://www.libsdl.org/release/SDL2-2.0.8.zip 
* I want to build SDL2 with VS, so go to 'VisualC' folder and open SDL.sln file with VS and build all projs. Don't forget to choose 'Platform=x64' since I want to build x64 ffmpeg.
* After building is done, copy SDL2test.lib, SDL2man.lib, and SDL2.lib to C:\msys64\usr\lib. Copy SDL2.dll to c:\msys64\usr\bin.
* Copy all files in include folder to C:\msys64\usr\include\SDL2. 
* ffmpeg's configure file checks the system's SDL2 configuration using sdl-config shell script. So you should put sdl-config to c:\msys64\usr\bin but SDL2's VS build doesn't generate it.
* Here's an easy trick. Download & extract https://www.libsdl.org/release/SDL2-devel-2.0.8-mingw.tar.gz and then copy bin\sdl-config to c:\msys64\usr\bin.
* Modify sdl-config as we want. <br>
`prefix=/usr/local/x86_64-w64-mingw32` --> `prefix=/usr`<br>
`--cflags) echo -I${prefix}/include/SDL2  -Dmain=SDL_main` --> `--cflags) echo -I${prefix}/include/SDL2`<br>
`--libs) echo -L${exec_prefix}/lib  -lmingw32 -lSDL2main -lSDL2  -mwindows` --> <br>`--libs) echo -L${exec_prefix}/lib -lSDL2main -lSDL2  -mwindows`

### 6. Let's build
* Go to C:\ProgramData\Microsoft\Windows\Start Menu\Programs\Visual Studio 2017\Visual Studio Tools\VC and run 'x64 Native Tools Command Prompt for VS 2017'. It will open a command prompt.
* From that, run c:\msys64\msys2_shell.cmd. Then in the msys shell, I don't need to set VS's lib path. check by 'echo $LIBPATH'
* Set PATH for VS's tools <br>
  `$ export PATH=/c/Program\ Files\ \(x86\)/Microsoft\ Visual\ Studio/2017/Community/VC/Tools/MSVC/14.13.26128/bin/Hostx64/x64:$PATH`
* Go to ffmpeg path
* mkdir output. cd output.
* ../configure --toolchain=msvc --prefix=../build
* make -j 8
* make install. <b>../build/bin should have ffplay.exe if you don't have any errors.







