ifndef PKG-CONFIG
	PKG-CONFIG := pkg-config
endif

SOURCES += $(wildcard Platforms/SDL/*.cpp) Platforms/General/POSIX/Utility.cpp
override CFLAGS += -DENIGMA_PLATFORM_SDL
override CXXFLAGS += -DENIGMA_PLATFORM_SDL
