Chat synchronization (forwarding messages to a channel) can simply be done through the discord logger:

```cs
public void Log(string msg, LogLevel level = LogLevel.Trace, bool usePrefix = true)
```

```cs
LoggerFactory.GetLogger(ChannelId).Log($"Channel Message");
```
---
If you want to just redirect messages best is to do it in this style:


```cs
LoggerFactory.GetLogger(ChannelId).Log($"{player.Name}: {message}", LogLevel.Info, false);
```