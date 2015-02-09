# Preparing your own Cloud image
If you don't want to use the prepared benchmark image and you want to build your own you have to follow the next steps:
1. Install apache ant and apache maven. A useful guide of how to install them is found here:
[http://www.unixmen.com/install-apache-ant-maven-tomcat-centos-76-5/](http://www.unixmen.com/install-apache-ant-maven-tomcat-centos-76-5/)

2. Download the benchmark source code from my forked repository or the original repository:
[https://github.com/jbellis/YCSB ](https://github.com/jbellis/YCSB )

3. Once we have the source code for the benchmark, go to its directory and build it using apache maven:
`mvn clean package`. To build it you must have Java 1.6 installed as the benchmark is not yet compatible with Java 1.7.

4. Install the db you will use for your experiments. In our case, we install apache cassandra for our testing environment.

5. Once the db is installed we may check if the benchmark works with `./bin/ycsb shell basic`