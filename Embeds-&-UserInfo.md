**THIS IS DEPRECATED!! PLEASE CHECK** https://docs.garlic-team.tk/<br>

### How to use/create an embed with a slash command?<br>
<img src="https://xhyrom.github.io/cloud/embedusige.png">

```js
const Discord = require("discord.js")

module.exports = {
	name: "embed",
	description: "Embed pOg",
	run: async(client, slash, message) => {
            var embed = new Discord.MessageEmbed()
                .setTitle("test")

	    if(message) {
	        return message.channel.send(embed)
	    }

	    client.api.interactions(slash.id, slash.token).callback.post({
	        data: {
	            type: 4,
	            data: await createAPIMessage(slash, embed)
	        }
	     })

             async function createAPIMessage(interaction, content) {
                 const apiMessage = await Discord.APIMessage.create(client.channels.resolve(interaction.channel_id), content)
                     .resolveData()
                     .resolveFiles();
      
                 return { ...apiMessage.data, files: apiMessage.files };
              }
	}
};
```

### Get userinfo
```js
const Discord = require("discord.js")

module.exports = {
	name: "embed",
	description: "Embed pOg",
	run: async(client, slash, message) => {
            var embed = new Discord.MessageEmbed()
                .setTitle("test")

	    if(message) {
                embed.setDescription("Your name " + message.author.username)
	        return message.channel.send(embed)
	    }

            embed.setDescription("Your name" + slash.member.user.username)
	    client.api.interactions(slash.id, slash.token).callback.post({
	        data: {
	            type: 4,
	            data: await createAPIMessage(slash, embed)
	        }
	     })

             async function createAPIMessage(interaction, content) {
                 const apiMessage = await Discord.APIMessage.create(client.channels.resolve(interaction.channel_id), content)
                     .resolveData()
                     .resolveFiles();
      
                 return { ...apiMessage.data, files: apiMessage.files };
              }
	}
};
```