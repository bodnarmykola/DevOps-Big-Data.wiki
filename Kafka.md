# DevOps Kafka training

***

## Prerequisites

* Three nodes (4 Gb per node recommended)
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
## Step 2 - Installing Zookeeper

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
## Step 3 - Installing and configuring Kafka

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

3. Setup Kafka memory setting in environment file

```
sudo touch /opt/kafka/config/kafka
```

```
KAFKA_HEAP_OPTS="-Xms512m -Xmx512m"
```

4. Create server.properties file for Kafka

```
#create a copy of existing propertie file
mv /opt/kafka/config/server.properties /opt/kafka/config/server.properties.orig
```

```
#broker.id must be a unic number
broker.id=1
num.network.threads=3
num.io.threads=8
socket.send.buffer.bytes=102400
socket.receive.buffer.bytes=102400
socket.request.max.bytes=104857600
log.dirs=/var/lib/kafka
num.partitions=1
num.recovery.threads.per.data.dir=1
offsets.topic.replication.factor=1
transaction.state.log.replication.factor=1
transaction.state.log.min.isr=1
log.retention.hours=168
log.segment.bytes=1073741824
log.retention.check.interval.ms=300000
#zookeeper.connect need to provide ip address of all three zookeeper server
zookeeper.connect=<ip address>:2181,<ip address>:2181,<ip address>:2181/kafka
#ip address of server where installed kafka
listeners=PLAINTEXT://<ip address>:9092
zookeeper.connection.timeout.ms=6000
group.initial.rebalance.delay.ms=0
delete.topic.enable = true
```

5. Add following environment to the environment file.

```
sudo vim /etc/environment
```

```
LOG_DIR="/var/log/kafka"
```

6. Ensure Permission of Directories

```
chown -R kafka:kafka /var/{lib,log}/kafka
```

7. Launching Kafka as a service on startup. For this, we will create a unit file in /etc/systemd/system directory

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

```
sudo systemctl daemon-reload
sudo systemctl enable kafka
```

8. Starting Kafka services on each instance

```
systemctl start kafka
systemctl status kafka
```

***
## Step 4 - Testing Kafka installation

In this step, you will test your Kafka installation. Specifically, you will publish and consume messages to make sure the Kafka server is behaving correctly.

Publishing messages in Kafka requires:

    A producer, who enables the publication of records and data to topics.
    A consumer, who reads messages and data from topics.

1. Create topics

```
/opt/kafka/bin/kafka-topics.sh --create --zookeeper 192.168.56.3:2181,192.168.56.4:2181,192.168.56.5:2181/kafka --replication-factor 3 --partitions 3 --topic test
```

2. Describe topics

```
/opt/kafka/bin/kafka-topics.sh --describe --zookeeper 192.168.56.3:2181,192.168.56.4:2181,192.168.56.5:2181/kafka --topic test
```

3. Publishing messages on test topic on one Kafka instance

```
/opt/kafka/bin/kafka-console-producer.sh --broker-list 192.168.56.3:9092,192.168.56.4:9092,192.168.56.5:9092 --topic test
````

4. Create a subscriber on test topic and listen from the beginning of the topic on another Kafka instance

```
/opt/kafka/bin/kafka-console-consumer.sh --bootstrap-server 192.168.56.3:9092,192.168.56.4:9092,192.168.56.5:9092 --topic test --from-beginning
```

***

## Step 5 - Installing KafkaT (Optional)

