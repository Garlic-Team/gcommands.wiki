**THIS IS DEPRECATED!! PLEASE CHECK** https://docs.garlic-team.tk/<br>

### How create buttons?<br>
<img src="https://xhyrom.github.io/cloud/buttons.png">
<br>

⚠️ If you are using buttons, remove errorMessage in the constructor.

### All styles:
 - url
 - blupurple
 - grey
 - green
 - red

⚠️ If the button style is "url", you must provide url<br>
⚠️ If the button style is not "url", you must provide custom id

### All options:
 - label: string | Heh
 - style: type (string) | green
 - url: url (string) | https://hyrousek.tk
 - id: string | heh_button

For normal (message):
```js
message.buttons("Garlic-Team is best", {
    buttons: [
        {
            style: 'url',
            label: 'Github!',
            url: 'https://github.com/Garlic-Team'
        },
        {
            style: 'blupurple',
            label: 'Heh',
            id: 'heh_button'
        }
    ]
})
```

For slash:
```js
const { Buttons } = require("gcommands"); // NEED IMPORT IN COMMAND

client.api.interactions(slash.id, slash.token).callback.post({
    data: {
	type: 4,
        data: {
          components: [{
            type: 1,
            components: new Buttons({
              buttons: [
                {
                  style: "url",
                  label: "Github",
                  url: "https://github.com/Garlic-Team"
                },
                {
                  style: 'blupurple',
                  label: 'Heh',
                  id: 'heh_button'
                }
              ]
            })
          }],
          content: "Garlic-Team is best"
        }
    }
})
```

### How to detect when you click on the button?
```js
client.on("clickButton", (button) => {
  if(button.id == "heh_button") {
    button.message.channel.send("heh")
  }
})

// With "antispam" clicking
const usedHehButton = new Discord.Collection();

client.on("clickButton", (button) => {
  if(!usedHehButton.get(button.message.id)) {
    if(button.id == "heh_button") {
      usedHehButton.set(button.message.id, true)
      button.message.channel.send("heh")

      setTimeout(() => usedHehButton.delete(button.message.id), 60000);
    }
  }
})
```