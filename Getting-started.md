In this page you will get all the previous preperations so you can write your first bot.

## Step 1: create a bot

1. Open telegram on your computer using Telegram Web or Telegram Desktop.

2. Search "BotFather" and press on the first option.

3. Press the "/start" command on the lower part of chat (or just send "/start" to him)

4. Send "/newbot" command to the bot and choose a bot name and username (note that the username must end with `bot`)

5. Now a message like tha one below will be sent to you. Copy the text in red after HTTP API (your text is going to be different, its okay)

6 .Well done! You created your first bot! soon you can start coding it.

![image](https://user-images.githubusercontent.com/82936591/121774612-d6d35980-cb8b-11eb-80bd-1c0d8ea0982e.png)


## Downloading PyCharm 2019

To code our bot we need a proper code software. Our code works only with pyCharm 2019. `It doesn't work on other programming software or other versions of PyCharm`.

1. Search "PyCharm" on google and press the first result.

2. Press "DOWNLOAD"

3. On the side, press "Other versions"

4. Scroll down to "Version 2019.1" and download it

5. Well done!


## Downloading python 3.8
`Our API works only with python 3.8 so make sure to have it downloaded before start coding.`

1. Search "Download Python" on google and press the first result

2. Press `ctrl` + `f` and search "python 3.8.0"

3. Press download

4. Scroll down to the buttom and choose "Windows x86-64 executable installer" on windows and "macOS 64-bit installer" on mac

## Downloading our API



1. הורידו את קובץ ה-bat של ההתקנה [מכאן](https://gitlab.com/avichayrad.39.talpiot/TalpiBot/-/blob/master/GettingStarted/install_talpitbot_dev_kit.bat) (כפתור ההורדה נמצא מימין למעלה). אם הדפדפן שואל אתכם אם אתם בטוחים שאתם רוצים להוריד את הקובץ, אתם בטוחים.
2. כנסו לתיקייה שהקובץ נמצא בה.
3. העתיקו את הקובץ ל-Desktop שלכם.
3. הריצו אותו כ-admin (קליק ימני > run as administrator). Windows עלול לצעוק עליכם אבל תאשרו בכל זאת.
4. אם מופיע לכם מסך כחול, לחצו על more info ואז על run anyway.
5. במידה והסקריפט מבקש מכם לעדכן את פייתון או להוריד גיט, עשו זאת עכשיו (יש מדריך להתקנות האלה בהמשך העמוד).
6. כעת הסקריפט יבקש מכם להכניס את שם הפיצ'ר שלכם,                                               הכניסו
 `<feature>_<your_name>`, לאחר מכן הוא יבקש מכם את ה-token. העתיקו את ה-token שקיבלתם מ-`BotFather` (טיפ: בשביל להדביק לתוך ה-cmd לחצו על מקש ימני).
7. כעת הסקריפט רץ ומוריד לכם את כל הדברים (לא לפחד מהמסך השחור שמופיע). באמצע הוא נראה כאילו הוא נתקע לפעמים – לא לדגאוג, כשהוא יסיים הוא יודיע לכם על זה (עשויי לקחת כמה דקות).


<h2 dir="rtl" align="right"> הורדות השלמה </h2>

<div dir="rtl" align="right">
חלק זה רלוונטי אם הסקריפט שהרצתם ביקש מכם להתקין Python או Git.
</div>

<h3 dir="rtl" align="right"> עדכון גרסת Python </h3>

<div dir="rtl" align="right">

1. היכנסו ל[אתר ההורדות של פייתון](https://www.python.org/downloads/release/python-380/)
2. גללו למטה עד שאתם מגיעים לטבלה עם כותרת Files.
3. לחצו על `Windows x86-64 executable installer`.
4. פתחו את הקובץ שהורדתם ולחצו על `Install Now`.

</div>

<h3 dir="rtl" align="right"> הורדת Git </h3>

<div dir="rtl" align="right">

1. הורידו מ[האתר של גיט](https://git-scm.com/download/win)

2. אם ההורדה לא התחילה אוטומטית בחרו באפשרות הראשונה (`64-bit Git for Windows Setup`)

3. פתחו את הקובץ שירד ולחצו על `Install Now` ועל `Next` עד שזה יסיים את ההתקנה

</div>


<h2 dir="rtl" align="right"> קונפיגורציה ל-PyCharm </h2>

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
