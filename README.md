# Key to Success

Collect all the keys to succeed in this 2D platformer inspired by Manic Miner.

Install FreeBSD build dependencies:
```sh
su -l root -c "pkg update && pkg install git llvm gmake cmake pkgconf glew \
libGLU mesa-libs libogg libvorbis vorbis-tools libmodplug libX11 libXrandr \
libXinerama libffi sdl2 sdl2_mixer"
```

Build source and install on FreeBSD:
```sh
git clone https://github.com/samuelvenable/k2s && cd k2s && gmake && su -l \
root -c "install out/k2s /usr/local/bin; install out/k2s.res /usr/local/bin"
```
