**Micro Service Fabric** is a collection of packages designed to help you to achieve common tasks when writing micro services using Microsoft's [Service Fabric](https://azure.microsoft.com/en-us/documentation/services/service-fabric/).

These tasks include:

* Bootstrapping a [Reliable Actor](https://azure.microsoft.com/en-us/documentation/articles/service-fabric-reliable-actors-introduction/);
* Bootstrapping a [Stateful Service](https://azure.microsoft.com/en-us/documentation/articles/service-fabric-reliable-services-introduction/);
* Bootstrapping a [Stateless Service](https://azure.microsoft.com/en-us/documentation/articles/service-fabric-reliable-services-introduction/);
* Bootstrapping an [OWIN](http://owin.org/) Stateless Service;
* Creating a dispatcher service; and
* Implementing a reliable [dispatcher](https://en.wikipedia.org/wiki/Event_loop).

## Bootstrapping

When you add a blank new service to a Service Fabric application, it adds boilerplating, dependant upon which type of service you add (Stateless Service, Stateful Service, Actor or OWIN-hosted Stateless Service). Out of the box, this does not include easy support for dependency injection, which can hinder encapsulation and SOLID.

The bootstrapping components that **Micro Service Fabric** includes provides for bootstrapping services using dependency injection containers, which are easy to configure.

See the appropriate page for details on how to bootstrap the different Reliable Services and Actors that Service Fabric supports.

## Dispatcher services and the Reliable Dispatcher

> the event loop, message dispatcher, message loop, message pump, or run loop is a programming construct that waits for and dispatches events or messages in a program

[MicroServiceFabric.Dispatcher](https://www.nuget.org/packages/MicroServiceFabric.Dispatcher/) provides the `ReliableDispatcher<T>`.  `ReliableDispatcher<T>` implements a message dispatcher that uses a Service Fabric [`IReliableQueue`](https://msdn.microsoft.com/en-us/library/azure/dn971527.aspx?f=255&MSPPError=-2147217396) to provide reliable message queuing and dispatches those messages to a configurable task for processing.

See [Reliable Dispatcher](https://github.com/wc2/micro-service-fabric/wiki/Reliable-Dispatcher) for details on the `ReliableDispatcher<T>`.

The package also provides an abstract base class, `StatefulDispatcherService<T>`, for creating services that use an `IReliableDispatcher<T>` for queuing and dispatching work to a delegate.

See [Dispatcher Services](https://github.com/wc2/micro-service-fabric/wiki/Dispatcher-Services) for details on how to create a service using an `IReliableDispatcher<T>`.