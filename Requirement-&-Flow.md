# ![](https://github.com/PiDayTeam6/IoT/blob/master/pidaydiagram1.png)
## A) A simple application on the Pi that will take event data (from user input or other data) and publish via MQTT to "t6mo".  It will also subscribe via MQTT from "t6mt" and display the received data on the screen.
## Using Raspbian as the alternate OS: This works with the cellular modem.  [Dennis]
## B) Google Cloud MQTT broker ("Agosto open source IoT Message Broker" https://www.agosto.com/mqtt/) connected to Google pub/sub using Rabbit MQ.  It will provide message queues "t6mo" for the data sent from the Pi and "t6mt" for data sent to the Pi. [Naoki]
## C) A simple cloud application that subscribes via Google pub/sub to "t6mo" and then sends the data received back (with an "echo:" prefix) publish to "t6mt". [Naoki]

# Google IoT Cloud
## Architecture
 
## Service Endpoint
### Host: 104.196.247.143
### Port: 1883
### Protocol: MQTT