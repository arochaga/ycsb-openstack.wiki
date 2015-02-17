# Preparing your own Cloud image
If you don't want to use the prepared benchmark image and you want to build your own you have to follow the next steps:
1. Install apache ant and apache maven. A useful guide of how to install them is found here:
[http://www.unixmen.com/install-apache-ant-maven-tomcat-centos-76-5/](http://www.unixmen.com/install-apache-ant-maven-tomcat-centos-76-5/)

2. Download the benchmark source code from my forked repository or the original repository:
[https://github.com/jbellis/YCSB ](https://github.com/jbellis/YCSB )

3. Once we have the source code for the benchmark, go to its directory and build it using apache maven:
`mvn clean package`. To build it you must have Java 1.6 installed as the benchmark is not yet compatible with Java 1.7.

4. Install the db you will use for your experiments. In our case, we install apache cassandra for our testing environment. In order to be compatible with the db layer, we must use a CQL-compatible cassandra version.

5. Create the following table and keyspace for the experiments using the ´cqlsh´ tool.
 
`create keyspace ycsb WITH REPLICATION = {'class' : 'SimpleStrategy', 'replication_factor': 1 };`

`create table ycsb.usertable (
        y_id varchar primary key,
        field0 blob,
        field1 blob,
        field2 blob,
        field3 blob,
        field4 blob,
        field5 blob,
        field6 blob,
        field7 blob,
        field8 blob,
        field9 blob);`

Once the db is installed we may check if the benchmark works with `./bin/ycsb shell basic`
You may save your image from OpenStack Glance into a file to upload it to other OpenStack environments using:
`glance --os-image-api-version 2 image-download --file FILE-NAME IMAGE-TO-SAVE-ID`

# Running the benchmark
Once you have prepared your own benchmark image, or if on the other hand you are using the prepared YCBS-OpenStack image, you must follow these steps:

1. Ensure that the cassandra db is running. You may do this by checking if the `cqlsh` connects to the db server or by using `ps aux | grep cassandra`. If cassandra is not running, launch it by simply using `sudo cassandra`.

2. Decide the type of workload you are going to use for your experiment by modifying any of the text files in ´YCSB-compilation/workloads´. It's really important that you specify in `host_ip` the IP address of the db that will be accessed by the benchmark. Generally we access to a local db so `host_ip=127.0.0.1`

3. Load data in the db for the experiment by going to the YCSB directory and running: `./bin/ycsb load cassandra-cql -P workloads/workloadb`

4. Run the benchmark using `./bin/ycsb run cassandra cql -P workloads/workloadb -target 100 -threads 10`. You must determine the correct workload file for your experiment, the number of target operation per minute you want and the number of parallel threads that will be simultaneously accessing to the db. 

#Automating an experiment
A script called `ycsb-experiment.sh` has been done to automate the steps needed to run the benchmark including the initialization of the database. This script allows the design of complex experiments in cloud environments with several independent virtual machines like OpenStack without human interaction. The script may be downloaded from the repository in case you have built your own cloud image, or in `/home/centos/ycsb-experiment.sh` if you are using the already built image.

The usage of the script is really simple:
`./ycsb-experiment workload_file -threads 10 -target 100`
* `workload_file` should be a file located in `YCSB-compilation/workloads` specifying the attributes of the workload's experiment
* `-threads` is an optional argument and specifies the number of threads that will query the db simultaneously. `default = 1`
* `-target` also an optional argument and specifies the target number of operation per minutes that the benchmark should try to achieve. `default = 100`

#Running an OpenStack automate experiment
### Isolate OpenStack Experiment
To run an isolate OpenStack Experiment where you only have to run a few virtual machines with the benchmark independently, yo may do it through the Horizon dashboard or running the following commands in OpenStack's command-line interface:

`nova boot --flavor 2 --image ycsb-cloud-final --key-name SSH-KEY --user-data
INIT-SCRIPT.SH                                                                   
--security-groups default VM-NAME --nic net-id=NET-ID`

`nova floating-ip-associate VM-NAME FLOATING-IP`

You must change the attributes according to your OpenStack config and the characteristics of your experiment


### Automate OpenStack Experiment
Constant work in progress...