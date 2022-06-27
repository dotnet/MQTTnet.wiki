# From 3.x to 4.0.0:
* A lot of namespaces have changed in the server component. Basically all classes are still there but have to be imported using new namespaces.
* The entire library now uses async events instead of handles implemented by interfaces. So every interface implementation like application message received handler in the client must be ported to an async event handler. The former context information is still available as regular event argument classes. When an event is not async it should return _Task.CompletedTask_.
* The server and client classes no longer support interface (IMqttClient etc.). The should be encapsulated in custom clients.
* A lot of overloads and extension methods have been removed to keep the public API clean and small. Thus previously used extension methods etc. must be created again in user code.
* Due to security reasons the default (unencrypted) endpoint is no longer enabled by default. It is still present and can be activated via existing APIs (call _WithDefaultEndpoint()_).
* The Server and the Clients no longer share common interfaces like _IApplicationMessagePublisher_. They now have unique implementations offering the best API for each purpose. This is a preparation in order to move the server components into a dedicated nuget package.
* Several APIs were removed from the builder to keep the API small and clean. If a used API is gone there should be another suitable overload.

Required Code Changes:

- TopicFilter:
    ```csharp
    MqttTopicFilterComparer.IsMatch(x, y)
    ```
    to
    ```csharp
    MqttTopicFilterComparer.Compare(x, y) == MqttTopicFilterCompareResult.IsMatch)
    ```

- ClientUnsubscribedTopicHandler:
    ```csharp
    server.ClientUnsubscribedTopicHandler = new MqttServerClientUnsubscribedTopicHandlerDelegate(e => { ... });
    ```
    to
    ```csharp
    server.ClientUnsubscribedTopicAsync += async e => { ... };
    ```

- ApplicationMessageReceivedHandler:
    ```csharp
    server.ApplicationMessageReceivedHandler = new MqttApplicationMessageReceivedHandlerDelegate(e => { ... });
    ```
    to
    ```csharp
    server.InterceptingPublishAsync += async e => { ... };
    ```
     
- General server startup:
    ```csharp
    var options = new MqttServerOptionsBuilder();
    var mqttFactory = new MqttFactory();
    var server = mqttFactory.CreateMqttServer(_serverLogger);
    await server.StartAsync(options.WithDefaultEndpointPort(port).Build());
    ```
    to
    ```csharp
    var options = new MqttServerOptionsBuilder();
    var mqttFactory = new MqttFactory();
    var server = mqttFactory.CreateMqttServer(options.WithDefaultEndpointPort(port).Build(), _serverLogger);
    await server.StartAsync();
    ```

# From 3.0.13 to 3.0.14:
* `MQTTnet.Adapter.MqttChannelAdapter` constructor has additional argument `IMqttPacketInspector` which is avalable as prroperty in `MQTTnet.Client.Options.IMqttClientOptions`.

# From 3.0.11 to 3.0.12 or 3.0.13:
* Rename namespace `MQTTnet.AspNetCore` to `MQTTnet.AspNetCore.Extensions`.

# From 3.0.9 to 3.0.10 or 3.0.11:
* Argument `logger` removed from `IMqttChannelAdapter MQTTnet.Adapter.CreateClientAdapter(IMqttClientOptions options, IMqttNetLogger logger)`.
  Create a constructor in your AdapterFactory and pass there the logger.
* Pass the root logger to `MQTTnet.Adapter.MqttChannelAdapter`. For other use cases where you previously created an `CreateChildLogger` create a `CreateScopedLogger`.

# From 3.0.8 to 3.0.9:
* Replace `MQTTnet.Diagnostics.IMqttNetChildLogger`with `MQTTnet.Diagnostics.IMqttNetLogger`.
* Replace `MQTTnet.AspNetCore.ApplicationBuilderExtensions.SelectSubProtocol(requestedSubProtocolValues)` with `MQTTnet.AspNetCore.MqttSubProtocolSelector.SelectSubProtocol(requestedSubProtocolValues)`.
* Class `MQTTnet.AspNetCore.ApplicationBuilderExtensions` is deprecated and will be removed in a future version.

# From 3.0.6 to 3.0.7 or 3.0.8:
* Nothing special at the moment.

# From 3.0.5 to 3.0.6:
* There is a new `Dictionary<object, object>` called `SessionItems`. It allows to store custom data in the session and is available in all interceptors. For more examples, check https://github.com/chkr1011/MQTTnet/wiki/Server#storing-data-in-the-session.

# From 3.0.3 to 3.0.5:
* `MqttConnectReturnCode` is now deprecated, use `MqttConnectReasonCode` instead.
* `ConnectAsync` has now a [CancellationToken](https://docs.microsoft.com/de-de/dotnet/api/system.threading.cancellationtoken?view=netframework-4.8) and can be used like this: `await mqttClient.ConnectAsync(options, CancellationToken.None));`

# From 2.8.5 to 3.0.0:

## General:
* `MqttProtocolVersion` is now in the `MQTTnet.Formatter` namespace.
* `MqttFixedHeader`, `MqttPacketBodyReader`, `MqttPacketReader`, `MqttPacketWriter` and `MqttProtocolVersion` are now in the `MQTTnet.Formatter` namespace.
* `IMqttPacketSerializer` and `MqttPacketSerializer` do not exist anymore.

## ManagedClient:
* Updated async handlers:
```csharp
private void Something()
{
    mqttClient.ApplicationMessageReceivedHandler = new MqttApplicationMessageReceivedHandlerDelegate(OnAppMessage);
    mqttClient.ConnectedHandler = new MqttClientConnectedHandlerDelegate(OnConnected);
    mqttClient.DisconnectedHandler = new MqttClientDisconnectedHandlerDelegate(OnDisconnected);
    mqttClient.ConnectingFailedHandler = new ConnectingFailedHandlerDelegate(OnConnectingFailed);
}

private async void OnAppMessage(MqttApplicationMessageReceivedEventArgs e)
{
}

private async void OnConnected(MqttClientConnectedEventArgs e)
{
}

private async void OnDisconnected(MqttClientDisconnectedEventArgs e)
{
}

private async void OnConnectingFailed(ManagedProcessFailedEventArgs e)
{
}
```

## Client:
* Updated async handlers:
```csharp
private void Something()
{
    mqttClient.ApplicationMessageReceivedHandler = new MqttApplicationMessageReceivedHandlerDelegate(OnAppMessage);
    mqttClient.ConnectedHandler = new MqttClientConnectedHandlerDelegate(OnConnected);
    mqttClient.DisconnectedHandler = new MqttClientDisconnectedHandlerDelegate(OnDisconnected);
}

private async void OnAppMessage(MqttApplicationMessageReceivedEventArgs e)
{
}

private async void OnConnected(MqttClientConnectedEventArgs e)
{
}

private async void OnDisconnected(MqttClientDisconnectedEventArgs e)
{
}
```

# From 2.7.5 to 3.x.x:

## General:
* Checkout the issue under https://github.com/chkr1011/MQTTnet/issues/781 or open new issues if you are unsure.