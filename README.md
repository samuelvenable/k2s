# Key to Success

Collect all the keys to succeed in this 2D platformer inspired by Manic Miner.

Install FreeBSD build dependencies:
```sh
sudo pkg update && \
sudo pkg install git \
llvm gmake cmake pkgconf \
glew libGLU mesa-libs \
libogg libvorbis vorbis-tools \
libmodplug dumb libX11 libXrandr \
libXinerama libffi sdl2 sdl2_mixer
```

Build source and install on FreeBSD:
```sh
git clone https://github.com/samuelvenable/k2s && \
cd k2s && gmake && sudo install k2s /usr/local/bin && \
sudo install k2s.res /usr/local/bin
```
