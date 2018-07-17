# Integrating Istio with Kubernetes

Istio is used as an open platform to connect, manage, and secure microservices in kubernetes cluster across the cloud. 
The instructions provided below specify the steps to integrate 1.0.0-snapshot.0 with Kubernetes on Linux on IBM Z for following distribution:

*    RHEL (7.3, 7.4, 7.5)
*    Ubuntu (16.04, 18.04)
*    SLES (12 SP3)

_**General Notes:**_
* _When following the steps below please use a standard permission user unless otherwise specified._

* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._

### Prerequisites:
* Istioctl and its associated binaries -- Instructions for building can be found [here](https://github.com/linux-on-ibm-z/docs/wiki/Building-Istio)

### Step 1: Build Istio component Images

#### 1.1) Build prometheus/statsd-exporter image

  * Build `quay.io/prometheus/s390x/busybox` image which is referred while building `prom/statsd-exporter`
  ```bash
  cd /<source_root>/
  export GOPATH=`pwd`
  cd $GOPATH
  git clone https://github.com/prometheus/busybox $GOPATH/src/github.com/prometheus/busybox
  cd $GOPATH/src/github.com/prometheus/busybox
  ```

 * Modify `Makefile`

  ```diff
  @@ -12,10 +12,10 @@
   # limitations under the License.

  REPOSITORY := quay.io/prometheus
  -NAME       := busybox
  +NAME       := s390x/busybox
  BRANCH     := $(shell git rev-parse --abbrev-ref HEAD)
  SUFFIX     ?= -$(subst /,-,$(BRANCH))
  -VERSIONS   ?= uclibc glibc
  +VERSIONS   ?= glibc
  all: deps build
  ```

 * Modify `glibc/Dockerfile`

  ```diff
  @@ -1,4 +1,4 @@
  -FROM debian:stretch
  +FROM s390x/ubuntu:16.04
  
   RUN \
       apt-get update && apt-get install -y --no-install-recommends \
  @@ -27,7 +27,7 @@ RUN set -x \
           fi; \
       done
  
  -FROM        busybox:glibc
  +FROM        s390x/busybox:glibc
   MAINTAINER  The Prometheus Authors <prometheus-developers@googlegroups.com>
  
   COPY --from=0 /rootfs /
  ```

 * Update dependencies and build image 
  ```
  make deps
  make build
  ```

  * Build promethues/statsd_exporter binaries

  ```bash
  git clone https://github.com/prometheus/statsd_exporter $GOPATH/src/github.com/prometheus/statsd_exporter
  cd $GOPATH/src/github.com/prometheus/statsd_exporter
  git checkout v0.5.0
  go build
  ```

  * Modify the Dockerfile 
  
  ```diff
  @@ -1,4 +1,4 @@
  -FROM        quay.io/prometheus/busybox:latest
  +FROM        quay.io/prometheus/s390x/busybox:glibc-master
  MAINTAINER  The Prometheus Authors <prometheus-developers@googlegroups.com>
  ```

  * Build `promethues/statsd_exporter` image 
  ```bash
  make docker
  docker tag statsd-exporter:HEAD prom/statsd-exporter:v0.5.0
  ```
#### 1.2) Build prometheus image
     * Create a Dockerfile with below contents:
	 
	 ```shell
		# Base Image
		FROM s390x/ubuntu:16.04

		# The author
		MAINTAINER LoZ Open Source Ecosystem (https://www.ibm.com/developerworks/community/groups/community/lozopensource)

		ENV GOPATH=/go PATH=/usr/lib/go-1.10/bin:$PATH:/go/bin:/prometheus

		#Install depenedencies
		RUN apt-get update && apt-get install -y \
			cmake \
			curl \
			gcc \
			git \
			g++ \
			make \
			tar \
			wget \
			golang-1.10 \


		# Download and build Prometheus
		 && mkdir -p $GOPATH/src/github.com/prometheus \
		 && cd $GOPATH/src/github.com/prometheus \
		 && git clone git://github.com/prometheus/prometheus.git \
		 && cd prometheus \
		 && git checkout v2.3.1 \
		 && make build \
		 && mkdir -p /prometheus && cp -p prometheus promtool /prometheus/ \
		 && mkdir -p /etc/prometheus \
		 && cp -p documentation/examples/prometheus.yml /etc/prometheus/prometheus.yml \
		 && chmod +x /etc/prometheus/prometheus.yml \
		 && cp -Rf console_libraries /etc/prometheus/ \
		 && cp -Rf consoles /etc/prometheus/ \
		 && rm -rf /go/src/github.com \

		# Clean up unwanted packages
		 && apt-get remove -y \
			cmake \
			curl \
			gcc \
			git \
			g++ \
			make \
			wget \
			golang-1.10 \
		 && apt autoremove -y \
		 && apt-get clean && rm -rf /var/lib/apt/lists/*

		#Export port 9090
		EXPOSE 9090
		VOLUME [ "/prometheus" ]

		CMD prometheus --config.file=/etc/prometheus/prometheus.yml --web.console.libraries=/etc/prometheus/console_libraries --web.console.templates=/etc/prometheus/consoles
	 ```
	 Create docker image:
	 `docker build -t prom/prometheus:latest .`
#### 1.3) Build Grafana image
    * Create a Dockerfile with below contents:

		```
		# Base Image
		FROM s390x/ubuntu:16.04

		# The author
		MAINTAINER  LoZ Open Source Ecosystem (https://www.ibm.com/developerworks/community/groups/community/lozopensource)

		ENV QT_QPA_PLATFORM=offscreen GOPATH=/opt
		ENV PATH=$PATH:/opt/yarn-v1.3.2/bin:$GOPATH/bin:/opt/ibm/node/bin:/usr/lib/go-1.10/bin:/usr/share/grafana/bin/linux-s390x

		# Install dependencies
		RUN apt-get update -y && apt-get install -y \
			build-essential \
			gcc \
			git \
			make \
			phantomjs \
			python \
			wget \
			unzip \
			golang-1.10 \
			
		# Install Nodejs
		 && cd / && wget http://nodejs.org/dist/v8.11.3/node-v8.11.3-linux-s390x.tar.xz \
		 && chmod ugo+r node-v8.11.3-linux-s390x.tar.xz \
		 && tar -C /usr/local -xf node-v8.11.3-linux-s390x.tar.xz \
		 && export PATH=$PATH:/usr/local/node-v8.11.3-linux-s390x/bin \
		 
		# Get the Grafana Soure code and build Grafana backend
		 && cd / && git clone https://github.com/grafana/grafana.git $GOPATH/src/github.com/grafana/grafana \
		 && cd $GOPATH/src/github.com/grafana/grafana && git checkout v5.2.0 \
		 && make deps-go \
		 && make build-go \
		 
		# Install yarn
		 && cd / && wget https://github.com/yarnpkg/yarn/releases/download/v1.3.2/yarn-v1.3.2.tar.gz \
		 && tar -C /opt/ -xzf yarn-v1.3.2.tar.gz \
		 && rm -rf /yarn-v1.3.2.tar.gz \
		 
		# Install grunt
		 && cd $GOPATH/src/github.com/grafana/grafana \
		 && npm install grunt \
		 
		# Build frontend
		 && make deps-js \
		 && make build-js \
		 
		# Copy it to /usr/share
		 && cp -Rf $GOPATH/src/github.com/grafana/grafana /usr/share/ \
		 
		# Clean up cache data and remove dependencies that are not required
		 && apt-get remove -y \
			build-essential \
			gcc \
			git \
			make \
			phantomjs \
			python \
			wget \
			unzip \
		 && apt autoremove -y \
		 && apt-get clean && rm -rf /var/lib/apt/lists/*  $GOPATH/src/github.com  /node-v8.11.3-linux-s390x

		VOLUME ["/usr/share/grafana/conf","/usr/share/grafana/data"]

		EXPOSE 3000
		WORKDIR "/usr/share/grafana/"


		ENTRYPOINT grafana-server start

		```
	  Create docker image:
	 `docker build -t grafana/grafana:5.0.4 .`
	 
#### 1.4) Build Hyperkube image 

	```shell
	docker pull k8s.gcr.io/hyperkube-s390x:v1.10.5
	docker tag k8s.gcr.io/hyperkube-s390x:v1.10.5 quay.io/coreos/hyperkube:v1.7.6_coreos.0
	```
#### 1.2) Modify below files to use s390x base image:
     `addons/servicegraph/docker/Dockerfile.servicegraph_debug`
	 `docker/Dockerfile.xenial_debug`
	 `mixer/docker/Dockerfile.mixer_debug`
	 `pilot/docker/Dockerfile.proxy_init`
	 `security/docker/Dockerfile.node-agent-test`

	```diff
	-FROM ubuntu:xenial
	+FROM s390x/ubuntu:16.04
	```
  
#### 1.6) Build istionightly/base_debug image
 
	```
	cd docker 
	docker build -t istionightly/base_debug:latest -f Dockerfile.xenial_debug .
	```

### 2. Kubernetes local cluster setup with Istio

#### 2.1) Setup local kubernetes cluster
You must have Kubernetes cluster setup of version 1.7.3+ .You should also have a local configured copy of kubectl. Download Kubernetes binary from [Kubernetes](https://github.com/kubernetes/kubernetes/blob/master/CHANGELOG-1.8.md#v182) .
Setup local cluster using kubeadm, ensure to run as an root user. Backend cluster networking should be enabled using either calico or flannel. At the time of creation of these build instructions Istio was verified using Kubernetes version 1.8.3 and with flannel backend.

#### 2.2) Istio integration with Kubernetes
  ```bash
  cd $GOPATH/istio
  ```

  * Update `install/kubernetes/istio.yaml`

  ```diff
  @@ -1111,7 +1111,7 @@ data:
	     #
	     # Statsd metrics collector. Istio mixer exposes a UDP endpoint
	     # to collect and convert statsd metrics into Prometheus metrics.
  -      statsdUdpAddress: istio-mixer.istio-system:9125
  +      #statsdUdpAddress: istio-mixer.istio-system:9125
	     # Uncomment the following line to enable mutual TLS authentication between
	     # sidecars and istio control plane.
	     # controlPlaneAuthPolicy: MUTUAL_TLS
  @@ -1315,8 +1315,6 @@ spec:
	  	 - istio-ingress
	  	 - --zipkinAddress
	  	 - zipkin:9411
  -        - --statsdUdpAddress
  -        - istio-mixer:9125
	  	 - --proxyAdminPort
		 - "15000"
  ```

  * Run `istio.yaml` and verify if all the istio pods are in running state.
  ```bash
  cd $GOPATH
  kubectl apply -f ./istio/install/kubernetes/istio.yaml
  kubectl get pods -n istio-system
  ```
  * You should get output in following form
  
  ```bash
  NAME                            READY     STATUS    RESTARTS   AGE
  istio-ca-55b954ff7-w564v        1/1       Running   0          3m
  istio-ingress-7df7c46c7-8bg7f   1/1       Running   0          3m
  istio-mixer-59cc756b48-bhmql    3/3       Running   0          3m
  istio-pilot-55bb7f5d9d-klmjg    2/2       Running   0          3m
  ```

### 3. Usage samples

The demos of the simple usage of Istio with Kubernetes can be found at
* [Istio Ingress Controller](https://istio.io/docs/tasks/traffic-management/ingress.html)

So far the Istio Ingress demo has been verified on s390x with Kubernetes v1.8.6 version when the porting was conducted. Also note that all images used in the demo should be s390x compatible. Images pulled directly from the Internet cannot be used for s390x, using them on Linux on Z will lead to errors.    