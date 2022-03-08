Installation:

1. Download this repository and put it into your custom server folder

![1](https://user-images.githubusercontent.com/7561197/114487495-fdb6f300-9c0f-11eb-86bc-00e148cc7cab.PNG)

2. Open Server/Server.csproj
3. Look for: ``<ItemGroup>``
4. Below it insert:

```
<PackageReference Include="DSharpPlus" Version="3.2.3" />
<PackageReference Include="DSharpPlus.WebSocket.WebSocket4Net" Version="3.2.3" />
<PackageReference Include="DSharpPlus.WebSocket.WebSocketSharp" Version="3.2.3" />
```

![2](https://user-images.githubusercontent.com/7561197/114487500-ff80b680-9c0f-11eb-8d4d-0d38b2e33670.PNG)

5. Recompile the server
6. Start the server once so it generated the config

![3](https://user-images.githubusercontent.com/7561197/114487503-00b1e380-9c10-11eb-9762-d41473ad628b.PNG)

7. Stop the server
8. Go into Config/Discord.cfg and set your values

- Token is your discord bot token which you can find at https://discord.com/developers/applications/YourBotApplicationId/bot (either grab it from an existing bot user/application or generate a new one)
- GuildId is your discord server id
- CommandChannelId is currently required but bypassed when your AccessLevel is higher than VIP

![4](https://user-images.githubusercontent.com/7561197/114487511-03143d80-9c10-11eb-87ad-c6c911a5d44c.PNG)

9. Done, if you did everything right it should now look like this:

![5](https://user-images.githubusercontent.com/7561197/114487517-04456a80-9c10-11eb-8c21-8c4a8886437d.PNG)
