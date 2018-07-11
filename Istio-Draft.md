 # Building Istio

The instructions provided below specify the steps to build [Istio](https://github.com/istio/istio) version 1.0.0-snapshot.0 on Linux on IBM Z for following distributions:
* RHEL (7.3, 7.4, 7.5)
* SLES (12 SP3)
* Ubuntu (16.04, 18.04)

### _**General Note:**_
* _When following the steps below please use a standard permission user unless otherwise specified._
* _A directory /<source_root>/ will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._

### Prerequisites:
* Go ( Only for RHEL and SLES ) -- Instructions for building Go can be found [here](https://github.com/linux-on-ibm-z/docs/wiki/Building-Go)
* Istio Proxy  -- Instructions for building Istio Proxy can be found [here](https://github.com/linux-on-ibm-z/docs/wiki/Building-Istio-Proxy)

## Step 1: Install the dependencies

* RHEL (7.3, 7.4, 7.5)
  ```bash
   sudo yum install -y wget tar make flex zip unzip git vim gcc gcc-c++ libstdc++-* binutils-devel bzip2 which java-1.8.0-openjdk-1.8.0.151-5.b12.el7_4 java-1.8.0-openjdk-devel-1.8.0.151-5.b12.el7_4 automake autoconf libtool zlib  pkgconfig zlib-devel curl bison glibc* python-setuptools python-setuptools-devel python-devel swig numpy libcurl-devel scipy
   sudo easy_install pip
   sudo pip install wheel mock
  ```
  
* SLES (12 SP3)
  ```bash
   sudo zypper install -y wget tar make flex zip unzip git vim gcc gcc-c++ binutils-devel bzip2 glibc-devel glibc* makeinfo zlib-devel curl which java-1_8_0-openjdk-devel automake autoconf libtool zlib  pkg-config python-setuptools python-devel swig libcurl-devel python-numpy-devel 
   sudo easy_install pip
   sudo pip install wheel mock scipy
  ```  
  
* Ubuntu 16.04
  ```bash
   sudo apt-get update  
   sudo apt-get install -y pkg-config zip gcc golang-1.9 g++ zlib1g-dev unzip git vim tar wget automake autoconf libtool make curl maven openjdk-8-jdk python-pip python-virtualenv python-numpy swig python-dev libcurl3-dev python-mock python-scipy bzip2 glibc*   
   sudo easy_install pip  
   sudo pip install wheel backports.weakref portpicker
   export PATH=/usr/lib/go-1.9/bin:$PATH
  ```
 
* Ubuntu (18.04)
  ```bash
   sudo apt-get update  
   sudo apt-get install -y pkg-config zip gcc golang-1.9 g++ zlib1g-dev unzip git vim tar wget automake autoconf libtool make curl maven openjdk-8-jdk python-pip python-virtualenv python-numpy swig python-dev libcurl3-dev python-mock python-scipy bzip2 glibc*   
   sudo pip install wheel backports.weakref portpicker
   export PATH=/usr/lib/go-1.9/bin:$PATH
  ```

## Step 2: Download, configure and build Istio

#### 2.1)  Download Istio
  ```bash
  cd /<source_root>/
  git clone https://github.com/istio/istio.git
  cd istio
  git checkout 1.0.0-snapshot.0
  ```
#### 2.2)  Edit `/<source_root>/istio/WORKSPACE` file to download rules_go version `0.8.0` and pull `protobuf code with Release_CompareAndSwap for 64-bit Variant`

``` diff
@@ -7,8 +7,16 @@ load("//:check_bazel_version.bzl", "check_version")
 check_version()

+    git_repository(
+    name = "com_google_protobuf",
+    commit = "642e1ac635f2563b4a14c255374f02645ae85dac",  
+    remote = "https://github.com/google/protobuf.git",
+)
+
+
 git_repository(
     name = "io_bazel_rules_go",
-    commit = "9cf23e2aab101f86e4f51d8c5e0f14c012c2161c",  # Oct 12, 2017 (Add `build_external` option to `go_repository`)
+    tag = '0.8.0',
     remote = "https://github.com/bazelbuild/rules_go.git",
 )

```  
#### 2.3)  Edit `/<source_root>/istio/pilot/proxy/envoy/BUILD` file to refer to a local Envoy binary from a tar file

  * Copy the Envoy binary built as a part of [Istio Proxy](https://github.com/linux-on-ibm-z/docs/wiki/Building-Istio-Proxy) recipe in a local folder.

  ```bash
  cd /<source_root>/
  mkdir -p usr/local/bin/
  cp <envoy_binary_path>/envoy usr/local/bin/ 
  sudo tar -czvf /home/envoy_binary.tar.gz usr/local/bin/
  ```
 
   * Edit `/<source_root>/istio/pilot/proxy/envoy/BUILD` file to refer to local Envoy binary from a tar folder
   ``` diff
   @@ -66,5 +66,5 @@ genrule(
   name = "envoy_binary",
   srcs = ["@envoy_binary//file"],
   outs = ["envoy"],
   -    cmd = "tar xzf $(location @envoy_binary//file); mv usr/local/bin/envoy $@",
   +    cmd = "tar xzf /home/envoy_binary.tar.gz; mv usr/local/bin/envoy $@",
   )
   ```  

#### 2.4) Build Istio

  ```bash
  cd /<source_root>/istio
  mkdir ~/.kube 
  cp /<source_root>/istio/.circleci/config ~/.kube/config 
  ln -s ~/.kube/config <source_root>/istio/pilot/platform/kube/config  
  make build
  export PATH=$PATH:/<source_root>/istio/bazel-out/s390x-fastbuild/bin/pilot/cmd/istioctl/linux_s390x_stripped/
  ```
**Note:** While building Istio, if the build fails with an error `java.lang.OutOfMemoryError: Java heap space`, add below options in `/<source_root>/istio/Makefile`:_  

  ```diff
  build:
  -       @bazel $(BAZEL_STARTUP_ARGS) build $(BAZEL_BUILD_ARGS) //...
  +       @bazel $(BAZEL_STARTUP_ARGS) --host_jvm_args="-Xms512m" --host_jvm_args="-Xmx2g"  build $(BAZEL_BUILD_ARGS) //...
  ```  	

_**Note:** RHEL only : While building Istio, if build fails with an error `/lib64/libstdc++.so.6: version GLIBCXX_3.4.21' not found`, resolve it by creating below mentioned softlink:_
  ```bash
  sudo ln -sf /opt/gcc/lib64/libstdc++.so.6.0.22 /lib64/libstdc++.so.6
  ```
   
## Step 3: Run the test cases (optional)

#### Prerequisites  

  * You must have Kubernetes cluster setup of version 1.7.3+ . At the time of creation of these build instructions Istio was verified using Kubernetes version 1.8.3.
  * You should also have a local configured copy of kubectl.
 Download Kubernetes binary from [Kubernetes](https://github.com/kubernetes/kubernetes/blob/master/CHANGELOG-1.8.md#v182).

#### 3.1) Run the test cases
  ```bash
  cd /<source_root>/istio
  make test
  ```

 _**Note:**_ 

* Below Test Cases pass on master branch.
   *   /pilot/platform/kube/admit:go_default_test
   *   /mixer/pkg/config/crd:go_default_test

* Below Test Cases pass on setting up Kubernetes cluster.
    *   /broker/pkg/platform/kube/crd:go_default_test
    *   /pilot/adapter/config/crd:go_default_test
    *   /pilot/platform/kube:go_default_test
    *   /pilot/platform/kube/inject:go_default_test

## Step 4: Istio Integration 
      

  *  [Istio with Kubernetes](https://github.com/linux-on-ibm-z/docs/wiki/Building-Istio-with-Kubernetes) 
   
## Reference
https://istio.io/
