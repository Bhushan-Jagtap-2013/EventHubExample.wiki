- Consumer can read events from specific offset in partition.

## Consumer Group
- Separate the consumers by group.
- Just have one active connection per partition per consumer group.
- Like select * view on the Event Hub.
- Upto 20 consumer groups.

## Partitions
- Set the number of your partitions to the anticipated number of concurrent consumers.
- Events are only ordered within partitions.
- **If event order is required**, use event partition key to send single type of events. But restricts the consumer side scaling.

## Event Hub Processor Client vs Host class
- Client is direct way and gives access to partition.
- Abstraction and uses client underneath.
- IProcessorImplementation.
- Allow Azure block storage to store offset.
- Host allows **reader synchronization** for scaling. Partitions are shared between multiple running instances automatically. Allows scaling.