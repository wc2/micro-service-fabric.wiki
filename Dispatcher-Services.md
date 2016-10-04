## Contents

* [Introduction](https://github.com/wc2/micro-service-fabric/wiki/Dispatcher-Services#introduction)
* [StatefulDispatcherService](https://github.com/wc2/micro-service-fabric/wiki/Dispatcher-Services#statefuldispatcherservice)
* [How to use](https://github.com/wc2/micro-service-fabric/wiki/Dispatcher-Services#how-to-use)
    * [Notes](https://github.com/wc2/micro-service-fabric/wiki/Dispatcher-Services#notes)
* [Example](https://github.com/wc2/micro-service-fabric/wiki/Dispatcher-Services#example)
    * [Create the app and counter service](https://github.com/wc2/micro-service-fabric/wiki/Dispatcher-Services#create-the-app-and-counter-service)
    * [Create a Web API to expose HTTP endpoints for querying and incrementing the counter](https://github.com/wc2/micro-service-fabric/wiki/Dispatcher-Services#create-a-web-api-to-expose-http-endpoints-for-querying-and-incrementing-the-counter)
    * [Create a controller for querying the counter](https://github.com/wc2/micro-service-fabric/wiki/Dispatcher-Services#create-a-controller-for-querying-the-counter)
    * [Modify the controller for incrementing the counter](https://github.com/wc2/micro-service-fabric/wiki/Dispatcher-Services#modify-the-controller-for-incrementing-the-counter)
    * [Wrapping up](https://github.com/wc2/micro-service-fabric/wiki/Dispatcher-Services#wrapping-up)

## Introduction

> the event loop, message dispatcher, message loop, message pump, or run loop is a programming construct that waits for and dispatches events or messages in a program

It's common for a piece of software to decouple the queueing of work from the execution of the work. Since queuing work tends to be quicker than performing the work itself, this can often increase the throughput of the system.

[Service Fabric](https://azure.microsoft.com/en-us/documentation/articles/service-fabric-overview/) supports [Reliable Services](https://azure.microsoft.com/en-us/documentation/articles/service-fabric-reliable-services-introduction/).

>For stateful services, the Reliable Services programming model allows you to consistently and reliably store your state right inside your service by using Reliable Collections. This is a simple set of highly available collection classes that will be familiar to anyone who has used C# collections. Traditionally, services needed external systems for Reliable state management. With Reliable Collections, you can store your state next to your compute with the same high availability and reliability you've come to expect from highly available external stores, and with the additional latency improvements that co-locating the compute and state provide.

The [MicroServiceFabric.Dispatcher](https://www.nuget.org/packages/MicroServiceFabric.Dispatcher/) package builds upon Service Fabric Reliable [Stateful] Services to provide an abstract service, `StatefulDispatcherService<T>`, of a service that implements a *reliable* dispatcher.

`StatefulDispatcherService<T>` encapsulates away the logic and boilerplating required to define a stateful service that runs a reliable dispatcher, meaning you just need to writing your domain logic: this is a very good thing!

## StatefulDispatcherService

`StatefulDispatcherService<T>` defines an abstract base class that you can inherit from when you want to build a stateful service that runs a reliable dispatcher. Under the hood, `StatefulDispatcherService<T>` requires an instance of an `IReliableDispatcher<T>` when constructing. It is intended that this be done by a dependency injection framework and you are encouraged to consider [bootstrapping your stateful service](https://github.com/wc2/micro-service-fabric/wiki/Bootstrapping-Stateful-Services).

The `StatefulDispatcherService<T>` abstract base class exposes a field, `ReliableDispatcher`, that should be used to enqueue items. The abstract base class also defines an abstract method, `OnItemDispatchedAsync` that should be overridden in classes that inherit from the base class. `OnItemDispatched` is invoked by the service whenever an item is enqueued on `ReliableDispatcher`.

> **Info**: See [Reliable Dispatcher](https://github.com/wc2/micro-service-fabric/wiki/Reliable-Dispatcher) for further information.

## How to use

The `StatefulDispatcherService<T>` abstract base class defines a single abstract method:

* `OnItemDispatchedAsync`

Work should be enqueued using `EnqueueAsync` method on the `ReliableDispatcher` field. `StatefulDispatcherService<T>` is configured such that when a call is made to `EnqueueAsync` the dispatcher will invoke `OnItemDispatchedAsync`.

`OnItemDispatchedAsync` will be passed a reference to the ITransaction that was used to dequeue an item from the underlying IReliableQueue<T>. This helps to ensure the atomicity of the process. The ITransaction should be used whenever reliable state needs to be mutated within the same transactional scope as the dequeuing of the item.

### Notes

* The `ITransaction` passed to the `DispatcherTask<T>` delegate **should not be committed** by the delegate. This commit will be done by the `ReliableDispatcher<T>` once the delegate has completed its work.
* `ReliableDispatcher<T>` uses a `SemaphoreSlim` under the hood to prevent run cycles when there is no work to be done.

## Example

> **Info**: The code for this example can be found in the [Samples](https://github.com/wc2/micro-service-fabric/tree/master/Samples/CounterApp_StatefulDispatcherService) folder of the repo.

In this example, we will create a Service Fabric **Stateful Service** that maintains a counter. The service will expose endpoints for incrementing and querying the current value of the counter. The incrementing of the counter will be split up into: enqueuing the request to increment the counter and performing the work of incrementing the counter. We will inherit from `StatefulDispatcherService<T>` and use its `ReliableDispatcher` member for coordinating, running and dispatching the work. This example is based upon and should be considered a refactor of the example given in [Reliable Dispatcher](https://github.com/wc2/micro-service-fabric/wiki/Reliable-Dispatcher)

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
0. Change the signature of the `CounterService` class to inherit from `StatefulDispatcherService<int>` and implement `IIncrementCounter` and `IQueryCounter`:

```
internal sealed class CounterService : StatefulDispatcherService<int>, IIncrementCounter, IQueryCounter
```

0. Define a default constructor:

```
    public CounterService(StatefulServiceContext serviceContext, IReliableStateManagerReplica reliableStateManagerReplica, IReliableDispatcher<int> reliableDispatcher)
            : base(serviceContext, reliableStateManagerReplica, reliableDispatcher)
    {
    }
```

0. Implement the endpoint for enqueuing the work for incrementing the counter:

```
    Task IIncrementCounter.IncrementCounterAsync(int incrementBy)
    {
        return ReliableDispatcher.EnqueueAsync(incrementBy);
    }
```

0. Override `OnItemDispatchedAsync` to implement incrementing the counter:

```
    public override async Task OnItemDispatchedAsync(ITransaction transaction, int incrementCounterBy, CancellationToken cancellationtoken)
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

0. Add a **Service Remoting** listener by overriding `CreateServiceReplicaListeners` (this will allow Service Fabric to use Service Remoting to create client connections to the service):

```
    using using Microsoft.ServiceFabric.Services.Remoting.Runtime;
    ...
    protected override IEnumerable<ServiceReplicaListener> CreateServiceReplicaListeners()
    {
        return new[] { new ServiceReplicaListener(this.CreateServiceRemotingListener) };
    }
```

0. Modify `Program.cs` to construct an instance of `CounterService`:

```
    private static CounterService CreateCounterService(StatefulServiceContext context)
    {
        IReliableStateManagerReplica stateManager = new ReliableStateManager(context);

        var reliableDispatcher = new ReliableDispatcher<int>(
            new Lazy<IReliableQueue<int>>(
                () => stateManager.GetOrAddAsync<IReliableQueue<int>>("CounterIncrements").Result),
            new TransactionFactory(stateManager));

        return new CounterService(context, stateManager, reliableDispatcher);
    }
```

0. Also in `Program.cs`, replace the line that makes a call to `ServiceRuntime.RegisterServiceAsync` with:

```
ServiceRuntime.RegisterServiceAsync("CounterServiceType", CreateCounterService).GetAwaiter().GetResult();
```

> **Note**: It is intended that these last two steps be done by a dependency injection framework and you are encouraged to consider [bootstrapping your stateful service](https://github.com/wc2/micro-service-fabric/wiki/Bootstrapping-Stateful-Services) in a real service.

If you've followed this far, then your class should look something like [this](https://github.com/wc2/micro-service-fabric/blob/master/Samples/CounterApp_StatefulDispatcherService/CounterService/CounterService.cs).

### Create a Web API to expose HTTP endpoints for querying and incrementing the counter

Now we have an app, `CounterApp`, that countains a stateful service, `CounterService`, that can maintain a counter whose value can be queried and incremented. We're now going to create a Web Api client that can interact with this service so that we can see it working.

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

If you've followed along, then your class should look something like [this](https://github.com/wc2/micro-service-fabric/blob/master/Samples/CounterApp_StatefulDispatcherService/CounterWebApi/Controllers/CounterController.cs).

### Wrapping up

You should now have a Service Fabric app, `CounterApp`, with a stateful service, `CounterService`, that can maintain a counter that can be queried or incremented by an arbitrary value. We have added a Web Api for providing http endpoints for interfacing with this service. You can make `GET` requests to `api/counter` to get the current value and `POST` integer values to `api/counter` to increment the value of the counter by some arbitrary value.

Under the hood, `CounterService` is inheriting `StatefulDispatcherService<int>` to decouple requests to increment the counter with the actual work of incrementing the counter.

This is a trivial example, but should serve to illustrate how to use the `StatefulDispatcherService<T>` class. `StatefulDispatcherService<T>` uses an `IReliableDispatcher<T>` for enqueuing and dispatching work to the `OnItemDispatchedAsync` method.

See [Reliable Dispatcher](https://github.com/wc2/micro-service-fabric/wiki/Reliable-Dispatcher) for further details.