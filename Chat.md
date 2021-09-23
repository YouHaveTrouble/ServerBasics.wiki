### Chat format

You can freely edit chat format in plugin configuration file. Default formatting mimics regular minecraft chat. Staff chat has its own, separate format.

Internal placeholders you can use within chat format:

`%nickname%` - Sender's display name.

`%message%` - Message sent by sender.

Additionally, chat format supports PAPi placeholders, so you can use any placeholders provided by them in the chat format.

### Staff chat

To chat on staff chat, all you have to do is have `serverbasics.staffchat.send` permission and begin your message with `!`.

To recieve messages from staff chat you need `serverbasics.chat.staffchat.recieve` permission.

Both of those permissions are covered by `serverbasics.chat.staffchat.*` wildcard.