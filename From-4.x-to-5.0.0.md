# Migrating from MQTTnet version 4 to 5

## Limited framework support

MQTTnet 5 only supports newer (and still supported) .NET versions starting with version 6.0. MQTTnet will start to drop support for frameworks as soon as support has officially ended by Microsoft.

Changing the strategy ensures that the limited resources of this project can be used to implement new features faster. It also allows us to make use of new features like _Memory<>_ or _Span<>_ etc. which allowes improving the memory usage and performance of this library.

## Old versions

Version 5 of this library is leaving a lot of old code behind and opens the door for latest language features and performance optimizations. If the new version is not an option users can still use version 4. It will receive hotfixes but no new features.

## More factories

The _MqttFactory_ is now separeted into _MqttClientFactory_ and _MqttServerFactory_.

## Less exceptions when connecting

The client will no longer throw an exception if the server returned a proper CONNACK packet even if it indicates a failure (wrong password etc.). It will only throw exceptions when the server is not reachable on socket level etc.

## Samples

Samples are now only available at the samples application in the repository. There will be no samples in the wiki anymore. This makes sure that the samples are always up to date and adopt latest API changes quickly.

## New default values

The protocol version is set to _5.0.0_ by default for client connections. Version _3.1.0_ and _3.1.1_ are still supported. This change makes sure that most users can make use of all features of the library because most of the MQTT brokers are already supporting version _5.0.0_ of the MQTT protocol specification.

## Excluded server

The MQTTnet server is no longer part of the core library. It has beed moved to a dedicated nuget package called _MQTTnet.Server_. This makes sure that users which only use the client do not need to deploy lots of files (dependencies) which are only required for the server.

## WebSocket4Net extension

The extension is completely removed. It was not updated since 2018 and has known security issues. This library was added in the first place because it has support for some older/exotic encryption algorithms which are not supported in .NET.

## ManagedClient extension is not available (yet)

The extension is not available. It is recommended to use the regular client and doing the reconnect stuff etc. via your own code. The current managed client in version 4 of MQTTnet lacks several features which require that the client will be built from scratch. It is not yet planned but may be happen in the future.

## No obsolete stuff

All properties, methods and other things which are already marked as obsolete are now deleted.
