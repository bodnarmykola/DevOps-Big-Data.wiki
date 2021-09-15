# DevOps Kafka training

***

## Prerequisites

* Three node (4 Gb per node recommended)
* Disk space (min 30GB per node)
* Ubuntu 20.04
* Kafka 2.6.2
* OpanJDK 11
* SSH access

***
## Step 1 - Verifying prerequisites

1. On all instances you need to setup hosts files with FQDN names to resolve local DNS names on each node (as explained [here](https://github.com/DigitalOcean-User-Projects/Articles-and-Tutorials/blob/master/set_hostname_fqdn_on_ubuntu_centos.md#setting-the-fully-qualified-domain-name-fqdn)) and also remove this line 127.0.1.1<---->"node name"

2. Disable firewall

```
sudo service ufw stop && sudo ufw disable
```

3. Check Java configuration

```
update-alternatives --display java
update-alternatives --display javac
java –version
```

***
## Step 2 - Install Zookeeper

ZooKeeper is a centralized service for maintaining configuration information, naming, providing distributed synchronization, and providing group services. Kafka uses Zookeeper for maintaining heart beats of its nodes, maintain configuration, and most importantly to elect leaders.

1. Download and unpack Zookeeper package

```
wget https://downloads.apache.org/zookeeper/stable/apache-zookeeper-3.6.3-bin.tar.gz -P /opt
tar -xf /opt/apache-zookeeper-3.6.3-bin.tar.gz -C /opt
ln -s /opt/apache-zookeeper-3.6.3-bin /opt/zookeeper
```

2. Create the new Zookeeper user and group using the command

```
adduser --disabled-password zookeeper
```

3. Create zookeeper directory under /var/lib for storing the state associated with the ZooKeeper server and another zookeeper directory under /var/log for Zookeeper logs. Both of the directory ownership need to be changed as zookeeper

```
mkdir /var/{lib,log}/zookeeper
chown -R zookeeper:zookeeper /var/{lib,log}/zookeeper
```

4. Create the server id for the ensemble. Each Zookeeper server should have a unique number in the myid file within the ensemble and should have a value between 1 and 255.

```
sudo ip a | grep '192.168.56.' | grep -Po 'inet \K[\d.]+' | grep -o '.$' > /var/lib/zookeeper/myid
```

5. Go to the conf folder under the Zookeeper home directory (location of the Zookeeper directory after Archive has been unzipped/extracted). By default, a sample conf file with name zoo_sample.cfg will be present in conf directory. You need to make a copy of it with name zoo.cfg as shown below, and edit new zoo.cfg as described across all three Ubuntu machines.

```
cd /opt/zookeeper/conf
cp zoo_sample.cfg zoo.cfg
```

and change zoo.cfg like below

```
tickTime=2000
initLimit=10
syncLimit=5
dataDir=/var/lib/zookeeper
clientPort=2181
autopurge.snapRetainCount=3
autopurge.purgeInterval=1
server.<id>=<node1 ip or dns name>:2888:3888
server.<id>=<node2 ip or dns name>:2888:3888
server.<id>=<node3 ip or dns name>:2888:3888
```

6. Setup logging in log4.properties.

```
vi /opt/zookeeper/conf/log4j.properties
```

```
zookeeper.log.dir=/var/log/zookeeper
zookeeper.tracelog.dir=/var/log/zookeeper
log4j.rootLogger=INFO, CONSOLE, ROLLINGFILE
```

7. Add following environment variables to the environment file.

```
sudo vi /etc/environment
```

```
ZOO_LOG_DIR="/var/lib/zookeeper"
SERVER_JVMFLAGS="-Xms256m -Xmx256m -XX:+UseG1GC -XX:+PrintGCDetails -XX:+PrintGCDateStamps -XX:+PrintGCApplicationStoppedTime -XX:+PrintGCApplicationConcurrentTime -Xloggc:/var/lib/zookeeper/zookeeper_gc.log -XX:+UseGCLogFileRotation -XX:NumberOfGCLogFiles=7 -XX:GCLogFileSize=10M"
```

8. Start zookeeper in all three nodes one by one, using the following command:

```
chown -R zookeeper:zookeeper /var/{lib,log}/zookeeper #just to be sure
/opt/zookeeper/bin/zkServer.sh start
```

9. Verify the Zookeeper Cluster and Ensemble
  
In Zookeeper ensemble out of three servers, one will be in leader mode and other two will be in follower mode. You can check the status by running the following commands.

```
/opt/zookeeper/bin/zkServer.sh status
```

***
## Step 3 - Install Kafka

1. Creating a User for Kafka

Because Kafka can handle requests over a network, your first step is to create a dedicated user for the service. This minimizes damage to your Ubuntu machine in the event that someone compromises the Kafka server. We will create a dedicated kafka user in this step.

```
sudo adduser --disabled-password kafka
```

Next, add the kafka user to the sudo group with the adduser command. You need these privileges to install Kafka’s dependencies:

```
sudo adduser kafka sudo

```

Log into the account using su:

```
su -l kafka
```

2. Downloading and Extracting the Kafka Binaries

```
curl https://downloads.apache.org/kafka/2.6.2/kafka_2.13-2.6.2.tgz -P /opt
tar -xf /opt/kafka_2.13-2.6.2.tgz -C /opt
ln -s /opt/kafka_2.13-2.6.2 /opt/kafka
```

3. Launching Kafka as a service on startup. For this, we will create a unit file in /etc/systemd/system directory

```
sudo touch /etc/systemd/system/kafka.service
```

```
[Unit]
Description=Apache Kafka
Requires=network.target
After=network.target

[Service]
Type=simple
EnvironmentFile=/opt/kafka/config/kafka
ExecStart=/opt/kafka/bin/kafka-server-start.sh /opt/kafka/config/server.properties
ExecStop=/opt/kafka/bin/kafka-server-stop.sh
Restart=on-failure
User=kafka
Group=kafka
SuccessExitStatus=143

[Install]
WantedBy=multi-user.target
```

