# Introduction
Google Cloud provides a messaging platform called [PUB/SUB](https://cloud.google.com/pubsub/docs/). There are two approaches to use the messaging platform for your IoT application:
- Publish or consume messages directly to PUB/SUB using a Google PUB/SUB client.
- Install an MQTT gateway for Google PUB/SUB and let application communicate using an MQTT client.

For the first approach, Google provides PUB/SUB client libraries with major languages such as JavaScript, Java, Python, etc.

Many of IoT device supports MQTT for messaging and Google PUB/SUB is not compatible to MQTT. This document describes Google Cloud Platform setup for the second approach. It enables IoT devices communicate with Google PUB/SUB over MQTT.

# Overview
Following diagram illustrates outline of MQTT on Google PUB/SUB to install. An MQTT message sent to topic T6MO/# would be forwarded to a PUB/SUB topic t6mo. A message to PUB/SUB topic to-gateway goes to an MQTT topic. Topic name is specified by attribute "topic" (its value would be the topic on MQTT server).

Three steps are necessary to install MQTT gateway on Google PUB/SUB:
![](https://github.com/PiDayTeam6/IoT/blob/master/pidayarch1.png)
1. Setup Google Cloud Platform to enable PUB/SUB.
1. Install RabbitMQ.
1. Install Agosto MQTT gateway.

# Installation Steps
## Starting Google Cloud PUB/SUB
1. From documentation page https://cloud.google.com/pubsub/docs/, click ENABLE THE API button.
1. Select your project.
1. Verification: Do following using gcloud command line tool:

```
gcloud beta pubsub topics create myTopic
gcloud beta pubsub subscriptions create --topic myTopic mySubscription
gcloud beta pubsub topics publish myTopic "hello"
gcloud beta pubsub subscriptions pull --auto-ack mySubscription
```

## Install and Configure RabbitMQ on GCP
### Preparation
Compute Engine Instance to use must have permission to use PUB/SUB API. Do following
1. Go to GCP management console.
1. Select the VM instance.
1. Stop the instance.
1. Edit the instance → Service account → Allow full API access to all Google Cloud services.

### Installation and Configuration
```
# install RabbitMQ
googlecloud@instance-1:~$ echo 'deb http://www.rabbitmq.com/debian/ testing main' | sudo tee /etc/apt/sources.list.d/rabbitmq.list
googlecloud@instance-1:~$ wget -O- https://www.rabbitmq.com/rabbitmq-release-signing-key.asc | sudo apt-key add -
googlecloud@instance-1:~$ sudo apt-get update
googlecloud@instance-1:~$ sudo apt-get install -y rabbitmq-server


# configure RabbitMQ
googlecloud@instance-1:~$ sudo rabbitmq-plugins enable rabbitmq_management rabbitmq_management_agent rabbitmq_mqtt
googlecloud@instance-1:~$ netstat -an | grep 15672
tcp        0      0 0.0.0.0:15672           0.0.0.0:*               LISTEN

# create initial users
googlecloud@instance-1:~/rabbitmq$ cat config-mq 
#!/bin/sh

# create Rabbit user accounts
sudo rabbitmqctl delete_user guest
sudo rabbitmqctl add_user admin admin
sudo rabbitmqctl set_user_tags admin administrator
sudo rabbitmqctl set_permissions admin ".*" ".*" ".*"
sudo rabbitmqctl add_user test test
sudo rabbitmqctl set_permissions test ".*" ".*" ".*"
googlecloud@instance-1:~/rabbitmq$ ./config-mq
```

## Install GCP IoT Adapter
The latest .deb file is available from https://github.com/Agosto/gcp-iot-adapter/releases
```
googlecloud@instance-1:~$ cd
googlecloud@instance-1:~$ mkdir gcp-iot-adapter
googlecloud@instance-1:~$ cd !$
cd gcp-iot-adapter
googlecloud@instance-1:~/gcp-iot-adapter$ wget https://github.com/Agosto/gcp-iot-adapter/releases/download/1.0.2/gcp-iot-adapter_1.0.2-1.deb
googlecloud@instance-1:~/gcp-iot-adapter$ sudo dpkg -i gcp-iot-adapter_1.0.2-1.deb
```

Edit the config: /etc/gcp-iot-adapter.conf, make sure these items are correct:

* amqp_pubsub.pubsub_project_prefix → put your project name
* amqp_pubsub.ampq_conn_options.username (should be correct for this demo) → Default "test" should be fine
* amqp_pubsub.ampq_conn_options.password (should be correct for this demo) → Replace by your password

You need your GCP project name here. Go to the GCP Console to find one or type following command.
```
$ gcloud config get-value project
```

Start the gcp-io-adapter:
```
googlecloud@instance-1:~/gcp-iot-adapter$ sudo /etc/init.d/gcp-iot-adapter restart
mkdir: created directory ‘/opt/gcp-iot-adapter/running-config’
Node 'amqp_pubsub@instance-1' not responding to pings.
Stopping service…
Starting service…
copying /opt/gcp-iot-adapter/releases/1.0.2/amqp_pubsub.conf to /opt/gcp-iot-adapter/running-config/amqp_pubsub.conf ...
using /opt/gcp-iot-adapter/running-config/amqp_pubsub.conf to populate "/opt/gcp-iot-adapter/running-config".
Service started
googlecloud@instance-1:~/gcp-iot-adapter$ netstat -an | grep 1883
tcp6       0      0 :::1883                 :::*                    LISTEN     
```

Lastly, you need to open port 1883 on GCP firewall. Follow the instruction in the link below:

https://console.cloud.google.com/networking/firewalls/add

## Verification
An example PUB/SUB message handler is available:
https://github.com/aerisiot/google-pubsub-client

This program

* Receives a message coming through device -> MQ broker -> PUB/SUB 
* And echo back to PUB/SUB -> MQ broker -> device.