# Key to Success

Collect all the keys to succeed in this 2D platformer inspired by Manic Miner.

- Install FreeBSD build dependencies:
```sh
su -l root -c "pkg update && pkg install git llvm gmake cmake pkgconf glew \
libGLU mesa-libs libogg libvorbis vorbis-tools libmodplug libX11 libXrandr \
libXinerama glm libinotify libffi sdl2 sdl2_mixer"
```

- Build source and launch on FreeBSD:
```sh
git clone https://github.com/samuelvenable/k2s && cd k2s && gmake && out/k2s
```
