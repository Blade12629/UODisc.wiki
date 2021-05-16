Chat synchronization (forwarding messages to a channel) can simply be done through the discord logger:

```cs
public void Log(string msg, LogLevel level = LogLevel.Trace, bool usePrefix = true)
```

```cs
LoggerFactory.GetLogger(ChannelId).Log($"Channel Message");
```