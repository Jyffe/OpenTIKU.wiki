# Setting up Apache Kafka

## Setting up Apache Kafka in Ubuntu Linux

### Setting up Java JDK 8

Install latest Java 8 JDK with

    sudo apt-get install openjdk-8-jdk

### Setting up Zookeeper

Install Zookeeper with

    sudo apt-get install zookeeper zookeeperd

Verify that Zookeeper is working with

    echo ruok | nc localhost 2181

Server should reply with "imok"

### Setting up Apache Kafka

Download the Apache Kafka e.g. with 

    wget https://www.apache.org/dyn/closer.cgi?path=/kafka/0.11.0.1/kafka_2.11-0.11.0.1.tgz

Create an installation directory for Kafka with

    sudo mkdir opt/kafka

Extract the downloaded Kafka installation package with

   sudo tar -xvf kafka_2.11-0.11.0.1.tgz -C /opt/kafka/

