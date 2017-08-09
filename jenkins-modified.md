# Building Jenkins

Below versions of Jenkins are available in respective distributions at the time of creation of these build instructions:   
* Ubuntu (16.04, 16.10, 17.04) have `2.60.1`

**_Note:_** For Ubuntu (16.04, 16.10, 17.04) following are the steps to install Jenkins from repository:  
 ```
  sudo wget -q -O - https://pkg.jenkins.io/debian/jenkins-ci.org.key | apt-key add -
  sudo sh -c 'echo deb http://pkg.jenkins.io/debian-stable binary/ > /etc/apt/sources.list.d/jenkins.list'
  sudo apt-get update && sudo  apt-get install -y make autoconf ant openjdk-8-jdk git libtool autogen
  sudo apt-get install -y jenkins 

```

The instructions provided below specify the steps to build Jenkins version 2.60.1 on Linux on IBM Z for
* RHEL (6.9, 7.1, 7.2, 7.3)
* SLES (11 SP4, 12, 12 SP1, 12 SP2)

_**General Notes:**_  
* _When following the steps below please use a standard permission user unless otherwise specified._

* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._

## Step 1: Building and Installing the Jenkins
#### 1.1) Install  the dependencies

*	RHEL 6.9
	
	* With IBM SDK 8
		```
		sudo yum install -y git java-1.8.0-ibm java-1.8.0-ibm-devel tar wget make automake autoconf libtool autogen libXt-devel libX11-devel
		```
	
*	RHEL (7.1, 7.2, 7.3)
	
	* With IBM SDK 8
		```
		sudo yum install -y git java-1.8.0-ibm java-1.8.0-ibm-devel tar wget make automake autoconf libtool autogen libXt-devel libX11-devel ant
		```
		
	* With Open JDK 8
		```
		sudo yum install -y git java-1.8.0-openjdk-devel tar wget make automake autoconf libtool autogen libXt-devel libX11-devel ant
		```
