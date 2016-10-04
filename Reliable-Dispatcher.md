## Contents

* [Introduction](https://github.com/wc2/micro-service-fabric/wiki/Reliable-Dispatcher#introduction)
* [IReliableDispatcher<T> and ReliableDispatcher<T>](https://github.com/wc2/micro-service-fabric/wiki/Reliable-Dispatcher#ireliabledispatcher-and-reliabledispatcher)
* [How to use](https://github.com/wc2/micro-service-fabric/wiki/Reliable-Dispatcher#how-to-use)
    * [Notes](https://github.com/wc2/micro-service-fabric/wiki/Reliable-Dispatcher#notes)
* [Example](https://github.com/wc2/micro-service-fabric/wiki/Reliable-Dispatcher#example)
    * [Create the app and counter service](https://github.com/wc2/micro-service-fabric/wiki/Reliable-Dispatcher#create-the-app-and-counter-service)
    * [Create a Web API to expose HTTP endpoints for querying and incrementing the counter](https://github.com/wc2/micro-service-fabric/wiki/Reliable-Dispatcher#create-a-web-api-to-expose-http-endpoints-for-querying-and-incrementing-the-counter)
    * [Create a controller for querying the counter](https://github.com/wc2/micro-service-fabric/wiki/Reliable-Dispatcher#create-a-controller-for-querying-the-counter)
    * [Modify the controller for incrementing the counter](https://github.com/wc2/micro-service-fabric/wiki/Reliable-Dispatcher#modify-the-controller-for-incrementing-the-counter)
    * [Wrapping up](https://github.com/wc2/micro-service-fabric/wiki/Reliable-Dispatcher#wrapping-up)

## Introduction

> the event loop, message dispatcher, message loop, message pump, or run loop is a programming construct that waits for and dispatches events or messages in a program

It's common for a piece of software to decouple the queueing of work from the execution of the work. Since queuing work tends to be quicker than performing the work itself, this can often increase the throughput of the system.

[Service Fabric](https://azure.microsoft.com/en-us/documentation/articles/service-fabric-overview/) supports [Reliable Services](https://azure.microsoft.com/en-us/documentation/articles/service-fabric-reliable-services-introduction/).

>For stateful services, the Reliable Services programming model allows you to consistently and reliably store your state right inside your service by using Reliable Collections. This is a simple set of highly available collection classes that will be familiar to anyone who has used C# collections. Traditionally, services needed external systems for Reliable state management. With Reliable Collections, you can store your state next to your compute with the same high availability and reliability you've come to expect from highly available external stores, and with the additional latency improvements that co-locating the compute and state provide.

The [MicroServiceFabric.Dispatcher](https://www.nuget.org/packages/MicroServiceFabric.Dispatcher/) package builds upon Service Fabric Reliable [Stateful] Services to provide a definition, `IReliableDispatcher<T>`, and an implementation `ReliableDispatcher<T>`, of a *reliable* dispatcher.

By using the `ReliableDispatcher<T>` you can separate out the boilerplating involved in establishing and maintaining a run loop and your domain logic: this is a very good thing!

A use-case for the `ReliableDispatcher<T>` is a micro service that performs some function on enqueued work.

## IReliableDispatcher and ReliableDispatcher

`IReliableDispatcher<T>` defines an interface for a component that implements a reliable dispatcher. `ReliableDispatcher<T>` implements this interface.

The `ReliableDispatcher<T>` class provides an implementation of a dispatcher using an `IReliableQueue<T>` to store the messages. It has a `RunAsync` method that accepts a `DispatcherTask<T>` that is invoked whenever an item is enqueued on the `IReliableQueue<T>`. Since the implementation uses an `IReliableQueue<T>` under the hood, items enqueued are dequeued and despatched in a [FIFO](https://en.wikipedia.org/wiki/FIFO_(computing_and_electronics)) basis.

## How to use

The `IReliableDispatcher<T>` defines two methods:

* `EnqueueAsync(T item);`
* `RunAsync(DispatcherTask<T> dispatcherTask, CancellationToken token);`

Work should be enqueued for dispatching using the `EnqueueAsync` method. When a call is made to `RunAsync`, the dispatcher will return a task that runs continuously until:

* Cancelled (via the passed `CancellationToken`);
* The `ReliableDispatcher<T>` is disposed (via `Dispose`); or
* An exception occurs.

To call `RunAsync` you will need to provide a `DispatcherTask<T>` delegate. This delegate will be invoked for every item enqueued. Delegates must have the following signature:

```Task DispatcherTask<in T>(ITransaction transaction, T item, CancellationToken cancellationToken)```

The delegate will be passed a reference to the `ITransaction` that was used to dequeue an item from the underlying `IReliableQueue<T>`. This helps to ensure the atomicity of the process. The `ITransaction` should be used whenever reliable state needs to be mutated within the same transactional scope as the dequeuing of the item.

### Notes

* The `ITransaction` passed to the `DispatcherTask<T>` delegate **should not be committed** by the delegate. This commit will be done by the `ReliableDispatcher<T>` once the delegate has completed its work.
* `ReliableDispatcher<T>` uses a `SemaphoreSlim` under the hood to prevent run cycles when there is no work to be done.
* A `Lazy<IReliableQueue<T>>` is used to construct an instance of `ReliableDispatcher<T>` instead of an instance of `IReliableQueue<T>` to facilitate scenarios where you want to construct instances of the dispatcher when constructing an instance of a stateful service. In these scenarios, injecting an instance of `IReliableQueue<T>` would fail because Service Fabric's `StateManager` is not in a ready state at the time of construction.

## Example

> **Info**: The code for this example can be found in the [Samples](https://github.com/wc2/micro-service-fabric/tree/master/Samples/CounterApp_ReliableDispatcher) folder of the repo.

In this example, we will create a Service Fabric **Stateful Service** that maintains a counter. The service will expose endpoints for incrementing and querying the current value of the counter. The incrementing of the counter will be split up into: enqueuing the request to increment the counter and performing the work of incrementing the counter. A `ReliableDispatcher<T>` will be used to for coordinating, running and dispatching the work.

It is assumed that you have an understanding of [Service Fabric Stateful Services](https://azure.microsoft.com/en-us/documentation/articles/service-fabric-reliable-services-introduction/) before you begin this example.

> **Info**: This example was written against **Service Fabric SDK 1.2** using **Visual Studio 2015**.

### Create the app and counter service

0. From **Visual Studio**, create a blank new **Service Fabric Application** and call it `CounterApp`.
0. You will be prompted to add a service: select a **Stateful Service** and call it `CounterService`.
0. Right-click over **Solution 'CounterApp'** and select **Add>New Project...**
0. Add a **Class Library** and call it `CounterService.Api`.
0. Remove `Class1` from `CounterService.Api`.
0. Add a reference to the `Microsoft.ServiceFabric.Services` NuGet package to `CounterService.Api`. We need this to allow us to connect to our service using Service Fabric's [Service Remoting](https://azure.microsoft.com/en-us/documentation/articles/service-fabric-reliable-services-communication-remoting/) feature.
0. In `CounterService.Api` add two new interfaces with the following definitions:

```
    public interface IIncrementCounter : Microsoft.ServiceFabric.Services.Remoting.IService
    {
        Task IncrementCounterAsync(int incrementBy);
    }

    public interface IQueryCounter : Microsoft.ServiceFabric.Services.Remoting.IService
    {
        Task<int> GetCounterAsync();
    }
```

`CounterService.Api` contains the interfaces to our `CounterService`. We will use this library and these interfaces later to establish a connection to **CounterService** via Service Fabric's [Service Proxy](https://azure.microsoft.com/en-us/documentation/articles/service-fabric-reliable-services-communication-remoting/) feature.

0. Add a reference to `CounterService.Api` in `CounterService`.
0. Add a reference to the `MicroServiceFabric.Dispatcher` NuGet package to `CounterService`.
0. Change the signature of the `CounterService` class to implement `IIncrementCounter` and `IQueryCounter`:

```
internal sealed class CounterService : StatefulService, IIncrementCounter, IQueryCounter
```

0. Construct an instance of `IReliableDispatcher<int>` and store it in a class-level field:

```
    private readonly IReliableDispatcher<int> _reliableDispatcher;

    public CounterService(StatefulServiceContext context)
        : base(context)
    {
        _reliableDispatcher = new ReliableDispatcher<int>(
            new Lazy<IReliableQueue<int>>(() => StateManager.GetOrAddAsync<IReliableQueue<int>>("CounterIncrements").Result),
            new TransactionFactory(StateManager));
    }
```

0. Implement the endpoint for enqueuing the work for incrementing the counter:

```
    Task IIncrementCounter.IncrementCounterAsync(int incrementBy)
    {
        return _reliableDispatcher.EnqueueAsync(incrementBy);
    }
```

0. Override `RunAsync` to run the `ReliableDispatcher<int>`, dispatching the work to the `IncrementCounterAsync` method:

```
    protected override Task RunAsync(CancellationToken cancellationToken)
    {
        return _reliableDispatcher.RunAsync(IncrementCounterAsync, cancellationToken);
    }
```

0. Implement the delegate for actually incrementing the counter:

```
    private async Task IncrementCounterAsync(ITransaction transaction, int incrementCounterBy, CancellationToken cancellationtoken)
    {
        var counters = await StateManager.GetOrAddAsync<IReliableDictionary<string, int>>("Counters").ConfigureAwait(false);
        await counters.AddOrUpdateAsync(transaction, "Counter", incrementCounterBy, (key, value) => value + incrementCounterBy).ConfigureAwait(false);
        // Note: no need to commit the transaction as this will happen automatically in the ReliableDispatcher.
    }
```

0. Implement the endpoint for querying the counter's current value:

```
    async Task<int> IQueryCounter.GetCounterAsync()
    {
        var counters = await StateManager.GetOrAddAsync<IReliableDictionary<string, int>>("Counters").ConfigureAwait(false);
        int counter;

        using (var transaction = StateManager.CreateTransaction())
        {
            var counterValue = await counters.TryGetValueAsync(transaction, "Counter").ConfigureAwait(false);
            counter = counterValue.HasValue
                ? counterValue.Value
                : 0;
            await transaction.CommitAsync().ConfigureAwait(false);
        }

        return counter;
    }
```

0. Finally, add a **Service Remoting** listener by overriding `CreateServiceReplicaListeners` (this will allow Service Fabric to use Service Remoting to create client connections to the service):

```
    using using Microsoft.ServiceFabric.Services.Remoting.Runtime;
    ...
    protected override IEnumerable<ServiceReplicaListener> CreateServiceReplicaListeners()
    {
        return new[] { new ServiceReplicaListener(this.CreateServiceRemotingListener) };
    }
```

If you've followed this far, then your class should look something like [this](https://github.com/wc2/micro-service-fabric/blob/master/Samples/CounterApp_ReliableDispatcher/CounterService/CounterService.cs).

### Create a Web API to expose HTTP endpoints for querying and incrementing the counter

Now we have an app, `CounterApp`, that contains a stateful service, `CounterService`, that can maintain a counter whose value can be queried and incremented. We're now going to create a Web Api client that can interact with this service so that we can see it working.

0. Right-click over **Services** under **CounterApp** and select **Add>New Service Fabric Service...**
0. Select **Stateless Web API** and call it **CounterWebApi**.
0. Add a reference to `CounterService.Api` in `CounterWebApi`.

### Create a controller for querying the counter

0. Add a new class called `CounterController` to the `Controllers` folder, inheriting from `System.Web.Http.ApiController`.
0. Construct an instance of `IQueryCounter` using Service Fabric's `ServiceProxy` helper and store it in a class-level field:

```
    private readonly IQueryCounter _queryCounter;

    public CounterController()
    {
        var serviceUri = new Uri("fabric:/CounterApp/CounterService");
        var partitionKey = new ServicePartitionKey(0);
        _queryCounter = ServiceProxy.Create<IQueryCounter>(serviceUri, partitionKey);
    }
```

0. Add a method for getting the current counter from the CounterService:

```
    public async Task<IHttpActionResult> Get()
    {
        var counter = await _queryCounter.GetCounterAsync().ConfigureAwait(false);
        return Ok(counter);
    }
```

We now have a http endpoint to act as an interface to our CounterService for querying the current value of the counter. Let's now create an endpoint for incrementing the counter.

### Modify the controller for incrementing the counter

0. Construct an instance of `IIncrementCounter` using Service Fabric's `ServiceProxy` helper and store it in a class-level field:

```
    private readonly IIncrementCounter _incrementCounter;

    public CounterController()
    {
        var serviceUri = new Uri("fabric:/CounterApp/CounterService");
        var partitionKey = new ServicePartitionKey(0);
        _queryCounter = ServiceProxy.Create<IQueryCounter>(serviceUri, partitionKey);
        _incrementCounter = ServiceProxy.Create<IIncrementCounter>(serviceUri, partitionKey);
    }
```

0. Add a method for posting a value for increment the counter by using the CounterService:

```
    public async Task<IHttpActionResult> Post([FromBody] int incrementCounterBy)
    {
        await _incrementCounter.IncrementCounterAsync(incrementCounterBy).ConfigureAwait(false);
        return Ok();
    }
```

If you've followed along, then your class should look something like [this](https://github.com/wc2/micro-service-fabric/blob/master/Samples/CounterApp_ReliableDispatcher/CounterWebApi/Controllers/CounterController.cs).

### Wrapping up

You should now have a Service Fabric app, `CounterApp`, with a stateful service, `CounterService`, that can maintain a counter that can be queried or incremented by an arbitrary value. We have added a Web Api for providing http endpoints for interfacing with this service. You can make `GET` requests to `api/counter` to get the current value and `POST` integer values to `api/counter` to increment the value of the counter by some arbitrary value.

Under the hood, `CounterService` is using a `ReliableDispatcher<int>` to decouple requests to increment the counter with the actual work of incrementing the counter.

This is a trivial example, but should serve to illustrate how to use the `ReliableDispatcher<T>` class. In this example, we actually built Reliable Dispatcher Service. Since this is a common scenario, an abstract `StatefulDispatcherService<T>`, is provided for use to encapsulate this behaviour.

See [Dispatcher Services](https://github.com/wc2/micro-service-fabric/wiki/Dispatcher-Services) for further details.