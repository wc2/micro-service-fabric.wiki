# Micro Service Fabric

## Contents

* Introduction
* Components
* Getting started

## Introduction

Micro Service Fabric is a collection of packages designed to help you to achieve common tasks when writing micro services using Microsoft's [Service Fabric](https://azure.microsoft.com/en-us/documentation/services/service-fabric/).

## Components

Micro Service Fabric provides the following components:

 Component | Description | NuGet |
| --------- | ----------- | ----- |
| MicroServiceFabric.Actors | Package for bootstrapping Service Fabric [Actors](https://azure.microsoft.com/en-us/documentation/articles/service-fabric-reliable-actors-introduction/). | |
| MicroServiceFabric.Dispatcher | Package providing an [event dispatcher](https://en.wikipedia.org/wiki/Event_loop). The dispatcher builds upon the Service Fabric [IReliableQueue](https://msdn.microsoft.com/en-us/library/azure/dn971527.aspx?f=255&MSPPError=-2147217396).  | [MicroServiceFabric.Dispatcher](https://www.nuget.org/packages/MicroServiceFabric.Dispatcher/) |
| MicroServiceFabric.Logging | Package for providing common logging functionality. | |
| MicroServiceFabric.Services.StatefulService | Package for bootstrapping Service Fabric [Stateful Services](https://azure.microsoft.com/en-us/documentation/articles/service-fabric-reliable-services-introduction/). | |
| MicroServiceFabric.Services.StatelessService | Package for bootstrapping Service Fabric [Stateless Services](https://azure.microsoft.com/en-us/documentation/articles/service-fabric-reliable-services-introduction/). | |
| MicroServiceFabric.Services.StatelessService.Owin | Package for bootstrapping Service Fabric [Stateless Services](https://azure.microsoft.com/en-us/documentation/articles/service-fabric-reliable-services-introduction/) that expose OWIN-hosted applications, such as Web APIs. | |

## Getting started