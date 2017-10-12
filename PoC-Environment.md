# Setting up Apache Kafka

## Setting up Apache Kafka in Ubuntu VM

### Setting up Java JDK 8

Install latest Java 8 JDK with

    sudo apt-get install openjdk-8-jdk

### Setting up Zookeeper

Install Zookeeper with

    sudo apt-get install zookeeper zookeeperd

Verify that Zookeeper is working with

    echo ruok | nc localhost 2181

Server should reply with "imok"

### Download Apache Kafka

    wget https://kafka.apache.org/

