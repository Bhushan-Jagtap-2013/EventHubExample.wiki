- Consumer can read events from specific offset in partition.

## Consumer Group
- Separate the consumers by group.
- Just have one active connection per partition per consumer group.
- Like select * view on the Event Hub.
- Upto 20 consumer groups.

## Partitions
- Set the number of your partitions to the anticipated number of concurrent consumers.

## Event Hub Processor Client vs Host class
- Client is direct way and gives access to partition.
- Abstraction and uses client underneath.
- IProcessorImplementation.
- Allow Azure block storage to store offset.
- Host allows **reader synchronization** for scaling.