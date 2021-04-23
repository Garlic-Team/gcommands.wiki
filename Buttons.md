### How create buttons?<br>
<img src="https://xhyrom.github.io/cloud/buttons.png">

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