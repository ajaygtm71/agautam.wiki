## Building Zstandard

Below versions of Zstandard are available in respective distributions at the time of creation of these build instructions:

*    Ubuntu 16.04 has `1.3.1`
*    Ubuntu 18.04 has `1.3.3`

The instructions provided below specify the steps to build [Zstandard](http://www.zstd.net/) v1.4.0 on Linux on IBM Z for the following distributions:
* Ubuntu (16.04,18.04)
* RHEL 7.6

_**General Notes:**_ 	 
* _When following the steps below please use a standard permission user unless otherwise specified._
* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writeable directory anywhere you'd like to place it._

## Step 1: Install dependencies
   
     export SOURCE_ROOT=/<source_root>/

* Ubuntu (16.04, 18.04)

   ```shell
    sudo apt-get install git make cmake gcc g++ file liblzma-dev zlib1g-dev liblz4-dev
   ```

* RHEL 7.6
	
   ```shell
    sudo yum install git cmake make gcc g++ vim -y  xz-devel zlib-devel lz4-devel file
   ```
   
		
## Step 2: Build Zstandard 

#### 2.1) Get the source code
 
   ```
    cd $SOURCE_ROOT
    git clone https://github.com/facebook/zstd.git
	cd zstd && git checkout v1.4.0
   ```
   
#### 2.2) Build and install 
   ```
   cd $SOURCE_ROOT/zstd
   make 
   sudo make install
   ```

## Step 3: Run Testsuite(optional) 

   ```
   cd $SOURCE_ROOT/zstd
   make test
   ```   



## References
https://github.com/facebook/zstd

http://www.zstd.net/