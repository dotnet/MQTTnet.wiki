[![Stand With Ukraine](https://raw.githubusercontent.com/vshymanskyy/StandWithUkraine/main/banner2-direct.svg)](https://standwithukraine.pp.ua)

Welcome to the MQTTnet wiki!

This Wiki contains a documentation for this library only. For more information about the MQTT standard, best practices and examples please visit https://www.hivemq.com/blog/how-to-get-started-with-mqtt.

For MQTT protocol debugging and analytics the MQTT Client "MQTTnetApp" (https://github.com/chkr1011/MQTTnetApp) can be used to inspect messages, payloads etc.

A short reference on MQTT topics can be found under https://github.com/chkr1011/MQTTnet/wiki/MQTT-topics, too.

## FAQ

### How to use this library?
The Wiki only describes meta topics. Code samples including descriptions are available in the _Samples_ directory in the repository. They can also be executed in a console.

### My connection remains "Connected" (IsConnected=true) but the socket is already disconnected or the network connection is broken/disabled.
This is by design. See post https://github.com/xamarin/xamarin-android/issues/1347#issuecomment-369729481. So switch over to at least QoS 1. Then the client can use a timeout and disconnect when to response is received.

## I have troubles connecting when using TLS.
Please check the following links.
* https://docs.microsoft.com/en-us/dotnet/core/compatibility/cryptography/5.0/default-cipher-suites-for-tls-on-linux

