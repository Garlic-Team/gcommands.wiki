### Make inlineReply with GCommands
<img src="http://xhyrom.github.io/cloud/reply.png">

```js
message.inlineReply("go hi")

// disable mentions
message.inlineReply("go hi", {
    allowedMentions: { parse: ['users','roles'], repliedUser: true }
})
```