*	SLES 11 SP4
	
	* With IBM SDK 8
		``` 
		sudo zypper install -y tar wget git-core awk dejavu gcc5 gcc5-c++ make automake autoconf libtool autogen libXt-devel libX11-devel ant
		sudo ln -s /usr/bin/gcc-5 /usr/bin/gcc
		sudo ln -s /usr/bin/g++-5 /usr/bin/g++
		sudo ln -s /usr/bin/gcc /usr/bin/cc
		```
        
        * To install IBM Java 8, download IBM Java 8 sdk binary from [IBM Java 8](https://developer.ibm.com/javasdk/downloads/sdk8/) and follow the instructions as per given in the link.

*	SLES 12
	
	* With IBM SDK 8
		``` 
		sudo zypper install -y tar wget git-core awk dejavu-fonts make automake autoconf libtool autogen libXt-devel libX11-devel ant

		```	

        * To install IBM Java 8, download IBM Java 8 sdk binary from [IBM Java 8](https://developer.ibm.com/javasdk/downloads/sdk8/) and follow the instructions as per given in the link.
	
*	SLES (12 SP1, 12 SP2)
	
	* With IBM SDK 8
	
		```
		sudo zypper install -y java-1_8_0-ibm java-1_8_0-ibm-devel tar wget git-core awk wget tar dejavu-fonts make automake autoconf libtool autogen libXt-devel libX11-devel ant
		```
		
	* WIth Open JDK 8
	
		```
		sudo zypper install -y java-1_8_0-openjdk-devel java-1_8_0-openjdk tar wget git-core awk wget tar dejavu-fonts make automake autoconf libtool autogen libXt-devel libX11-devel ant
		```
		
#### 1.2) Set JAVA_HOME

	export JAVA_HOME=<path to Java installation directory>
	export PATH=$JAVA_HOME/bin:$PATH
	
#### 1.3) Install Maven
 
*   RHEL (6.9, 7.1, 7.2, 7.3), SLES (11 SP4, 12, 12 SP1, 12 SP2)
	
	```shell	
	cd /<source_root>/
	wget http://www.eu.apache.org/dist/maven/maven-3/3.3.9/binaries/apache-maven-3.3.9-bin.tar.gz
	tar -xvzf apache-maven-3.3.9-bin.tar.gz
	export PATH=$PATH:/<source_root>/apache-maven-3.3.9/bin/
	export MAVEN_OPTS="-Xms1024m -Xmx1024m" 
	export _JAVA_OPTIONS="-Xmx1024m"
	```

#### 1.4) Install nodejs and npm

*	RHEL 6.9

	Node.js requires GCC 4.8 or newer. RHEL 6.9 ships older version of GCC, so it is necessary to build and install a newer GCC. Refer the "Building and Installing GCC" part of the  [GCCGO](https://github.com/linux-on-ibm-z/docs/wiki/Building-gccgo) recipe and then install Node.js .


*   RHEL (6.9, 7.1, 7.2, 7.3), SLES (11 SP4, 12, 12 SP1, 12 SP2)
 
 
	Download the IBM Node.js SDK for Linux on System z 64-bit binary from [here](https://developer.ibm.com/node/sdk/#v4) and use the command below to install Node.js
	
		chmod +x ibm-4.8.3.0-node-v4.8.3-linux-s390x.bin
		./ibm-4.8.3.0-node-v4.8.3-linux-s390x.bin
	
	Follow screen instruction to install `Node.js` to a folder (for example, `IBM_NODE_HOME`) and set PATH
	
		export PATH=$PATH:<IBM_NODE_HOME>/ibm/node/bin

_**Note:** Ensure that `/usr/local/lib` has sufficient user permissions._

  
## Step  2: Build Jenkins
#### 2.1) Get the source code
		
	cd /<source_root>/
	git clone https://github.com/jenkinsci/jenkins.git
	cd /<source_root>/jenkins
	git checkout jenkins-2.60.1
	
#### 2.2) Build the gulp and node modules
	
	cd /<source_root>/jenkins/war
	npm install -g gulp gulp-cli
	npm install --save-dev gulp
	npm install handlebars jenkins-js-modules window-handle bootstrap-detached jenkins-handlebars-rt jenkins-js-test jquery-detached
	npm install jenkins-js-builder
	gulp bundle
	
#### 2.3) Build the source code using mvn command  
   
   Comment out the nodejs plugin download and installation section in `/<source_root>/jenkins/war/pom.xml` file as follows for jenkins war to build successfully. Nodejs has already been installed in the step above
							
 * Edit `/<source_root>/jenkins/war/pom.xml`

```diff
@@ -582,6 +582,7 @@
         Otherwise frontend will be downloading it all the time on the CI servers. The download-maven-plugin
         caches it's downloads in the local maven repo.
     -->
+<!--
     <profile>
       <id>node-classifier-linux</id>
       <activation><os><family>Linux</family><arch>amd64</arch></os></activation>
@@ -718,7 +719,6 @@
                 <configuration>
                   <nodeVersion>v${node.version}</nodeVersion>
                   <npmVersion>${npm.version}</npmVersion>
-                  <!-- Use the pre-download node and npm packages. See download-maven-plugin config above. -->
                   <downloadRoot>${project.baseUri}target/frontend/</downloadRoot>
                 </configuration>
               </execution>
@@ -730,7 +730,6 @@
                   <goal>npm</goal>
                 </goals>
                 <configuration>
-                  <!-- Note that this may not be omitted lest maven-release-plugin be confused (frontend-maven-plugin #109): -->
                   <arguments>install</arguments>
                 </configuration>
               </execution>
@@ -795,5 +794,6 @@
         </plugins>
       </build>
     </profile>
+-->
   </profiles>
 </project>

```
	
Build the source

		cd /<source_root>/jenkins
		mvn clean install -pl war -am -DskipTests 
	
**_Note:_** _If the build fails due to timeout, run the command with `-Dfindbugs.timeout=<milliseconds>` parameter.The default value of findbugs plugin is 10 minutes(600,000ms)._
	
#### 2.4) To execute test cases (Optional)

	mvn clean install -pl war -am
	
**Notes:** 
1. User can ignore intermittent test-case failures as it does not affect the functionality (jenkins.security.DefaultConfidentialStoreTest, hudson.LauncherTest and hudson.util.io.TarArchiverTest are the test cases that fail due to wrongly set file path permissions).
2. Test failures due to `java.lang.OutOfMemoryError` can be resolved by increasing java heap space.
3. Increase `ulimit` value and run test suit if you observe " hudson.util.io.RewindableRotatingFileOutputStreamTest ", "hudson.model.LoadStatisticsTest" tests in error.
4. After building jenkins, a ``jenkins.war`` will be created in jenkins/war/target folder.

#### 3) Build JNA from source and copy jna.jar

   ```
     cd /<source_root>/
     git clone https://github.com/java-native-access/jna.git
     cd jna
     ant native       #Java should be installed and JAVA_HOME should be set properly
     ant jar          #to execute these steps

   ```

*	UBUNTU (16.04, 16.10, 17.04)
 
   ```
     sudo rm -rf /var/cache/jenkins/war/WEB-INF/lib/jna-4.2.1.jar
     sudo cp /<source_root>/jna/build/jna.jar /var/cache/jenkins/war/WEB-INF/lib/jna-4.2.1.jar
   
   ```
*    RHEL (6.9, 7.1, 7.2, 7.3), SLES (11 SP4, 12, 12 SP1, 12 SP2)

   ```
     cd /<source_root>/jenkins/war/target
     mkdir -p temp
     sudo cp jenkins.war temp/
     cd temp && sudo mkdir -p WEB-INF/lib
     cd WEB-INF/lib && sudo cp /<source_root>/jna/build/jna.jar .
     sudo mv jna.jar jna-4.2.1.jar 
     cd ../..
     jar -uf jenkins.war WEB-INF/lib/jna-4.2.1.jar
     sudo cp jenkins.war /<source_root>/jenkins/war/target/
   ```
		   
### References:
https://github.com/jenkinsci/jenkins.git

