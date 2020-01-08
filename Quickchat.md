### Sending Quickchat
```CSharp
SendQuickChatFromAgent(teamOnly: false, quickChat: QuickChatSelection.Compliments_WhatASave);
```
Note that sending too many quickchats in a short time frame will temporarily disable quickchats for that bot, just like it does for humans.

### Receiving Quickchat
```CSharp
QuickChatMessages quickChatMessages = ReceiveQuickChat();
for (int i = 0; i < quickChatMessages.MessagesLength; i++)
{
    QuickChat quickChat = quickChatMessages.Messages(i).Value;
    Console.WriteLine($"Received {quickChat.QuickChatSelection} from player #{quickChat.PlayerIndex}");
}
```