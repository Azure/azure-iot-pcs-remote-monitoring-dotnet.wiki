TO DO

Network configuration
=====================

The network configuration depends on the way microservices are deployed. Here's a quick summary.

* The service is launched from an IDE: use correct port, see the list below. When launching multiple microservices, they listen all on 127.0.0.1, each on a different port.
* The service is running via Docker or Docker compose in a development environment: use port 8080 internally, and map the port externally using the list below. When launching multiple microservices, they listen all on 127.0.0.1, each on a different port.
* The service is running in Kubernetes: use port 8080. When launching multiple microservices, each has a dedicated IP.
* The service is running in Mesos/Marathon: use port 8080 internally, and service discovery externally (typically ports 10000+). When running multiple microservices, IP and Ports are assigned automatically by Marathon.

Public services:
* 9001: PCS Authentication web service
* 9002: IoT Hub Manager web service
* 9003: Device Simulation web service
* 9004: Device Telemetry web service
* 9005: PCS UI Config web service
* 9006: UX analytics

Internal services:
* 9021: Authentication adapter web service
* 9022: Storage Adapter web service
* 9023: D2C Streaming web service