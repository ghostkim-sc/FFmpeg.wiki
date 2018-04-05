I want to do some personal projects with ffplay and my current development system is a Windows system. Ubuntu is also installed in the system, but I'm too lazy to switch to Ubuntu for my projects. So I just want to build / modify ffmpeg in Windows.

Windows support is basically described in https://trac.ffmpeg.org/wiki/CompilationGuide/MSVC and https://trac.ffmpeg.org/wiki/CompilationGuide/WinRT, but they're not saying about ffplay. I also followed a direction described in https://blog.csdn.net/qq_36113711/article/details/72778496 (I had to run google translate), but it didn't work for me. Building was successful, but ffplay crashed while playing a video.

Here's what I did in order to build & run **ffplay** in **Windows 10** and **Visual Studio** 2017 community.

### 1. My configuraiton
Windows 10 version 1709
Visual Studio 1709
FFMpeg 3.4
SDL 2.0.8

### 2. Download msys2
Download from http://repo.msys2.org/distrib/x86_64/msys2-x86_64-20161025.exe and install it on a local path. I installed to c:\msys2.

### 3. Download ffmpeg 3.4
git clone or download ffmpeg 3.4 from https://github.com/ghostkim-sc/FFmpeg or https://github.com/FFmpeg/FFmpeg








