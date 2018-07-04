# Building Istio Proxy

The instructions provided below specify the steps to build [Istio Proxy](https://github.com/istio/proxy) version 1.0.0-snapshot.0 on Linux on IBM Z for following distributions:
* RHEL (7.3, 7.4, 7.5)
* SLES (12 SP3)
* Ubuntu (16.04, 18.04)

_**General Notes:**_ 	 
  * _When following the steps below please use a standard permission user unless otherwise specified._

  * _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._


## Step 1: Building Istio Proxy
#### 1.1) Install dependencies
* RHEL (7.3, 7.4)
   
	```
	sudo yum install -y git java-1.8.0-openjdk-1.8.0.151-5.b12.el7_4 java-1.8.0-openjdk-devel-1.8.0.151-5.b12.el7_4 zip gcc-c++ unzip python libtool automake cmake golang curl wget gcc vim patch binutils-devel bzip2 make
	```

	* Build GCC  6.3.0:  

		```bash
		cd /<source_root>/
		wget ftp://gcc.gnu.org/pub/gcc/releases/gcc-6.3.0/gcc-6.3.0.tar.gz  
		tar -xvzf gcc-6.3.0.tar.gz  
		cd gcc-6.3.0/  
		./contrib/download_prerequisites  
		cd /<source_root>/  
		mkdir gcc_build  
		cd gcc_build/  
		../gcc-6.3.0/configure --prefix="/opt/gcc" --enable-shared --with-system-zlib --enable-threads=posix --enable-__cxa_atexit --enable-checking --enable-gnu-indirect-function --enable-languages="c,c++" --disable-bootstrap --disable-multilib  
		make  
		sudo make install  
		export PATH=/opt/gcc/bin:$PATH  
		sudo ln -sf /opt/gcc/bin/gcc /usr/bin/gcc
		export C_INCLUDE_PATH=/opt/gcc/lib/gcc/s390x-ibm-linux-gnu/6.3.0/include  
		export CPLUS_INCLUDE_PATH=/opt/gcc/lib/gcc/s390x-ibm-linux-gnu/6.3.0/include
		sudo ln -sf /opt/gcc/lib64/libstdc++.so.6.0.22 /lib64/libstdc++.so.6
		export LD_LIBRARY_PATH='/opt/gcc/$LIB'
		```	

* SLES (12 SP3)
   
	```
	sudo zypper install -y java-1_8_0-openjdk java-1_8_0-openjdk-devel wget git pkg-config zip unzip python libtool automake cmake zlib-devel gcc6 gcc6-c++ binutils-devel patch which
	sudo ln -s /usr/bin/gcc-6 /usr/bin/gcc
	sudo ln -s /usr/bin/g++-6 /usr/bin/g++
	sudo ln -s /usr/bin/gcc /usr/bin/cc
	```

	* Install Go: Instructions for building Go can be found [here](https://github.com/linux-on-ibm-z/docs/wiki/Building-Go).		

* Ubuntu 16.04
   
	```
	sudo apt-get update
	sudo apt-get install -y git openjdk-8-jdk pkg-config zip g++ zlib1g-dev unzip python libtool automake cmake golang-1.9 curl wget build-essential realpath
	```
	
* Ubuntu 18.04
   
	```
	sudo apt-get update
	sudo apt-get install -y git openjdk-8-jdk pkg-config zip zlib1g-dev unzip python libtool automake cmake golang-1.9 curl wget build-essential rsync clang g++-6 libgtk2.0-0
	sudo rm -rf /usr/bin/gcc /usr/bin/g++ /usr/bin/cc
	sudo ln -s /usr/bin/gcc-6 /usr/bin/gcc
	sudo ln -s /usr/bin/g++-6 /usr/bin/g++
	sudo ln -s /usr/bin/gcc /usr/bin/cc		
	```

#### 1.2)  Build Bazel version 0.14.1

* Download Bazel 
  ```shell
   cd /<source_root>/
   mkdir bazel && cd bazel
   wget https://github.com/bazelbuild/bazel/releases/download/0.14.1/bazel-0.14.1-dist.zip
   unzip bazel-0.14.1-dist.zip
   chmod -R +w .
  ```

* Build Bazel

  ```shell
  bash ./compile.sh
  export PATH=$PATH:/<source_root>/bazel/output/
  ```  

  _**Note:** While building Bazel, if build fails with an error `java.lang.OutOfMemoryError: Java heap space `, add below java options in `scripts/bootstrap/compile.sh`:_  

  ```diff
  - run "${JAVAC}" -classpath "${classpath}" -sourcepath "${sourcepath}" \
  + run "${JAVAC}" -J-Xms1g -J-Xmx1g -classpath "${classpath}" -sourcepath "${sourcepath}" \
  ```  	
  
#### 1.3) Download source code of envoy

```bash
    cd /<source_root>/
    wget https://github.com/envoyproxy/envoy/archive/6d3d5d72986c2131a40268467c3ddcc57ef7bbc7.zip
    unzip 6d3d5d72986c2131a40268467c3ddcc57ef7bbc7.zip
    mv envoy-6d3d5d72986c2131a40268467c3ddcc57ef7bbc7/ envoy    
```
	
* Edit file `/<source_root>/envoy/ci/build_container/build_recipes/benchmark.sh`:
	
    ```diff 
	@@ -4,7 +4,7 @@
	 export COMMIT="e1c3a83b8197cf02e794f61228461c27d4e78cfb"  # benchmark @ Jan 11, 2018

	 git clone https://github.com/google/benchmark.git
	-(cd benchmark; git reset --hard "$COMMIT")
	+(cd benchmark; git checkout v1.4.0")
	 mkdir build
         cd build
    ```
* Edit file `/<source_root>/envoy/ci/build_container/build_recipes/luajit.sh`:
	
    ```diff 
    @@ -2,11 +2,9 @@

    set -e

    -VERSION=2.0.5
    -
    -wget -O LuaJIT-"$VERSION".tar.gz https://github.com/LuaJIT/LuaJIT/archive/v"$VERSION".tar.gz
    -tar xf LuaJIT-"$VERSION".tar.gz
    -cd LuaJIT-"$VERSION"
    +git clone https://github.com/linux-on-ibm-z/LuaJIT.git
    +cd LuaJIT
    +git checkout v2.1
    
    # Fixup Makefile with things that cannot be set via env var.
    cat > ../luajit_make.diff << EOF

    ```	
* Edit file `/<source_root>/envoy/source/extensions/filters/common/lua/lua.h`:
    ```diff
    @@ -11,7 +11,7 @@
     #include "common/common/c_smart_ptr.h"
     #include "common/common/logger.h"

    -#include "luajit-2.0/lua.hpp"
    +#include "luajit-2.1/lua.hpp"

     namespace Envoy {
     namespace Extensions {
    ```
* Edit file `/<source_root>/envoy/ci/prebuilt/BUILD`
    ```diff
    @@ -32,7 +32,7 @@ cc_library(
         cc_library(
         name = "luajit",
         srcs = ["thirdparty_build/lib/libluajit-5.1.a"],
    -    hdrs = glob(["thirdparty_build/include/luajit-2.0/*"]),
    +    hdrs = glob(["thirdparty_build/include/luajit-2.1/*"]),
         includes = ["thirdparty_build/include"],
         # TODO(mattklein123): We should strip luajit-2.0 here for consumers. However, if we do that
         # the headers get included using -I vs. -isystem which then causes old-style-cast warnings.
    ```
* Edit file `/<source_root>/envoy/source/common/common/compiler_requirements.h` (Only for SLES12-SP3)
    ```diff
    @@ -9,12 +9,12 @@ namespace Envoy {
     // See:
     //   https://gcc.gnu.org/onlinedocs/libstdc++/manual/using_dual_abi.html
     //   https://bugzilla.redhat.com/show_bug.cgi?id=1546704
    -#if defined(_GLIBCXX_USE_CXX11_ABI) && _GLIBCXX_USE_CXX11_ABI != 1 &&                              \
    +/*#if defined(_GLIBCXX_USE_CXX11_ABI) && _GLIBCXX_USE_CXX11_ABI != 1 &&                              \
         !defined(ENVOY_IGNORE_GLIBCXX_USE_CXX11_ABI_ERROR)
     #error "Your toolchain has set _GLIBCXX_USE_CXX11_ABI to a value that uses a std::string "         \
       "implementation that is not thread-safe. This may cause rare and difficult-to-debug errors "     \
       "if std::string is passed between threads in any way. If you accept this risk, you may define "  \
       "ENVOY_IGNORE_GLIBCXX_USE_CXX11_ABI_ERROR=1 in your build."
    -#endif
    +#endif*/

     } // Envoy
    ```
* Edit file `/<source_root>/envoy/source/common/network/utility.cc`
    ```diff
    @@ -351,16 +351,16 @@ bool Utility::portInRangeList(const Address::Instance& address, const std::list<

     absl::uint128 Utility::Ip6ntohl(const absl::uint128& address) {
       // TODO(ccaraman): Support Ip6ntohl for big-endian.
    -  static_assert(ABSL_IS_LITTLE_ENDIAN,
    -                "Machines using big-endian byte order is not supported for IPv6.");
    -  return flipOrder(address);
    +  //static_assert(ABSL_IS_LITTLE_ENDIAN,
    +  //              "Machines using big-endian byte order is not supported for IPv6.");
    +  return address;
     }

     absl::uint128 Utility::Ip6htonl(const absl::uint128& address) {
       // TODO(ccaraman): Support Ip6ntohl for big-endian.
    -  static_assert(ABSL_IS_LITTLE_ENDIAN,
    -                "Machines using big-endian byte order is not supported for IPv6.");
    -  return flipOrder(address);
    +  //static_assert(ABSL_IS_LITTLE_ENDIAN,
    +               // "Machines using big-endian byte order is not supported for IPv6.");
    +  return address;
     }

     absl::uint128 Utility::flipOrder(const absl::uint128& input) {
    ```
* Edit file `/<source_root>/envoy/source/exe/signal_action.cc`:

    ```diff    	
	@@ -18,6 +18,8 @@ void SignalAction::sigHandler(int sig, siginfo_t* info, void* context) {
		 error_pc = reinterpret_cast<void*>(ucontext->uc_mcontext.gregs[REG_RIP]);
	 #elif defined(__APPLE__) && defined(__x86_64__)
		 error_pc = reinterpret_cast<void*>(ucontext->uc_mcontext->__ss.__rip);
	+#elif defined(__s390x__)
	+    error_pc =  reinterpret_cast<void*>(ucontext->uc_mcontext.psw.addr);
	 #else
	 #warning "Please enable and test PC retrieval code for your arch in signal_action.cc"
	 // x86 Classic: reinterpret_cast<void*>(ucontext->uc_mcontext.gregs[REG_EIP]);

    ```
#### 1.3) Download source code of BoringSSL
```bash
    cd /<source_root>/
    git clone https://github.com/google/boringssl
    cd boringssl && git reset --hard "2a52ce799382c87cd3119f3b44fbbebf97061ab6"
```	
* Edit file `/<source_root>/boringssl/src/CMakeLists.txt`:

    ```diff    	
	@@ -336,6 +336,8 @@
	   set(ARCH "generic")
	 elseif (${CMAKE_SYSTEM_PROCESSOR} STREQUAL "ppc64le")
	   set(ARCH "ppc64le")
	+elseif (${CMAKE_SYSTEM_PROCESSOR} STREQUAL "s390x")
	+  set(ARCH "s390x")
	 else()
	   message(FATAL_ERROR "Unknown processor:" ${CMAKE_SYSTEM_PROCESSOR})
	 endif()
	
    ```
* Edit file `/<source_root>/boringssl/src/include/openssl/base.h`:

    ```diff    	
	@@ -106,6 +106,8 @@
	 #define OPENSSL_PNACL
	 #elif defined(__myriad2__)
	 #define OPENSSL_32_BIT
	+#elif defined(__s390x__)
	+#define OPENSSL_64_BIT
	 #else
	 // Note BoringSSL only supports standard 32-bit and 64-bit two's-complement,
	 // little-endian architectures. Functions will not produce the correct answer	
    ```	
#### 1.4) Download source code of Abseil-cpp
```bash
    cd /<source_root>/
    git clone https://github.com/abseil/abseil-cpp com_google_absl
    cd com_google_absl && git reset --hard "92020a042c0cd46979db9f6f0cb32783dc07765e"
```
* Edit according to following diff:

	```diff
	
	```
	
#### 1.5) Download source code of Istio Proxy version 1.0.0-snapshot.0
```bash
    cd /<source_root>/
    git clone https://github.com/istio/proxy.git
    cd proxy && git checkout 1.0.0-snapshot.0
```
* Edit file `/<source_root>/proxy/WORKSPACE`:

   _**Note:** Substitute for /<source_root>/ in the below diff._  

    ```diff
	@@ -28,14 +28,56 @@
     name = "boringssl_crypto",
     actual = "//external:ssl",
	 )
	+local_repository(
	+    name = "boringssl",
	+    path = "/<source_root>/boringssl",
	+)
	+
	+bind(
	+    name = "ssl",
	+    actual = "@boringssl//:ssl",
	+)
	+local_repository(
	+    name = "com_google_absl",
	+    path = "/<source_root>/com_google_absl",
	+)
	+bind(
	+    name = "abseil_base",
	+    actual = "@com_google_absl//absl/base:base",
	+)
	+bind(
	+    name = "abseil_strings",
	+    actual = "@com_google_absl//absl/strings:strings",
	+)
	+bind(
	+    name = "abseil_int128",
	+    actual = "@com_google_absl//absl/numeric:int128",
	+)
	+bind(
	+    name = "abseil_optional",
	+    actual = "@com_google_absl//absl/types:optional",
	+)
	+bind(
	+    name = "abseil_synchronization",
	+    actual = "@com_google_absl//absl/synchronization:synchronization",
	+)
	+bind(
	+        name = "abseil_symbolize",
	+        actual = "@com_google_absl//absl/debugging:symbolize",
	+)

	 # When updating envoy sha manually please update the sha in istio.deps file also
	-ENVOY_SHA = "6d3d5d72986c2131a40268467c3ddcc57ef7bbc7"
	+#ENVOY_SHA = "6d3d5d72986c2131a40268467c3ddcc57ef7bbc7"
	+
	+#http_archive(
	+#    name = "envoy",
	+#    strip_prefix = "envoy-" + ENVOY_SHA,
	+#    url = "https://github.com/envoyproxy/envoy/archive/" + ENVOY_SHA + ".zip",
	+#)

	-http_archive(
	-    name = "envoy",
	-    strip_prefix = "envoy-" + ENVOY_SHA,
	-    url = "https://github.com/envoyproxy/envoy/archive/" + ENVOY_SHA + ".zip",
	+local_repository(
	+  name = "envoy",
	+  path = "/scratch/ecos0027/ajay/envoy1.x",
	 )

	 load("@envoy//bazel:repositories.bzl", "envoy_dependencies")

    ```
	
#### 1.6) Build Istio Proxy

By default proxy binary is built in DEBUG mode, to build in RELEASE mode, edit file `/<source_root>/proxy/Makefile` as:

```diff
	@@ -24,7 +24,7 @@
	 TAG ?=

	 build:
	-       @bazel $(BAZEL_STARTUP_ARGS) build $(BAZEL_BUILD_ARGS) //...
	+       @bazel $(BAZEL_STARTUP_ARGS) build -c opt $(BAZEL_BUILD_ARGS) //...

	 # Build only envoy - fast
	 build_envoy:	
```

```bash
cd /<source_root>/proxy
make build
```

_**Note:** Build will fail with protobuf related error. Edit files  `/home/test/.cache/bazel/_bazel_test/9117dbd5b48ef627a7c5d4e641cfcb72/external/com_google_protobuf/src/google/protobuf/stubs/atomicops_internals_generic_gcc.h` and `/home/test/.cache/bazel/_bazel_test/9117dbd5b48ef627a7c5d4e641cfcb72/external/com_google_protobuf_cc/src/google/protobuf/stubs/atomicops_internals_generic_gcc.h` and rerun the build_  
 
```diff
    @@ -146,6 +146,13 @@
       return __atomic_load_n(ptr, __ATOMIC_RELAXED);
     }    

    +inline Atomic64 Release_CompareAndSwap(volatile Atomic64* ptr,
    +                                       Atomic64 old_value,
    +                                       Atomic64 new_value) {
    +  __atomic_compare_exchange_n(ptr, &old_value, new_value, false,
    +                              __ATOMIC_RELEASE, __ATOMIC_ACQUIRE);
    +  return old_value;
    +}
     #endif // defined(__LP64__)

     }  // namespace internal  
```
	
_**Note:** Build might fail with following error. Rerun the build without doing make clean._  
```bash
DEBUG: /home/test/.cache/bazel/_bazel_test/c6bcd29c0eae8b7d416d5d709f130283/external/envoy/bazel/repositories.bzl:20:5: Fetching external dependencies...
DEBUG: /home/test/.cache/bazel/_bazel_test/c6bcd29c0eae8b7d416d5d709f130283/external/envoy/bazel/repositories.bzl:26:5:
DEBUG: /home/test/.cache/bazel/_bazel_test/c6bcd29c0eae8b7d416d5d709f130283/external/envoy/bazel/repositories.bzl:27:5: Timed out; also encountered an error while attempting to retrieve output.
DEBUG: /home/test/.cache/bazel/_bazel_test/c6bcd29c0eae8b7d416d5d709f130283/external/envoy/bazel/repositories.bzl:28:5: External dep build exited with return code: 256.
DEBUG: /home/test/.cache/bazel/_bazel_test/c6bcd29c0eae8b7d416d5d709f130283/external/envoy/bazel/repositories.bzl:30:9:  External dependency build failed, check above log for errors and ensure all prerequisites at https://github.com/envoyproxy/envoy/blob/master/bazel/README.md#quick-start-bazel-build-for-developers are met.
ERROR: /home/test/.cache/bazel/_bazel_test/c6bcd29c0eae8b7d416d5d709f130283/external/envoy/bazel/repositories.bzl:232:13: no such package '@envoy_deps//': External dep build failed and referenced by '//external:tcmalloc_and_profiler'.
ERROR: Analysis of target '//src/envoy/auth:envoy' failed; build aborted: Loading failed.
INFO: Elapsed time: 697.338s
Makefile:25: recipe for target 'build' failed
make: *** [build] Error 1
```

_**Note:** While building Istio Proxy, if build fails with an error `java.lang.OutOfMemoryError: Java heap space`, add below options in `/<source_root>/proxy/Makefile`:_  

  ```diff
  build:
  -       @bazel $(BAZEL_STARTUP_ARGS) build $(BAZEL_BUILD_ARGS) //...
  +       @bazel $(BAZEL_STARTUP_ARGS) --host_jvm_args="-Xms512m" --host_jvm_args="-Xmx2g"  build $(BAZEL_BUILD_ARGS) //...
  ```  	

  _**Note:** Once the build completes, the binary file named `envoy` will be created at the following location: `/<source_root>/proxy/bazel-bin/src/envoy`._ 

## Step 2:  Execute Test Suite (Optional)
* Edit file `/<source_root>/proxy/Makefile` to run only ipv4 test cases as ipv6 ones are not supported:

    ```diff    	
	@@ -34,7 +34,7 @@ clean:
			@bazel clean

	 test:
	-       @bazel $(BAZEL_STARTUP_ARGS) test $(BAZEL_TEST_ARGS) //...
	+       @bazel $(BAZEL_STARTUP_ARGS) test $(BAZEL_TEST_ARGS) //... --test_env=ENVOY_IP_TEST_VERSIONS=v4only

	 test_envoy:
			@bazel $(BAZEL_STARTUP_ARGS) test $(BAZEL_TEST_ARGS) //src/envoy/mixer/...

    ```

* Run the test suite
   ```bash
   cd /<source_root>/proxy
   make test
   ```
_**Note:** While running the test suite, some test cases might fail. Rerun them._  

## References:

   https://github.com/istio/proxy

   https://github.com/istio/istio/wiki/Dev-Guide
