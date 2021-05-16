Chat synchronization (forwarding messages to a channel) can simply be done through the discord logger:

```cs
LoggerFactory.GetLogger(ChannelId).Log($"Channel Message");
```