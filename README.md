# StateOS
  [![](https://img.shields.io/github/release/stateos/StateOS.svg?style=flat-square&logo)](https://github.com/stateos/StateOS/releases)
  [![](https://img.shields.io/github/license/stateos/StateOS.svg?style=flat-square&logo)](https://opensource.org/licenses/MIT)
  [![](https://github.com/stateos/StateOS/actions/workflows/test.yml/badge.svg)](https://github.com/stateos/StateOS/actions/workflows/test.yml)
  [![](https://github.com/stateos/StateOS/actions/workflows/docs.yml/badge.svg)](https://stateos.github.io/StateOS/)

Free, extremely simple and very fast real-time operating system (RTOS) designed for deeply embedded applications.
Target: ARM Cortex-M, STM8, x86_64.
It was inspired by the concept of a state machine.
Procedure executed by the task (task state) doesn't have to be noreturn-type.
It will be executed into an infinite loop.
There's a dedicated function for immediate change the task state.

### Documentation

The API is documented in the header files, the documentation generated with doxygen is available on [GitHub Pages](https://stateos.github.io/StateOS/).
How to port the system to another processor, compiler or device is described in [Porting StateOS](https://stateos.github.io/StateOS/porting.html).

### Getting started

Clone the repository with the submodule `common` (kernel, ports, startup code, CMSIS, build scripts):

```
git clone --recursive https://github.com/stateos/StateOS.git
```

- `include/osconfig.h`: configuration of the kernel
- `src/main.cpp`: the application (`src/main.c` in C)
- `examples`: complete programs that show the use of every object, in C and C++
- `stdc++`: examples of the C++ thread support library
- `test`: unit tests of the kernel

The project is built for the STM32F4-Discovery board:

- make: `make -f makefile.gnucc` (or `makefile.clang`, `makefile.armcc`, `makefile.iarcc`, `makefile.csmcc`)
- CMake: `cmake -S . -B build -G Ninja` and `cmake --build build`

Another board is selected in the makefile (`include $(COMMON)/stateos/make/<board>/makefile.<compiler>`) or in `CMakeLists.txt` (`CMAKE_TOOLCHAIN_FILE`);
the supported boards are in `common/stateos/make` and `common/stateos/cmake`.

### Features

- kernel can operate in preemptive or cooperative mode
- kernel can operate with 16, 32 or 64-bit timer counter
- kernel can operate in tick-less mode
- implemented basic protection using MPU (use nullptr, stack overflow)
- implemented functions for asynchronous communication with unmasked interrupt handlers
- spin locks
- once flags
- events
- signals with protection mask
- flags (any, all, new)
- barriers
- semaphores (binary, limited, counting)
- mutexes with configurable type, protocol and robustness
- condition variables
- read/write locks
- memory pools
- raw buffers
- message queues
- mailbox queues
- event queues
- job queues
- timers (one-shot, periodic)
- hierarchical state machine
- c++ wrapper
- support for std::thread
- [API documentation](https://stateos.github.io/StateOS/) generated with doxygen from the header files
- examples and templates are in separate repositories on [GitHub](https://github.com/stateos)
- archival releases on [sourceforge](https://sourceforge.net/projects/stateos)

### Supported stdc++ features

- std::thread, std::jthread, std::stop_callback, std::this_thread, ...
- std::mutex, std::shared_mutex, std::condition_variable, ...
- std::binary_semaphore, std::counting_semaphore, ...
- std::lock_guard, std::unique_lock, std::shared_lock, ...
- std::future, std::promise, std::async, ...
- std::barrier, std::latch, ...
- std::chrono, ...
- thread local storage (thread_local)
- and more ...

The C++ thread support library is available with GCC (libstdc++), through the emulation in `common/stateos/stdc++`.
Atomic read-modify-write operations (`std::atomic`, `std::atomic_flag`) and the classes that use them (futures, `std::jthread`, `std::stop_token`, `std::stop_callback`)
need the atomic instructions of the target core or the `__atomic_*` functions of the toolchain:
the Arm GNU Toolchain has no `__atomic_*` functions for Cortex-M0/M0+ (armv6-m), so they do not link there.

### Targets

- ARM Cortex-M0(+), M3, M4(F), M7: compilers armcc, clang, csmcc, gnucc, iarcc
- STM8: compilers csmc, iarc, sdcc
- x86_64 (PC: Linux, Windows): compiler gcc, for testing purposes; preemptive mode on Linux and Windows 11

### License

This project is licensed under the terms of the [MIT License (MIT)](https://opensource.org/licenses/MIT).
