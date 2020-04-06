Instructions on how to buid it on a debian-live-10.3.0-amd64-xfce.iso
(an updated guide of "Compiling MKXP on Ubuntu" https://docs.google.com/document/d/1xBHq2qccczn1ZcG4uc3DDGHhK0YxfmxI9TNRqjBLzFw/edit
Usefull links for cross compiling
https://stackoverflow.com/questions/14170590/building-qt-5-on-linux-for-windows/14170591#14170591
https://stackoverflow.com/questions/10934683/how-do-i-configure-qt-for-cross-compilation-from-linux-to-windows-target

https://mxe.cc/#tutorial

--------------------------------------------------------------------
Step 1: Install Packaged Libraries & download and install the latest source:
		 ___             ___
		|___XFCE Terminal___|
sudo apt-get update
sudo apt-get install libjpeg62-turbo-dev libboost-all-dev libsigc++-2.0-dev libopenal-dev libvorbisfile3 libpng-dev libvorbis-dev libfreetype6-dev libpixman-1-dev libgl1-mesa-dev libxext-dev zlib1g-dev mesa-common-dev g++ cmake mercurial git automake libtool wget
hg clone http://hg.icculus.org/icculus/physfs/
hg clone http://hg.libsdl.org/SDL
hg clone http://hg.libsdl.org/SDL_image/
hg clone http://hg.libsdl.org/SDL_ttf/
git clone https://github.com/Ancurio/SDL_sound.git
wget https://cache.ruby-lang.org/pub/ruby/2.1/ruby-2.1.10.tar.gz
tar xvf ruby-2.1.10.tar.gz
git clone https://github.com/Ancurio/mkxp.git
		 ___________________
		|___________________|


Step 2: Modify the necessary files
___________SDL2___________________
We need to patch this, but it's easy:		
Go to "/Sources/SDL/" and open src/video/SDL_video.c in a text editor, and change the following (~line
1220) from:
#define CREATE_FLAGS \
(SDL_WINDOW_OPENGL | SDL_WINDOW_BORDERLESS | SDL_WINDOW_RESIZABLE |
SDL_WINDOW_ALLOW_HIGHDPI)
to:
#define CREATE_FLAGS \
(SDL_WINDOW_OPENGL | SDL_WINDOW_BORDERLESS | SDL_WINDOW_RESIZABLE |
SDL_WINDOW_ALLOW_HIGHDPI | SDL_WINDOW_INPUT_FOCUS)

___________Ruby 2.1.10____________
We need to patch Ruby because we need zlib enabled by default (since RGSS includes
it by default). Please see the mkxp front page for the current version of ruby. I'm
using 2.2.2 in this example, since that's what I use in my build.
At this point, we're at an impasse: the patch was prepared for ruby 2.1, so we can't
automatically apply it. So, we have to do it manually.
Go to "/Sources/Ruby 2.1.10/" 
Change the following files:

common.mk
Find:
vm_trace.$(OBJEXT) \
thread.$(OBJEXT) \
cont.$(OBJEXT) \
$(BUILTIN_ENCOBJS) \
$(BUILTIN_TRANSOBJS) \
$(MISSING)
Change to:
vm_trace.$(OBJEXT) \
thread.$(OBJEXT) \
cont.$(OBJEXT) \
ext/zlib/zlib.$(OBJEXT) \
$(BUILTIN_ENCOBJS) \
$(BUILTIN_TRANSOBJS) \
$(MISSING)

configure
Find:
{ # environment section
Change to:
LIBS="$LIBS -lz"
{ # environment section

configure.in
Find:
{ # environment section
Change to:
LIBS="$LIBS -lz"
{ # environment section

inits.c
Find:
CALL(Complex);
CALL(version);
CALL(vm_trace);
Change to:
CALL(Complex);
CALL(version);
CALL(vm_trace);
CALL(zlib);

______________mkxp____________
Go to "/Sources/mkxp/" 
we need to edit some files:

CMakeLists.txt
change:
set(MRIVERSION "2.1" CACHE STRING "Version of MRI to link with")
to:
set(MRIVERSION "​ 2.2​ " CACHE STRING "Version of MRI to link with")
...or whatever ruby version you're using.
Also change:

CMakeLists.txt
...in target_link_libraries(), find:
${PLATFORM_LIBRARIES}
...and change it to:
${PLATFORM_LIBRARIES}
/usr/local/lib/libruby-static.a


Step 3: We are now set to finish compiling, installing the dependencies and building our package. 

		 ___             ___
		|___XFCE Terminal___|
cd ~/source/physfs
mkdir build && cd build
cmake ..
make
sudo make install
cd ~/source/SDL
./autogen.sh
./configure
make
sudo make install
cd ~/source/SDL_image
./autogen.sh
./configure --enable-jpg-shared=no --enable-png-shared=no
make
sudo make install
cd ~/source/SDL_ttf
./autogen.sh
./configure
make
sudo make install
cd ~/source/SDL_sound
./bootstrap
./configure
make
sudo make install
cd ~/source/ruby-2.1.10
./configure
make
sudo make install
cd ~/source/mkxp
mkdir build && cd build
cmake ..
make
cd ~/Documents/
mkdir MyGame && cd MyGame
cp ~/source/mkxp/build/mkxp.bin.x86_64 ~/Documents/MyGame/
cd ~/Documents/MyGame/
mkdir lib64
export DESTDIR=~/Documents/MyGame/lib64/
cd /usr/local/lib/
cp libphysfs.so.1 $DESTDIR
cp libSDL2-2.0.so.0 $DESTDIR
cp libSDL2_image-2.0.so.0 $DESTDIR
cp libSDL2_ttf-2.0.so.0 $DESTDIR
cp libSDL_sound-1.0.so.1 $DESTDIR
cd /usr/lib/x86_64-linux-gnu/
cp libboost_program_options.so $DESTDIR
cp libfreetype.so $DESTDIR
cp libjpeg.so.62 $DESTDIR
cp libogg.so $DESTDIR
cp libopenal.so $DESTDIR
cp libpixman-1.so $DESTDIR
cp libpng16.so $DESTDIR
cp libsigc-2.0.so $DESTDIR
cp libvorbisfile.so $DESTDIR
cp libvorbis.so $DESTDIR
cp libz.so $DESTDIR
chmod a-x $DESTDIR/*
		 ___________________
		|___________________|

Go to "/Documents/MyGame/lib64/" and change the name of "libboost_program_options.so" to "libboost_program_options.so.1.67.0".

That's it! You should be able to zip your game directory and distribute it to friends,
relatives, and customers!


