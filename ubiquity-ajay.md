# Building Ubiquity

The instructions provided below specify the steps to build [Ubiquity](https://github.com/IBM/ubiquity) version 1.2.0 on Linux on IBM Z for following distributions:
* RHEL (7.3, 7.4, 7.5)
* SLES (12 SP3, 15)
* Ubuntu (16.04, 18.04)


_**General Notes:**_ 	 
* _When following the steps below please use a standard permission user unless otherwise specified._

* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writeable directory anywhere you'd like to place it._


1. Install the build dependencies
    * RHEL (7.3, 7.4, 7.5)
    ```shell
        sudo yum install tar gcc git wget
    ```
    
    * SLES (12 SP3, 15)
    ```shell
        sudo zypper install tar gcc git wget
    ```
    
    * Ubuntu (16.04, 18.04)
    ```shell
        sudo apt-get update
        sudo apt-get install tar gcc git wget
    ```
    

    * Install Go - Instructions for building Go can be found [here](https://github.com/linux-on-ibm-z/docs/wiki/Building-Go).
    * Docker -- Instructions for installation of Docker can be found [here](https://docs.docker.com/install/linux/docker-ce/binaries/#install-static-binaries)
    
2. Building the `ibm-storage-enabler-for-containers` image
   ```shell
    export GOPATH=/<source_root>/
    mkdir -p $GOPATH/src/github.com/IBM
    cd $GOPATH/src/github.com/IBM
    git clone https://github.com/IBM/ubiquity.git
    cd ubiquity/
    git checkout v1.2.0
   ```
   
   * Edit file `$GOPATH/src/github.com/IBM/ubiquity/Dockerfile`
    ```diff
    @@ -1,4 +1,4 @@
    -FROM golang:1.9.1
    +FROM s390x/golang:1.9.1
     WORKDIR /go/src/github.com/IBM/ubiquity/
     RUN go get -v github.com/Masterminds/glide
     ADD glide.yaml .
    @@ -7,8 +7,8 @@ COPY . .
     RUN CGO_ENABLED=1 GOOS=linux go build -tags netgo -v -a --ldflags '-w -linkmode external -extldflags "-static"' -installsuffix cgo -o ubiquity main.go


    -FROM alpine:3.7
    -RUN apk --no-cache add ca-certificates=20171114-r0 openssl=1.0.2o-r1
    +FROM s390x/alpine:3.7
    +RUN apk --no-cache add ca-certificates=20171114-r0 openssl=1.0.2p-r0
     WORKDIR /root/
     COPY --from=0 /go/src/github.com/IBM/ubiquity/ubiquity .
     COPY --from=0 /go/src/github.com/IBM/ubiquity/LICENSE .
    ```
    
   * Command to build the image 
    ```
    cd $GOPATH/src/github.com/IBM/ubiquity
    docker build -t ibmcom/ibm-storage-enabler-for-containers-s390x .
    ```
3. Building the `ibm-storage-enabler-for-containers-db-s390x` image
   * Edit file `$GOPATH/src/github.com/IBM/ubiquity/scripts/ubiquity-postgresql/Dockerfile`
    ```diff
    @@ -1,4 +1,4 @@
    -FROM postgres:9.6
    +FROM s390x/postgres:9.6

     ENV UBIQUITY_DB_CERT_PRIVATE="/var/lib/postgresql/ssl/private/ubiquity-db.key" \
         UBIQUITY_DB_CERT_PUBLIC="/var/lib/postgresql/ssl/private/ubiquity-db.crt"
    @@ -9,7 +9,7 @@ RUN PGSSL_PUBLIC="`dirname $UBIQUITY_DB_CERT_PUBLIC`" && mkdir -p "$PGSSL_PUBLIC
     ADD docker-entrypoint-initdb.d /docker-entrypoint-initdb.d/

     COPY ubiquity-docker-entrypoint.sh /usr/local/bin/
    -COPY LICENSE .
    +#COPY LICENSE .
     COPY notices_file_for_ibm_storage_enabler_for_containers_db ./NOTICES
     RUN ln -s usr/local/bin/ubiquity-docker-entrypoint.sh / # backwards compat
    ```
   *  Command to build the image 
    ```
    cd $GOPATH/src/github.com/IBM/ubiquity/scripts/ubiquity-postgresql
    docker build -t ibmcom/ibm-storage-enabler-for-containers-db-s390x .
    ```

4. Building the `ibm-storage-flex-volume-for-kubernetes-s390x` image
    ```shell
    cd $GOPATH/src/github.com/IBM
    git clone https://github.com/IBM/ubiquity-k8s.git
    cd ubiquity-k8s
    git checkout v1.2.0
    ```
    
   *  Edit file `$GOPATH/src/github.com/IBM/ubiquity-k8s/Dockerfile.Flex`
    ```diff
    @@ -1,4 +1,4 @@
    -FROM golang:1.9.1
    +FROM s390x/golang:1.9.1
     WORKDIR /go/src/github.com/IBM/ubiquity-k8s/
     RUN go get -v github.com/Masterminds/glide
     ADD glide.yaml .
    @@ -7,7 +7,7 @@ COPY . .
     RUN CGO_ENABLED=1 GOOS=linux go build -tags netgo -v -a --ldflags '-w -linkmode external -extldflags "-static"' -installsuffix cgo -o ubiquity-k8s-flex cmd/flex/main/cli.go


    -FROM alpine:3.7
    +FROM s390x/alpine:3.7
     RUN apk --no-cache add ca-certificates=20171114-r0
     ENV UBIQUITY_PLUGIN_VERIFY_CA=/var/lib/ubiquity/ssl/public/ubiquity-trusted-ca.crt
     WORKDIR /root/
    ```
    
   *  Command to build the image 
    ```shell
    cd $GOPATH/src/github.com/IBM/ubiquity-k8s
    docker build -t ibmcom/ibm-storage-flex-volume-for-kubernetes-s390x -f Dockerfile.Flex .
    ```

5. Building the `ibm-storage-dynamic-provisioner-for-kubernetes-s390x` image
    * Edit file `$GOPATH/src/github.com/IBM/ubiquity-k8s/Dockerfile.Provisioner`
    ```diff
    @@ -1,4 +1,4 @@
    -FROM golang:1.9.1
    +FROM s390x/golang:1.9.1
     WORKDIR /go/src/github.com/IBM/ubiquity-k8s/
     RUN go get -v github.com/Masterminds/glide
     ADD glide.yaml .
    @@ -7,7 +7,7 @@ COPY . .
     RUN CGO_ENABLED=1 GOOS=linux go build -tags netgo -v -a --ldflags '-w -linkmode external -extldflags "-static"' -installsuffix cgo -o ubiquity-k8s-provisioner cmd/provisioner/main/main.go


    -FROM alpine:3.7
    +FROM s390x/alpine:3.7
     RUN apk --no-cache add ca-certificates=20171114-r0
     ENV UBIQUITY_PLUGIN_VERIFY_CA=/var/lib/ubiquity/ssl/public/ubiquity-trusted-ca.crt
     WORKDIR /root/
    ```   
    
   *  Command to build the image 
    ```shell
    cd $GOPATH/src/github.com/IBM/ubiquity-k8s
    docker build -t ibmcom/ibm-storage-dynamic-provisioner-for-kubernetes-s390x -f Dockerfile.Provisioner .
    ```
    
6. Build/Test (Optional)
    ```shell
    export PATH=$GOPATH/bin:$PATH
    cd $GOPATH/src/github.com/IBM/ubiquity
    ./scripts/run_glide_up
    ./scripts/build
    ./scripts/run_units.sh
    
    cd $GOPATH/src/github.com/IBM/ubiquity-k8s
    ./scripts/run_glide_up
    ./scripts/build_provisioner
    ./scripts/build_flex_driver
    ./scripts/run_glide_up
    ./scripts/run_units.sh
	```


### References:

https://github.com/IBM/ubiquity

https://github.com/IBM/ubiquity-k8s

[IBM Storage Enabler for Containers](https://www.ibm.com/support/fixcentral/swg/selectFixes?parent=Software%2Bdefined%2Bstorage&product=ibm/StorageSoftware/IBM+Spectrum+Connect&release=All&platform=Linux&function=all)

