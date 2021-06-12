In this page you will get all the previous preperations so you can write your first bot.

## Step 1: create a bot

1. Open telegram on your computer using Telegram Web or Telegram Desktop.

2. Search "BotFather" and press on the first option.

3. Press the "/start" command on the lower part of chat (or just send "/start" to him)

4. Send "/newbot" command to the bot and choose a bot name and username (note that the username must end with `bot`)

5. Now a message like tha one below will be sent to you. Copy the text in red after HTTP API (your text is going to be different, its okay)

6 .Well done! You created your first bot! soon you can start coding it.

![image](https://user-images.githubusercontent.com/82936591/121774612-d6d35980-cb8b-11eb-80bd-1c0d8ea0982e.png)


## Step 2: Download PyCharm 2019

To code our bot we need a proper code software. Our code works only with pyCharm 2019. `It doesn't work on other programming software or other versions of PyCharm`.

1. Search "PyCharm" on google and press the first result.

2. Press "DOWNLOAD"

3. On the side, press "Other versions"

4. Scroll down to "Version 2019.1" and download it

5. Well done!


## Step 3: Download python 3.8
`Our API works only with python 3.8 so make sure to have it downloaded before start coding.`

1. Search "Download Python" on google and press the first result

2. Press `ctrl` + `f` and search "python 3.8.0"

3. Press download

4. Scroll down to the buttom and choose "Windows x86-64 executable installer" on windows and "macOS 64-bit installer" on mac

5. Open the file you installed and press "Install now"



## Step 4: Downloading MongoDB

MongoDB is the database that our bot uses to save his users detailes and groups

1. On google search "download mongodb" and press the first result.

2. On the right press download (the version doesn't matter).

![image](https://user-images.githubusercontent.com/82936591/121780470-1ceae600-cba9-11eb-9aaa-c836118c541f.png)

3. Open the file that was downloaded and download mongo db as you want.

4. After you downloaded it, open the folder in which it is downloaded. Press server > YOUR_VERSION > bin > mongod.exe

5. In the same place, press mongo.exe. This will open the command line.

6. In the command line paste the following code, but with your name and password:

```
db.createUser(
  {
    user: "YOUR_NAME",
    pwd: "YOUR_PASSWORD",
    roles: [ { role: "userAdminAnyDatabase", db: "admin" } ]
  }
)

```

7. Remember these detailes, you will need them later.

## Step 5: Downloading our API

1. Go to <> Code section in our git

![image](https://user-images.githubusercontent.com/82936591/121775598-68919580-cb91-11eb-8073-079e209437bd.png)


2. Press Code and then copy the url it gives you

![image](https://user-images.githubusercontent.com/82936591/121775665-b27a7b80-cb91-11eb-953a-f2dd872e658a.png)

![image](https://user-images.githubusercontent.com/82936591/121775697-db9b0c00-cb91-11eb-8089-38cfd220ae5e.png)

3. On file explorer, create a new folder. This will be the folder where you will get our API on

4. Open the folder and then double click on the top right where it shows the folder location.

![image](https://user-images.githubusercontent.com/82936591/121775840-86abc580-cb92-11eb-9449-bd967847c782.png)

5. Write "cmd" in there and press enter.

![image](https://user-images.githubusercontent.com/82936591/121775894-c8d50700-cb92-11eb-994e-cee617313550.png)


6. Write "git clone " and the url that you copied before in the pop-up window. Press `Enter`

![image](https://user-images.githubusercontent.com/82936591/121775931-fcb02c80-cb92-11eb-9793-21ebf3ed47eb.png)

7. Congratulations! You have our API in your folder!


## Configure python

1. Open PyCharm. On the top left press file open and open the folder (named BotIt) that you downloaded in the previous step.

2. Open the main.py file and wait some time. On to of the screen you will see a yellow rectangle which says you need to install requirments. Press "install requirments".

3. After all the requirements will be downloaded, on the up of the screen press "add configuration". 

4. Click on python interpreter and then show all

5. Press the one with python 3.8 and BotIt

6. Press apply

7. double press `shift` on your keyboard and search "settings"

8. On the get_credentials() function, change the user name and password to your mongoDB username and password.

9. On get_bot_token() function change the string after the return to your bot token that you got from the bot father.

10. You are ready to build your first feature! Create your first feature (add link)



1. נוצרה לכם תיקייה בשם TalpiBot בשולחן העבודה שלכם,  פתחו אותה כפרוייקט בתוך PyCharm. כנסו לPyCharm, לאחר מכן File > Open (או ישר open) ואז העתיקו את הכתובת הבאה `C:\Users\t<army_id>\Desktop\TalpiBot` לשורת חיפוש (לא לשכוח לשנות למספר האישי שלכם, וגם למחוק את הסוגריים...) ואז לחצו This Window או ok, במידה ואתם לא על מחשב מתלם שנו את ה-path עד לDesktop בהתאם.
2. כעת, היכנסו להגדרות (Ctrl+Alt+s) וחפשו בשורת חיפוש Project Interpreter ולחצו אנטר.
3. לחצו על גלגל השיניים בצד ימין למעלה ואחריו על add.
 ![pic1](uploads/adf3503df9afc383dc1a168283f52c35/pic1.png)
4. כעת לחצו על Existing environment ואז על השלוש נקודות שמופיעות מתחתיו בצד ימין.
![pic2](uploads/a93e7be6f8f5f1ac90733034af5ef460/pic2.png)
5. רשמו `C:\Users\t<army_id>\Desktop\TalpiBot\Virtual_Environments\Scripts\python.exe` בשורת חיפוש (לא לשכוח לשנות למספר האישי שלכם, למחוק גם את הסוגריים...), ולחצו ok, במידה ואתם לא על מחשב מתלם שנו את ה-path עד לDesktop בהתאם. שימו לב שלא בטעות הכנסתם רווח בתחילת השורה (קרה למספר אנשים).
![pic3](uploads/2dc8508875800858082a582c2dadb215/pic3.png)
7. כעת לחצו שוב ok ואז apply.
8. זהו! סיימתם את כל ההתקנות הראשוניות, ברכות. כעת נתחיל לכתוב את הפיצ'ר הראשון שלכם.

</div>
