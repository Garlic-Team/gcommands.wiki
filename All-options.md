**THIS IS DEPRECATED!! PLEASE CHECK** https://docs.garlic-team.tk/<br>

### Recommended:
 - use allowedMentions | allowedMentions: { parse: ['users','roles'], repliedUser: true }
   <br>*(in message.buttons, slash msg send)*

### Constructor:
```js
    new GCommands(client, {
        cmdDir: "commands",
        errorMessage: "Error :(",
        slash: {
           slash: 'both', //true = slash only, false = only normal, both = slash and normal
           prefix: '.' 
        },
        cooldown: {
            message: "Please wait {cooldown} more second(s) before reusing the \`{cmdname}\` command.",
            default: 3
        }
    })
```

### Command:
```js
module.exports = {
	name: "NAME",
	description: "DESCRIPTION",
	expectedArgs: "<name> <country> [age]",
	minArgs: 2,
	cooldown: 5,
	guildOnly: "id guild",
	ownerOnly: "id owner",
	run: async(client, slash, message, args) => {
		if(message) {
			if(args[0]) {
				return message.channel.send("My ping is `" + Math.round(client.ws.ping) + "ms`")
			} else {
				return message.channel.send("Need args")
			}
		}

		client.api.interactions(slash.id, slash.token).callback.post({
			data: {
				type: 4,
				data: {
					content: "My ping is `" + Math.round(client.ws.ping) + "ms`"
				}
			}
		})
        }
};