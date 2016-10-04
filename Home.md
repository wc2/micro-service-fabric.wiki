## Contents

* Introduction
* Why use it?
* Getting started
* Components

## Introduction

**Micro Service Fabric** is a collection of packages designed to help you to achieve common tasks when writing micro services using Microsoft's [Service Fabric](https://azure.microsoft.com/en-us/documentation/services/service-fabric/).

## Why use it?

Here's [why](https://github.com/wc2/micro-service-fabric/wiki/Why-Use-It)!

## Getting started

* [Bootstrapping Actors](https://github.com/wc2/micro-service-fabric/wiki/Bootstrapping-Actors)
* [Bootstrapping Stateful Services](https://github.com/wc2/micro-service-fabric/wiki/Bootstrapping-Stateful-Services)
* [Bootstrapping Stateless Services](https://github.com/wc2/micro-service-fabric/wiki/Bootstrapping-Stateless-Services)
* [Bootstrapping OWIN Stateless Services](https://github.com/wc2/micro-service-fabric/wiki/Bootstrapping-OWIN-Stateless-Services)
* [Dispatcher Services](https://github.com/wc2/micro-service-fabric/wiki/Dispatcher-Services) using [MicroServiceFabric.Dispatcher](https://www.nuget.org/packages/MicroServiceFabric.Dispatcher/)
* [Reliable Dispatcher](https://github.com/wc2/micro-service-fabric/wiki/Reliable-Dispatcher) using [MicroServiceFabric.Dispatcher](https://www.nuget.org/packages/MicroServiceFabric.Dispatcher/)

## Components

Micro Service Fabric provides the following components:

 Component | Description |
| --------- | ----------- |
| MicroServiceFabric.Bootstrap.Actors | Package for bootstrapping Service Fabric [Actors](https://azure.microsoft.com/en-us/documentation/articles/service-fabric-reliable-actors-introduction/). |
| [MicroServiceFabric.Bootstrap.StatefulService](https://www.nuget.org/packages/MicroServiceFabric.Bootstrap.StatefulServices/) | Package for bootstrapping Service Fabric [Stateful Services](https://azure.microsoft.com/en-us/documentation/articles/service-fabric-reliable-services-introduction/). |
| [MicroServiceFabric.Bootstrap.StatelessService](https://www.nuget.org/packages/MicroServiceFabric.Bootstrap.StatelessServices/) | Package for bootstrapping Service Fabric [Stateless Services](https://azure.microsoft.com/en-us/documentation/articles/service-fabric-reliable-services-introduction/). |
| [MicroServiceFabric.Bootstrap.StatelessService.Owin](https://www.nuget.org/packages/MicroServiceFabric.Bootstrap.StatelessServices.Owin/) | Package for bootstrapping Service Fabric [Stateless Services](https://azure.microsoft.com/en-us/documentation/articles/service-fabric-reliable-services-introduction/) that expose OWIN-hosted applications, such as Web APIs. |
| [MicroServiceFabric.Dispatcher](https://www.nuget.org/packages/MicroServiceFabric.Dispatcher/) | Package providing an [event dispatcher](https://en.wikipedia.org/wiki/Event_loop). The dispatcher builds upon the Service Fabric [IReliableQueue](https://msdn.microsoft.com/en-us/library/azure/dn971527.aspx?f=255&MSPPError=-2147217396).  | 