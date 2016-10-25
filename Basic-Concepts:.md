## Basic Conecpts: 
### Characteristics of messaging services
* Messages can be consumed sync or async
* Consumers can filter which message they receive
* Messages are placed in Destination in sent order
* Message consumption order cannot be guaranteed

## Message Models:
* Point-to-Point or P2P (Queuing Model)
* Publisher-Subscriber or Pub-Sub (eg: Topic)

## Queue:
* A JMS Queue implements load balancer semantics. A single message will be received by exactly one consumer.
* If there are no consumers available at the time the message is sent it will be kept until a consumer is available that can process the message.
* If a consumer receives a message and does not acknowledge it before closing then the message will be redelivered to another consumer. A queue can have many consumers with messages load balanced across the available consumers.
* So Queues implement a reliable load balancer in JMS.
* Can be thought of as a staging area that contains messages that have been sent and are waiting to be read.
* Note that, contrary to what the name queue suggests, messages don't have to be delivered in the order sent. If the message driven bean pool contains more than one instance then messages can be processed concurrently and thus it is possible that a later message is processed sooner than an earlier one.
* A JMS queue only guarantees that each message is processed only once.

## Topic:
* A distribution mechanism for publishing messages that are delivered to multiple subscribers.
* A good analogy for this is an anonymous bulletin board.
* In JMS a Topic implements publish and subscribe semantics.
    * When you publish a message it goes to all the subscribers who are interested - so zero to many subscribers will receive a copy of the message.
    * Only subscribers who had an active subscription at the time the broker receives the message will get a copy of the message.