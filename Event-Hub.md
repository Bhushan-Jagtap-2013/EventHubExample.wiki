## Event Hub over Web Application
* Platform as service, so no coding needed
* Large scale event handling and scaling
* Low latency < 1 second
* Built in support with another Azure tech
* 1 day retention of events and can be increased

## Event Hub vs IoT Hub
* **Communication:** Device to cloud and cloud to device communication in IoT hub
* **Protocols:** IoT hub support MQTT along with HTTPS, AMQP
* **# of connection:** IoT support millions of simultaneously connected devices
* **Device Management:** IoT hub as integrated device management support
* **Authentication:** IoT support individual authentication per device vs shared key access

## Project outline
* Application to send data to EventHub
* Application to read data from EventHub

## Event Hub Creation
* Namespace can group EventHub together upto 10
* 1 Throughput unit = 1 MB/s or 1000 events/s ingress AND 2 MB/s or 2000 events/s egress
* Auto inflate allows to increase throughput automatically. Manually decrease later.
* Distributed in partitions in Round Robin. # of partitions does not increase cost.
* Free 84 GB storage per day.
* #partitions = #concurrent readers.
* **Can not change number of partitions after creation.**
* Increase in partition increases number of concurrent connections.

## Development
- Create SAS token for EventHub instead of using one at EventHub Namespace.

## Setup for project
- Update connection string in App.json 

## EventHub Event Producer Application

<img width="395" alt="image" src="https://user-images.githubusercontent.com/17959728/174495872-da3ff445-1a35-4950-ad37-13b7ac4c0afa.png">

 
