I love YNAB for giving me control over my finances. I use YNAB almost every day. And little discontent inevitably arises with such heavy use.

Have you tried to count how many actions you need to add a transaction at the time of purchase?

**Seven, Carl!!!**

1. Launch YNAB app
2. Fingerprint Unlock
3. Click Add transaction
4. Enter amount
5. Enter payee
6. Enter category
7. Click Save transaction

Now imagine: I'm on the market. I buying apples, potatoes, carrots, onions, greens, berries, fish, meat, butter. All this from different sellers. There are a lot of people around. Remembering everything and driving home transactions is not an option for me. To drive right into the application right away is a long time! And I don’t want to show my balance to everyone around me. What to do?

Or now imagine that it’s not you in the market, but your 12-year-old child. I am absolutely sure that you will never put the YNAB app on his phone. But it would be convenient for him to immediately drive in transactions.

And I thought: my salvation is telegram bot!Of course, I did not find…

So I continued to cry, but use the YNAB app in a market)

But that's not all that annoyed me. I live in Moscow, Russia. And YNAB has no native integration with any Russian bank. How inconvenient to transfer data on bank transactions manually. YNAB has the ability to import data from a csv file, and banks have the ability to upload transactions to a csv file. But the format of these files is different!

And then I remembered that I am a programmer. I wrote a desktop application that parses bank files and exports them to csv. Then I did Drag & Drop in the YNAB app in the browser. It worked. But there were minuses. Again, a bunch of handmade. And my application only worked on the desktop.I couldn’t run it up on the phone. But it would be convenient - you download a file with transactions from your bank and send it to the bot. The bot parses and adds transactions to YNAB.

I got tired of this situation and I decided to abandon YNAB to write such a bot myself.

So, I present to you @ynabandr_bot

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

Of course I do not expect that you will trust my bot. I would not)

Therefore, I posted all the sources on https://github.com/Podlesnyy/YnabBot
You can safely build a bot from source. There are instructions for the docker, so you can deploy it to any cloud.

If you have any questions about the code, feel free to ask.

If you decide to use my bot, then keep in mind that it is running on my home computer and will not be available 24/7.

I can transfer it to a cloud, but for me alone this is an overhead. If anyone needs it, then feel free to donate [paypal.me/podlesnyy](http://paypal.me/podlesnyy)