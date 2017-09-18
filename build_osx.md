OS X Build Instructions
===============================

1. Install XCode and its command line tools by following the instructions here: https://guide.macports.org/#installing.xcode. 
   In OS X 10.11 (El Capitan) and newer, you will be prompted to install developer tools when running a devloper command in the terminal. This step may not be needed.


2. Install Homebrew by following the instructions here: http://brew.sh/

3. Initialize Homebrew:
   ```
   brew doctor
   brew update
   ```

4. Install dependencies:
   ```
   brew install boost cmake git openssl autoconf automake 
   brew link --force openssl 
   ```
   4.1 openssl inc/lib path may need pass to CMake command.
   4.2 currently fc lib requires boost <= 1.60, so if boost is newer you need to force install older ones.
   http://bitsharestalk.org/index.php?topic=23579.0
   https://steemit.com/bitshares/@crasch/installing-bitshares-graphene-from-source-on-mac-os-x-yosemite-10-5-5

5. *Optional.* To support importing Bitcoin wallet files:
   ```
   brew install berkeley-db
   ```

6. *Optional.* To use TCMalloc in LevelDB:
   ```
   brew install google-perftools
   ```

   Install LibTool

   ```
   brew install libtool
   ```

6.5 Dependency on curl
   ```
   brew install curl
   ```

7. Clone the ledger repository:
   ```
   git clone https://github.com/artwook/ledger.git
   cd ledger
   ```

8. Build BitShares:
   ```
   git submodule update --init --recursive
   cmake .
   make
   ````
   
   In OSX 10.11(EI Capitan) and newer, you will be prompted with warning when force linking openssl. In this case, if openssl are installed using brew, cmake using 
   ```
   cmake -DOPENSSL_ROOT_DIR=/usr/local/opt/openssl -DOPENSSL_LIBRARIES=/usr/local/opt/openssl/lib .
   ```
   
   Optional, to embed genesis data into compiled binaries
   ```
   cmake -DGRAPHENE_EGENESIS_JSON=PATH_TO_GENESIS.json .
   ```
      
   For Developing, Sugguest to enable CMake Definition of GRAPHENE_DISABLE_UNITY_BUILD to disable unity build, it will help with text searching in Xcode. 
   ```
   cmake -G Xcode -DGRAPHENE_DISABLE_UNITY_BUILD=true -DOPENSSL_ROOT_DIR=/usr/local/opt/openssl -DOPENSSL_LIBRARIES=/usr/local/opt/openssl/lib .
   ```

   the latest boost package conflicts with this version of graphene. If you try to build with the last boost package, you get compile error

    Try to install boost under 1.60:

    ```
    brew install boost@1.60
    ```

    ```
    This formula is keg-only, which means it was not symlinked into /usr/local,
    because this is an alternate version of another formula.

    For compilers to find this software you may need to set:
        LDFLAGS:  -L/usr/local/opt/boost@1.60/lib
        CPPFLAGS: -I/usr/local/opt/boost@1.60/include
    ```

    ```
    cmake -DOPENSSL_ROOT_DIR=/usr/local/opt/openssl -DOPENSSL_LIBRARIES=/usr/local/opt/openssl/lib -DBOOST_LIBRARYDIR=/usr/local/opt/boost@1.60/lib -DBOOST_ROOT=/usr/local/opt/boost@1.60 ../cpp-play2/
    ```