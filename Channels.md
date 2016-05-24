Channels are components through which messages are sent.

```c#
public interface ISendingChannel<T>
{
    bool Operational { get; }
    Task SendAsync(T message, CancellationToken cancellationToken);
}
```

 Whereas a stream can selectively choose to send to channels, when a channel is passed a message it is *expected* to deliver this. Other than the basics of sending it has 2 other responsibilities to adhere to:

1. To observe the `CancellationToken`, and if this has been cancelled, to abort its operation.
2. To report it's operation status through the operational property: `bool Operational { get; }`

### Operational status
For the sending stream to perform efficiently it must maintain an understanding of what channels can be sent to, which is made possible by the operational property. It is therefore **imperative** that the channel reports when it can no longer deliver messages. Transient exceptions usually would not constitute an outage of service, but network faults or forbidden response would. Backoff responses would be a subjective example where dependent on time it might be applicable to become inoperative.

Ultimately, the channel is responsible for managing this and the stream will not attempt to intervene in the selection process. Note that the operational property is a toggle; the channel can resume operation and the sending stream will once again incorporate the channel in it's selective process.
