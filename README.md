# mulle-rbtree-debug

#### 🍫 mulle-rbtree-debug organizes data in a red/black tree

This is debugging code for [mulle-rbtree](//github.com/mulle-c/mulle-rbtree)
and used mulle-fprintf, therefore residing in mulle-core.



| Release Version                                       | Release Notes  | AI Documentation
|-------------------------------------------------------|----------------|---------------
| ![Mulle kybernetiK tag](https://img.shields.io/github/tag/mulle-core/mulle-rbtree-debug.svg) ![standard: C11](pix/c11.svg) ![apis: ansi](pix/apis-ansi.svg) ![memory: allocator](pix/memory-allocator.svg) ![threads: singlethreaded](pix/thread-singlethreaded.svg) [![Build Status](https://github.com/mulle-core/mulle-rbtree-debug/workflows/CI/badge.svg)](//github.com/mulle-core/mulle-rbtree-debug/actions) | [RELEASENOTES](RELEASENOTES.md) | [DeepWiki for mulle-rbtree-debug](https://deepwiki.com/mulle-core/mulle-rbtree-debug)




## Documentation & Guides

* [API Summary](asset/dox/api/toc)




### You are here

![Overview](overview.dot.svg)





## Add

mulle-rbtree-debug is a component of the [mulle-core](//github.com/mulle-core/mulle-core) library. So in your code include the mulle-core umbrella header:

``` c
#include <mulle-core/mulle-core.h>
```

### Add mulle-core to a cmake project

Add mulle-core to your `CMakeLists.txt` with
[FetchContent](https://cmake.org/cmake/help/latest/module/FetchContent.html):

``` cmake
include( FetchContent)

set( MULLE__CORE_TAG "master" CACHE STRING "branch or tag to fetch mulle-core from")

FetchContent_Declare( MULLE__CORE
   GIT_REPOSITORY https://github.com/mulle-core/mulle-core.git
   GIT_TAG        "${MULLE__CORE_TAG}")
FetchContent_MakeAvailable( MULLE__CORE)

target_link_libraries( ${PROJECT_NAME} PRIVATE mulle-core)
```


### Add mulle-core to a mulle-sde project

``` sh
mulle-sde add github:mulle-core/mulle-core
```

### Embed mulle-rbtree-debug with clib

``` sh
clib install --out src mulle-core/mulle-rbtree-debug
```

Append `src` to your include path (e.g. add `-isystem src`  to your `CFLAGS`)
and compile all the sources that were downloaded.

## Install

Use [mulle-sde](https://mulle-sde.github.io/) to build and install mulle-rbtree-debug and all dependencies:

``` sh
mulle-sde install --prefix /usr/local \
   https://github.com/mulle-core/mulle-rbtree-debug/archive/latest.tar.gz
```

### Manual Installation

Install the requirements:

| Requirements                                 | Description
|----------------------------------------------|-----------------------
| [mulle-rbtree](https://github.com/mulle-c/mulle-rbtree)             | 🍫 mulle-rbtree organizes data in a red/black tree
| [mulle-fprintf](https://github.com/mulle-core/mulle-fprintf)             | 🔢 mulle-fprintf marries mulle-sprintf to stdio.h

Download the latest [tar](https://github.com/mulle-core/mulle-rbtree-debug/archive/refs/tags/latest.tar.gz) or [zip](https://github.com/mulle-core/mulle-rbtree-debug/archive/refs/tags/latest.zip) archive and unpack it.

Install **mulle-rbtree-debug** into `/usr/local` with [cmake](https://cmake.org):

``` sh
PREFIX_DIR="/usr/local"
cmake -B build                               \
      -DMULLE_SDK_PATH="${PREFIX_DIR}"       \
      -DCMAKE_INSTALL_PREFIX="${PREFIX_DIR}" \
      -DCMAKE_PREFIX_PATH="${PREFIX_DIR}"    \
      -DCMAKE_BUILD_TYPE=Release &&
cmake --build build --config Release &&
cmake --install build --config Release
```


## Author

[Nat!](https://mulle-kybernetik.com/weblog) for Mulle kybernetiK  



