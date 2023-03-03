You’ll need a computer to run the Bot from. This could really be anything, but in my case, I’ll use a dedicated Ubuntu Server so the bot can always stay online. But for testing purposes, you could totally do this right from your laptop. 

If you don’t already have Docker installed where you plan to run this Bot, you can install Docker Desktop from [here](https://www.docker.com/products/docker-desktop/).

Since I’m using Ubuntu Server, I’ll be installing using one command in the Terminal.

```shell
sudo apt install docker.io
```

Once you have Docker installed, you can run the bot container with the following command..(Get your API Key and Bot token ready)

```shell
sudo docker run -d --name chatgpturbot --env DISCORD_BOT_TOKEN="discord-bot-api-key" --env OPENAI_API_KEY="openai-api-key" tylerplesetz/chatgpturbot:latest
```

If you did everything correctly, your bot should now be running and connected to Discord. You can validate this by going into a Discord Channel where you gave the Bot permission, and see that it is online


![](https://miro.medium.com/v2/resize:fit:640/format:webp/1*LYRC6AWOqEcF4p9A-Qf-jA.png)

In that same channel, you can now use the /chat command to begin interacting with ChatGPT!

![](https://miro.medium.com/v2/resize:fit:1400/1*_kbGjZB2vvQtfE3Ys5ACBg.gif)

