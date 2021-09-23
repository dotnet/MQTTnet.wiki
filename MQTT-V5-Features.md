# MQTT V5 Features

MQTTnet supports MQTT V5 Packets. Feature support is not 100 % yet and is being extended from time to time. The following tables shows which feature is already available for MQTTnet clients and servers. Features which are not listed here are not officially supported.

| Feature | Client | Server |
| - | - | - |
| **Connection Features** |
| Assigned Client ID | Supported | Supported
| Empty User Name | Can be omitted when connecting. | Supported |
| Server reference | Can be read from connect result but no auto redirect. | Supported |
| **Publish Features** |
| Topic Alias | Can be set when publishing. | Supported |
| **Subscribe Features** |
| No Local | Can be set in _MqttTopicFilterBuilder_. | Supported |
| Retain As Published | Can be set in _MqttTopicFilterBuilder_. | Supported |
| Retain Handling | Can be set in _MqttTopicFilterBuilder_. | Supported |
| Shared Subscriptions | **Not supported** | **Not supported** |
| Subscription Identifiers | Can be set when subscribing. | Supported |
| Wildcard Subscription Available | Can be set when subscribing. | Supported |
