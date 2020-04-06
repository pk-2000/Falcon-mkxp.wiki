Instructions on how to buid it on a debian-live-10.3.0-amd64-xfce.iso
(an updated+modified guide of "Compiling MKXP on Ubuntu" https://docs.google.com/document/d/1xBHq2qccczn1ZcG4uc3DDGHhK0YxfmxI9TNRqjBLzFw/edit

Usefull links for cross compiling
https://stackoverflow.com/questions/14170590/building-qt-5-on-linux-for-windows/14170591#14170591
https://stackoverflow.com/questions/10934683/how-do-i-configure-qt-for-cross-compilation-from-linux-to-windows-target

https://mxe.cc/#tutorial

--------------------------------------------------------------------
Step 1: Install Packaged Libraries
		 ___             ___
		|___XFCE Terminal___|
sudo apt-get install libjpeg62-turbo-dev libboost-all-dev libsigc++-2.0-dev libopenal-dev libvorbisfile3 libpng-dev libvorbis-dev libfreetype6-dev libpixman-1-dev libgl1-mesa-dev libxext-dev zlib1g-dev mesa-common-dev g++ cmake mercurial git automake libtool wget
		 ___________________
		|___________________|

Step 2.1 PysFS
Download and install the latest source:

		 ___             ___
		|___XFCE Terminal___|
mkdir ~/source
cd ~/source
hg clone http://hg.icculus.org/icculus/physfs/
cd physfs
mkdir build && cd build
cmake ..
make
sudo make install
		 ___________________
		|___________________|

Step 2.2: SDL2
We need to patch this, but it's easy:

		 ___             ___
		|___XFCE Terminal___|
cd ~/source
hg clone http://hg.libsdl.org/SDL
cd SDL
		 ___________________
		|___________________|

Now, open src/video/SDL_video.c in a text editor, and change the following (~line
1220) from:
#define CREATE_FLAGS \
(SDL_WINDOW_OPENGL | SDL_WINDOW_BORDERLESS | SDL_WINDOW_RESIZABLE |
SDL_WINDOW_ALLOW_HIGHDPI)
to:
#define CREATE_FLAGS \
(SDL_WINDOW_OPENGL | SDL_WINDOW_BORDERLESS | SDL_WINDOW_RESIZABLE |
SDL_WINDOW_ALLOW_HIGHDPI | SDL_WINDOW_INPUT_FOCUS)
Now, continue building:

		 ___             ___
		|___XFCE Terminal___|
cd ~/source/SDL/
./autogen.sh
./configure
make
sudo make install
		 ___________________
		|___________________|
Step 2.3: SDL2_image
We are installing SDL_image/ttf from source. In theory, you could use your package
manager's version, but you'd likely pull in SDL2 as a dependency (and then have 2
versions of SDL2 on your system, which is confusing). Anyway, installing from source is
easy:

		 ___             ___
		|___XFCE Terminal___|
cd ~/source
hg clone http://hg.libsdl.org/SDL_image/
cd SDL_image
./autogen.sh
./configure --enable-jpg-shared=no --enable-png-shared=no
make
sudo make install
		 ___________________
		|___________________|

Step 2.4: SDL2_ttf
Download and install the latest source:
		 ___             ___
		|___XFCE Terminal___|
cd ~/source
hg clone http://hg.libsdl.org/SDL_ttf/
cd SDL_ttf
./autogen.sh
./configure
make
sudo make install
		 ___________________
		|___________________|

Step 2.4: SDL_sound
Ancurio has prepared a patched version of SDL_sound, so this step is also easy:

		 ___             ___
		|___XFCE Terminal___|
cd ~/source
git clone https://github.com/Ancurio/SDL_sound.git
cd SDL_sound
./bootstrap
./configure
make
sudo make install
		 ___________________
		|___________________|
Step 3: Latest Source, Patched
These libraries get harder. You need to patch the latest source, but the latest source
might not work with your patch. Expect some head banging.


Step 3.2: Ruby 2.X
We need to patch Ruby because we need zlib enabled by default (since RGSS includes
it by default). Please see the mkxp front page for the current version of ruby. I'm
using 2.2.2 in this example, since that's what I use in my build.

		 ___             ___
		|___XFCE Terminal___|
cd ~/source
wget https://cache.ruby-lang.org/pub/ruby/2.1/ruby-2.1.10.tar.gz
tar xvf ruby-2.1.10.tar.gz
cd ruby-2.1.10/
		 ___________________
		|___________________|
		
At this point, we're at an impasse: the patch was prepared for ruby 2.1, so we can't
automatically apply it. So, we have to do it manually. Change the following files:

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

We are now set to continue building ruby.
NOTE: I had trouble building ruby as a shared library, so instead I built the static
library and linked it into mkxp statically. This has no negative effect except to
increase the size of the mkxp binary.
Update: ​ Ancurio suggests passing " ​ --enable-shared" to ./configure in order to build
ruby as a shared library. This caused me to have problems building mkxp. So for now
this guide will use a static version of ruby.
Now continue compiling:

		 ___             ___
		|___XFCE Terminal___|
./configure
make
sudo make install
		 ___________________
		|___________________|

Step 4: mkxp
First, get the latest source:

		 ___             ___
		|___XFCE Terminal___|
cd ~/source
git clone https://github.com/Ancurio/mkxp.git
cd mkxp
		 ___________________
		|___________________|

Now we need to edit some files:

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

		 ___             ___
		|___XFCE Terminal___|
cd ~/source/mkxp
mkdir build && cd build
cmake ..
make
		 ___________________
		|___________________|

Step 4.1: Running mkxp
Copy mkxp into your Project directory (e.g., the same place that contains Game.ini).
(It will be located in ~/source/mkxp/build/mkxp.bin.x86_64, or a slightly different
name for the 32-bit build). Then, in a terminal, cd to that directory and run it. For
example:
		 ___             ___
		|___XFCE Terminal___|
cd ~/Documents/
mkdir MyGame && cd MyGame
cp ~/source/mkxp/build/mkxp.bin.x86_64 ~/Documents/MyGame/
cd ~/Documents/MyGame/
./mkxp.bin/x86_64
		 ___________________
		|___________________|

Step 4.2: Deploying
If you want to deploy your mkxp binary, you'll have to ship some of your libraries. The
minimal set of libraries is the ones you built from source, but you might as well ship
some of the others as well.
First, let's set up the library directory:
		 ___             ___
		|___XFCE Terminal___|
cd ~/Documents/MyGame/
mkdir lib64
export DESTDIR=~/Documents/MyGame/lib64/
		 ___________________
		|___________________|
		
Next, let's copy the libraries we built, since it definitely won't work without these:

		 ___             ___
		|___XFCE Terminal___|
cd /usr/local/lib/
cp libphysfs.so.1 $DESTDIR
cp libSDL2-2.0.so.0 $DESTDIR
cp libSDL2_image-2.0.so.0 $DESTDIR
cp libSDL2_ttf-2.0.so.0 $DESTDIR
cp libSDL_sound-1.0.so.1 $DESTDIR
		 ___________________
		|___________________|
		
If you're distributing your game on Steam, or if you don't want the user to have to run
"apt-get" to install packages, you will also want to copy the system libraries you
installed:

		 ___             ___
		|___XFCE Terminal___|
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
		 ___________________
		|___________________|
		
Finally, because I am OCD about this:
chmod a-x $DESTDIR/*
That's it! You should be able to zip your game directory and distribute it to friends,
relatives, and customers!


