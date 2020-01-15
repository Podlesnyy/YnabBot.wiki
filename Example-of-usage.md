## Example of usage your own bot instance hosting on your environment.

First you need to run the / setup command.
The bot will ask you to enter YNAB access token.
![Telegram_nNBc5Hxgv4](https://user-images.githubusercontent.com/5937572/72321169-40f48000-36b4-11ea-9aa2-72f57d81753a.png)

Then you select Budget, and then Account for which transactions will be created
![Telegram_fw0QoBtRxK](https://user-images.githubusercontent.com/5937572/72321233-6a151080-36b4-11ea-8633-b69b7009b89f.png)

That's all. Now you can add transactions:

![Telegram_JWvjWbigpk](https://user-images.githubusercontent.com/5937572/72321268-831dc180-36b4-11ea-9739-f681ba8cf128.png)
![devenv_uEaw35dye7](https://user-images.githubusercontent.com/5937572/72321667-88c7d700-36b5-11ea-91f4-c8b509c76e6d.png)

I wrote an import for Sberbank, Alfa Bank, Citibank Russia and Tinkoff Bank.
All this is implemented by plugins and adding a new bank is quite simple.
To import from these banks, a correspondence must be added between the bank account and the YNAB account.

Correspondence is specified in the yaml file.
[Example file](https://github.com/Podlesnyy/YnabBot/raw/master/correspond_example.yaml)

Create this file and drop it to the bot.

Now import the file from the bank and throw it to the bot.

![Telegram_41u9HoioTY](https://user-images.githubusercontent.com/5937572/72321694-9d0bd400-36b5-11ea-8641-cc66ab41722d.png)

There are instructions for the docker, so you can deploy it to any cloud.

If you have any questions about the code, feel free to ask.

If your like my work, feel free to donate [paypal.me/podlesnyy](http://paypal.me/podlesnyy)