Currently it is only supported to synchronize chats one-way (Ingame -> Discord)

---

In the next update Chat Sync classes will be removed and instead there will be a new and way simpler way to send message to discord

---
## Usage

In order to use any chat synchronization you will need to add it in ``UODisc/Chats/ChatSyncs.cs`` to ``GetDefaultChatSyncs()``.

Currently there is one example for KnivesChat under ``UODisc/Chats/Custom/GlobalChatSync.cs`` which will track messages in the public channel ingame and sends them to discord 

(simply uncomment the 2 lines in the screenshot below, change the 0 in ``new GlobalChatSync(0)`` to your channel id and uncomment everything in the ``GlobalChatSync.cs``)

![6](https://user-images.githubusercontent.com/7561197/114924677-8ca15680-9e2e-11eb-98d8-efdf96d2276b.PNG)