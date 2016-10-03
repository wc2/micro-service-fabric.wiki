> the event loop, message dispatcher, message loop, message pump, or run loop is a programming construct that waits for and dispatches events or messages in a program

It's common for a piece of software to decouple the queueing of work from the execution of the work. Since queuing work tends to be quicker than performing the work itself, this can often increase the throughput of the system.

[Service Fabric](https://azure.microsoft.com/en-us/documentation/articles/service-fabric-overview/) supports [Reliable Services](https://azure.microsoft.com/en-us/documentation/articles/service-fabric-reliable-services-introduction/).

>For stateful services, the Reliable Services programming model allows you to consistently and reliably store your state right inside your service by using Reliable Collections. This is a simple set of highly available collection classes that will be familiar to anyone who has used C# collections. Traditionally, services needed external systems for Reliable state management. With Reliable Collections, you can store your state next to your compute with the same high availability and reliability you've come to expect from highly available external stores, and with the additional latency improvements that co-locating the compute and state provide.

The [MicroServiceFabric.Dispatcher](https://www.nuget.org/packages/MicroServiceFabric.Dispatcher/) package builds upon Service Fabric Reliable [Stateful] Services to provide a definition, `IReliableDispatcher<T>`, and an implementation `ReliableDispatcher<T>`, of a *reliable* dispatcher.

## IReliableDispatcher and ReliableDispatcher

`IReliableDispatcher<T>` defines an interface for a component that implements a reliable dispatcher. `ReliableDispatcher<T>` implements this interface.

The `ReliableDispatcher<T>` class provides an implementation of a dispatcher using an `IReliableQueue<T>` to store the messages. It has a `RunAsync` method that accepts a `DispatcherTask<T>` that is invoked whenever an item is enqueued on the `IReliableQueue<T>`.

By using the `ReliableDispatcher<T>` you can separate out the boilerplating involved in establishing and maintaining a run loop and your domain logic: this is a very good thing!

A use-case for the `ReliableDispatcher<T>` is a micro service that performs some function on enqueued work.

## How to use

The `IReliableDispatcher<T>` defines two methods:

* `EnqueueAsync(T item);`
* `RunAsync(DispatcherTask<T> dispatcherTask, CancellationToken token);`

Work should be enqueued for dispatching using the `EnqueueAsync` method.