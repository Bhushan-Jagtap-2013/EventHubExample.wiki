- Consumer can read events from specific offset in partition.

## Consumer Group
- Separate the consumers by group.
- Just have one active connection per partition per consumer group.
- Like select * view on the Event Hub.
- Upto 20 consumer groups.

## Partitions
- Set the number of your partitions to the anticipated number of concurrent consumers.