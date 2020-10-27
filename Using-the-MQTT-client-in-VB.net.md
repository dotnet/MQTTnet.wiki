The following example shows how MQTTnet can be used in VB.net (Thanks to [@adamwSE](https://github.com/adamwSE) and [@pyramidak](https://github.com/pyramidak)).

```vbnet
Dim mqClient As MqttClient
Dim mqFactory As New MqttFactory

Sub mmqt_start()
    Connect("client", "host", "user", "pass").Wait()
    Publish("topic/volume", "20").Wait()
    Subscribe("topic/volume").Wait()
End Sub

Async Function Connect(Client As String, Server As String, User As String, Password As String) As Task
    mqClient = CType(mqFactory.CreateMqttClient(), MqttClient)
    mqClient.UseApplicationMessageReceivedHandler(AddressOf MessageRecieved)
    mqClient.UseDisconnectedHandler(AddressOf ConnectionClosed)
    mqClient.UseConnectedHandler(AddressOf ConnectionOpened)

    Dim Options As New Options.MqttClientOptionsBuilder
    Options.WithClientId(Client).WithTcpServer(Server, 1883).WithCredentials(User, Password)
    Await mqClient.ConnectAsync(Options.Build).ConfigureAwait(False)
End Function

Async Function Publish(Topic As String, Payload As String) As Task
    Await mqClient.PublishAsync(Topic, Payload).ConfigureAwait(False)
End Function

Async Function Subscribe(Topic As String) As Task
    Await mqClient.SubscribeAsync(Topic).ConfigureAwait(False)
End Function

Private Sub MessageRecieved(e As MqttApplicationMessageReceivedEventArgs)
    MessageBox.Show("Topic: " & e.ApplicationMessage.Topic & Chr(10) & Chr(13) &
                    "Payload: " & Text.Encoding.UTF8.GetString(e.ApplicationMessage.Payload))
End Sub

Private Sub ConnectionClosed(e As Disconnecting.MqttClientDisconnectedEventArgs)
    MessageBox.Show("Connection closed.")
End Sub

Private Sub ConnectionOpened(e As Connecting.MqttClientConnectedEventArgs)
    MessageBox.Show("Connection opened.")
End Sub
```