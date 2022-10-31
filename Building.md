# Supported compilers
To compile GreekBot, supported compilers are:
- MSVC
- Clang version 14 or later

The following compilers are **not** supported:
- GCC (Initializer list bug)
- Apple Clang (no support for C++20 coroutines)
# On Windows
TBA
# On macOS
The easiest way to install dependencies in **macOS** is with [Homebrew](https://brew.sh)
```
brew install boost
brew install openssl
brew install sqlite3
```
**Apple Clang** and **gcc** are __*not*__ supported, so to compile use **LLVM Clang**
```
brew install llvm
```
# On Raspberry Pi
Because **GreekBot** uses new C++ features and libraries, it is recommended to use **Ubuntu** whose packages are more up-to-date. Debian based distros are likely to offer older versions of packages that are incompatible with GreekBot and make building more difficult.

In the case of **Ubuntu**, dependencies can be obtained through **apt**:
```
sudo apt install libssl-dev libsqlite3-dev zlib1g-dev
```
At the time of writing, the latest version of Boost is old enough to not include the required **Boost.JSON** library, so that will have to be built manually. To install:
- Download the latest version of Boost from https://www.boost.org
- `cd` to the root folder of the archive and run:
```
./bootstrap.sh --with-libraries=json
sudo ./b2 install
```