# Installation Guides

## Description

Telegram bot with native PHP for git pull and git status function in example.

## Server Requirement
* PHP 7.0 ++
* PHP-CURL installed
* SSL

## Steps

### **1. Create a Bot With BotFather**

The first step to creating a bot is to register the account of your bot in Telegram. And there is a bot for that, called the BotFather. Just add it to your contact list and you'll be able to create and set up Telegram bots, just by typing the `/newbot` command and following the instructions of BotFather.

![bot father token](https://cms-assets.tutsplus.com/uploads/users/1203/posts/26329/image/%D0%97%D0%BD%D1%96%D0%BC%D0%BE%D0%BA%20%D0%B5%D0%BA%D1%80%D0%B0%D0%BD%D0%B0%202016-04-07%20%D0%BE%2018.32.28.jpeg)

After registering your new bot, you will receive a congratulations message with an authorization token. We will use this token soon to authorize a bot and send requests to the Bot API.

Later you can use BotFather to add descriptions or photos to the profiles of your bots, regenerate tokens, set lists of commands to use, delete accounts, and so on. To get a full list of commands, just type /help in a chat to get a list of BotFather's commands.

### **2. Clone this repository to your server's environment**

`git clone https://github.com/risalandika/GitTelegramBot.git`

### **3. Edit the webhook.php file**

Open webhook.php with notepad and edit the bot Token with your token from step (1):

`$botToken = "YOUR-BOT-TOKEN-HERE";`

to enable pull command on the newest update from repository, change this line with your username, password, gitdomain, and git url like this:

`$output = shell_exec ("git pull https://username:password@gitdomain/username/project.git");`

And the tricky way to enable execute sudo command from php (i.e. if you pull and the return is permission denied), open your terminal:

`chmod o+rw -R /path/to/your/gitproject/`

### **4. Set Webhook**

Open your browser, copy, paste this command and edit <bot-token> with your Token and <webhook-url> with your webhook.php url.

`https://api.telegram.org/bot<bot-token>/setWebhook?url=<webhook-url>`

### **5. Voila! your telegram bot is ready to use**

![success](https://cdn.pbrd.co/images/Hi6xWKk.jpg)
