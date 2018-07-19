# Building Istio Proxy

The instructions provided below specify the steps to build [Istio Proxy](https://github.com/istio/proxy) version 1.0.0-snapshot.0 on Linux on IBM Z for following distributions:
* RHEL (7.3, 7.4, 7.5)
* SLES (12 SP3)
* Ubuntu (16.04, 18.04)

_**General Notes:**_ 	 
  * _When following the steps below please use a standard permission user unless otherwise specified._
  * _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._


## Step 1: Install dependencies
* RHEL (7.3, 7.4, 7.5)
   
	```
	sudo yum install -y git java-1.8.0-openjdk java-1.8.0-openjdk-devel zip gcc-c++ unzip python libtool automake cmake golang curl wget gcc vim patch binutils-devel bzip2 make
	```
	* Build GCC 6.3.0:  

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
	* Build Cmake 3.7.2:
		```bash
		cd /<source_root>
		wget https://cmake.org/files/v3.7/cmake-3.7.2.tar.gz
		tar xzf cmake-3.7.2.tar.gz
		cd cmake-3.7.2
		./configure --prefix=/usr/local
		make && sudo make install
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
## Step 2: Build subdependencies
#### 2.1)  Build Bazel version 0.14.1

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
  
#### 2.2) Download Envoy

```bash
    cd /<source_root>/
    git clone https://github.com/linux-on-ibm-z/envoy.git
    cd envoy
    git checkout envoy-s390x  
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

#### 2.3) Download BoringSSL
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
#### 2.4) Download source code of Abseil-cpp
```bash
    cd /<source_root>/
    git clone https://github.com/abseil/abseil-cpp com_google_absl
    cd com_google_absl && git reset --hard "92020a042c0cd46979db9f6f0cb32783dc07765e"
```
* Edit according to following diff:

    ```diff
	a/absl/base/internal/endian_test.cc b/absl/base/internal/endian_test.cc
	index f3ff4b3..636e2cf 100644
	--- a/absl/base/internal/endian_test.cc
	+++ b/absl/base/internal/endian_test.cc
	@@ -30,6 +30,7 @@ const uint64_t kInitialNumber{0x0123456789abcdef};
	 const uint64_t k64Value{kInitialNumber};
	 const uint32_t k32Value{0x01234567};
	 const uint16_t k16Value{0x0123};
	+const uint8_t k8Value{0x01};
	 const int kNumValuesToTest = 1000000;
	 const int kRandomSeed = 12345;
	diff --git a/absl/debugging/internal/examine_stack.cc b/absl/debugging/internal/examine_stack.cc
	index 8434709..88aa517 100644
	--- a/absl/debugging/internal/examine_stack.cc
	+++ b/absl/debugging/internal/examine_stack.cc
	@@ -55,6 +55,8 @@ void* GetProgramCounter(void* vuc) {
	 #elif defined(__x86_64__)
		 if (16 < ABSL_ARRAYSIZE(context->uc_mcontext.gregs))
		   return reinterpret_cast<void*>(context->uc_mcontext.gregs[16]);
	+#elif defined(__s390x__)
	+    return nullptr;
	 #else
	 #error "Undefined Architecture."
	 #endif
	diff --git a/absl/debugging/internal/stacktrace_config.h b/absl/debugging/internal/stacktrace_config.h
	index 48adfcc..020cda3 100644
	--- a/absl/debugging/internal/stacktrace_config.h
	+++ b/absl/debugging/internal/stacktrace_config.h
	@@ -26,7 +26,7 @@
	 #error ABSL_STACKTRACE_INL_HEADER cannot be directly set
	 #elif defined(__native_client__) || defined(__APPLE__) || \
		 defined(__FreeBSD__) || defined(__ANDROID__) || defined(__myriad2__) || \
	-    defined(__asmjs__) || defined(__wasm__) || defined(__Fuchsia__)
	+    defined(__asmjs__) || defined(__wasm__) || defined(__Fuchsia__) || defined(__s390x__)
	 #define ABSL_STACKTRACE_INL_HEADER \
		 "absl/debugging/internal/stacktrace_unimplemented-inl.inc"
	@@ -55,7 +55,7 @@
		 "absl/debugging/internal/stacktrace_arm-inl.inc"
	 # endif
	 #else  // defined(NO_FRAME_POINTER)
	-# if defined(__i386__) || defined(__x86_64__) || defined(__aarch64__)
	+# if defined(__i386__) || defined(__x86_64__) || defined(__aarch64__) || defined(__s390x__)
	 #define ABSL_STACKTRACE_INL_HEADER \
		 "absl/debugging/internal/stacktrace_unimplemented-inl.inc"
	 # elif defined(__ppc__) || defined(__PPC__)
	diff --git a/absl/strings/str_cat_test.cc b/absl/strings/str_cat_test.cc
	index e9d6769..a22df3e 100644
	--- a/absl/strings/str_cat_test.cc
	+++ b/absl/strings/str_cat_test.cc
	@@ -28,7 +28,7 @@
	 #define ABSL_EXPECT_DEBUG_DEATH(statement, regex) \
	   EXPECT_DEBUG_DEATH(statement, ".*")
	 #else
	-#define ABSL_EXPECT_DEBUG_DEATH EXPECT_DEBUG_DEATH
	+//#define ABSL_EXPECT_DEBUG_DEATH EXPECT_DEBUG_DEATH
	 #endif
	 namespace {
	@@ -405,9 +405,9 @@ TEST(StrAppend, Death) {
	   std::string s = "self";
	   // on linux it's "assertion", on mac it's "Assertion",
	   // on chromiumos it's "Assertion ... failed".
	-  ABSL_EXPECT_DEBUG_DEATH(absl::StrAppend(&s, s.c_str() + 1),
	+  /*ABSL_EXPECT_DEBUG_DEATH(absl::StrAppend(&s, s.c_str() + 1),
							   "ssertion.*failed");
	-  ABSL_EXPECT_DEBUG_DEATH(absl::StrAppend(&s, s), "ssertion.*failed");
	+  ABSL_EXPECT_DEBUG_DEATH(absl::StrAppend(&s, s), "ssertion.*failed");*/
	 }
	 #endif  // GTEST_HAS_DEATH_TEST
	diff --git a/absl/strings/string_view_test.cc b/absl/strings/string_view_test.cc
	index fffa7b9..8912f32 100644
	--- a/absl/strings/string_view_test.cc
	+++ b/absl/strings/string_view_test.cc
	@@ -35,7 +35,7 @@
	 #define ABSL_EXPECT_DEATH_IF_SUPPORTED(statement, regex) \
	   EXPECT_DEATH_IF_SUPPORTED(statement, ".*")
	 #else
	-#define ABSL_EXPECT_DEATH_IF_SUPPORTED EXPECT_DEATH_IF_SUPPORTED
	+//#define ABSL_EXPECT_DEATH_IF_SUPPORTED EXPECT_DEATH_IF_SUPPORTED
	 #endif
	 namespace {
	@@ -1077,8 +1077,8 @@ TEST(HugeStringView, TwoPointTwoGB) {
	 #if !defined(NDEBUG) && !defined(ABSL_HAVE_STD_STRING_VIEW)
	 TEST(NonNegativeLenTest, NonNegativeLen) {
	-  ABSL_EXPECT_DEATH_IF_SUPPORTED(absl::string_view("xyz", -1),
	-                                 "len <= kMaxSize");
	+  //ABSL_EXPECT_DEATH_IF_SUPPORTED(absl::string_view("xyz", -1),
	+  //                               "len <= kMaxSize");
	 }
	 TEST(LenExceedsMaxSizeTest, LenExceedsMaxSize) {
	@@ -1088,8 +1088,8 @@ TEST(LenExceedsMaxSizeTest, LenExceedsMaxSize) {
	   absl::string_view ok_view("", max_size);
	   // Adding one to the max should trigger an assertion.
	-  ABSL_EXPECT_DEATH_IF_SUPPORTED(absl::string_view("", max_size + 1),
	-                                 "len <= kMaxSize");
	+  //ABSL_EXPECT_DEATH_IF_SUPPORTED(absl::string_view("", max_size + 1),
	+  //                               "len <= kMaxSize");
	 }
	 #endif  // !defined(NDEBUG) && !defined(ABSL_HAVE_STD_STRING_VIEW)
	 
	 
	 Another change needed in abseil which appeared in proxy build :
	 
	 absl/base/internal/direct_mmap.h
	 line number 93:
	 #elif defined(__s390x__)
	  // On s390x, mmap() arguments are passed in memory.
	  unsigned long buf[6] = {reinterpret_cast<unsigned long>(start),  // NOLINT
							  static_cast<unsigned long>(length),      // NOLINT
							  static_cast<unsigned long>(prot),        // NOLINT
							  static_cast<unsigned long>(flags),       // NOLINT
							  static_cast<unsigned long>(fd),          // NOLINT
							  static_cast<unsigned long>(offset)};     // NOLINT
	  return reinterpret_cast<void*>(syscall(SYS_mmap, buf));
	#elif defined(__x86_64__)

	```
## Step 3: Building Istio-proxy	
#### 3.1) Download source code of Istio Proxy version 1.0.0-snapshot.0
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
	+  path = "/<source_root>/envoy",
	 )

	 load("@envoy//bazel:repositories.bzl", "envoy_dependencies")

    ```
	
#### 3.2) Build Istio Proxy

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

## Step 4:  Execute Test Suite (Optional)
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
_**Note:** Below test failures are seen on IBM Z platform:_
```
//src/envoy/http/jwt_auth:http_filter_integration_test 
//src/envoy/http/authn:authenticator_base_test  
//src/envoy/http/authn:authn_utils_test 
//src/envoy/http/authn:http_filter_integration_test
//src/envoy/http/jwt_auth:jwt_authenticator_test
//src/envoy/http/jwt_auth:jwt_test 
//src/istio/mixerclient:referenced_test  
```
## References:
   https://github.com/istio/proxy
   https://github.com/istio/istio/wiki/Dev-Guide
