Here you will find advanced actions in the ability of your feature to communicate with the bot.

<div dir="rtl" align="right">

[[_TOC_]]

</div>


## Sending a calendar

Create a `calendar view` (select a date) and then draw it as follows:

```python 
msg = self.ui.create_date_choose_view(session, choose_callback, chosen_date,view_container,title)

msg.draw()
```

| parameter | explanation |
| ------ | ------ |
| session | The usual `session` object, it is always passed to you as a parameter. |
| choose_callback | The function to be called when the user changes the date selection in the calendar. | 
| chosen_date | The date that will be mark at the beginning, when the board is sent to the user. Can be `None` and then there will be no selected day at first. | 
| title | The title we want to put at the top of the calendar. If we don't enter anything, there will be "Select Date". |

<p align="center" >![Choose_Date](uploads/df13f0e7a5401dc35c2544d359482148/Choose_Date.png)</p>

After sending a calendar, when the user selects the date of the function `choose_callback` will be called with the following parameters:

| parameter | explanation |
| ------ | ------ |
| view | Pointer to the specific `DateChooseView` that the user clicked on, in case you didn't save it yourself and you want to edit it after clicking.|
| session | The normal session object | 
| date | The selected date. | 

The following code snippet will send the user the selected date:

```python 

def main(self, session: Session) -> None:
     msg = self.ui.create_date_choose_view(session, self.choose_callback, None)

     msg.draw()

def choose_callback(self, view, session, date):
    self.ui.create_text_view(session, str(date)).draw()

```

## Sending a watch

Create a `watch view` (select an hour) and then draw it as follows:

```python 
msg = self.ui.create_time_choose_view(session, choose_callback, chosen_time)

msg.draw()
```

| parameter | explanation |
| ------ | ------ |
| session | The usual `session` object, it is always passed to you as a parameter. |
| choose_callback | The function to be called when the user changes the date selection in the calendar. | 
| chosen_time | An hour to be marked at the beginning, when the clock is sent. | 

![Choose_Time](uploads/b3940b8b5949aeb5f0181ccfd701014a/Choose_Time.png)


The following code snippet will send the user the time he selected:

```python 

def main(self, session: Session) -> None:
     msg = self.ui.create_time_choose_view(session, self.choose_callback, None)
     msg.draw()

def choose_callback(self, view, session, time):
    self.ui.create_text_view(session, str(time)).draw()

```


## שליחת רשימת שמות הכי דומים (בדומה לפיצ'ר arp)

שליחת רשימת שמות הכי דומים לטקסט מסויים מתוך מאגר של אובייקטים והשם שלהם נעשית על ידי אובייקטים מסוג ClosestNameActivity.

יצירת אובייקט תיעשה על ידי ui.create_closest_name_view:

```python
self.ui.create_closest_name_view(session, objects, key, count, func_to_call, try_again)
```

| פרמטר | הסבר |
| ------ | ------ |
| session | אובייקט session הרגיל, הוא תמיד מועבר לכם כפרמטר. |
| objects | מילון שמתאים שם לכל אובייקט. יוחזו לfunc_to_call רשימה של אובייקט שהשם שמתאים לו הכי קרוב לkey|
| key | השם לחיפוש מתוך המילון |
| count | כמות האפשרויות שיש להציג |
| func_to_call | פונקציה שתיקרא כאשר המשתמש יבחר אופציה. הפונקציה צריכה לקבל session ועוד משתנה o שיכיל את האובייקט עם השם שנבחר. | 
| try again | פונקציה שתיקרא אם המשתמש ילחץ על כפתור 'נסה שנית'. צריכה לקבל רק session. |

דוגמה לשימוש בclosest_name_view מתוך arp להלן:
```python

users = User.objects

data = {}
for user in users:
   data[user] = user.name

def try_again(s: Session) -> None:
    """
    This function call after the user press the try again button
    :return: None
    """
    self.ui.clear(s)
    self.main(s)

self.ui.create_closest_name_view(session, data, name, 5, lambda s,u: self.button_pressed(s, u), try_again).draw()

```
השורה הראשונה מקבלת את כל המשתמשים הקיימים.

לולאת הfor יוצרת מילון שמתאים לכל משתמש את השם שלו.
פונקציית הtry_again היא פונקציה שקוראת לפעולה הקודמת main.
השורה האחרונה יוצרת closest_name_activity עם הsession הנוכחי, עם המילון של המשתמשים והשמות שלהם, עם השם שמחפשים, עם 5 אפשרויות בחירה, ופונקציה שקוראת לפעולה הבאה button_pressed עם המשתמש שנבחר.


## ביצוע פעולה בזמן קבוע בעתיד

ביצוע פעולה בזמן קבוע בעתיד (למשל, כל שעה, או כל יום ראשון בשעה 3:00) תתבצע על ידי אובייקט Job. אובייקט Job מורכב משלושה מרכיבים: הפונקציה שתיקרא בזמן מסויים, הפרמטרים שהיא תקבל כשהיא תיקרא, והזמן שבו היא תיקרא.


ניתן ליצור Job קבוע רק במקום אחד, בפונקציית הget_scheduled_jobs. זוהי פונקציה שנמצאת בכל פיצ'ר ומחזירה רשימה של Jobים קבועים של הפיצ'ר. 

למשל, אם נרצה להכין פיצ'ר ששולח "בוקר טוב" לכל המתלם כל בוקר בשעה 7:00, נכתוב את הקוד הבא בתוך המחלקה good_morning.py (המחלקה של הפיצ'ר).

```python

def main(self, session: Session):
    self.ui.create_text_view(session, "בוקר טוב!").draw()

def get_scheduled_jobs(self) -> [ScheduledJob]:
    jobs = []
    for user in get_connection()['users_info'].find():
        jobs.append(ScheduledJob(lambda: self.main(Session("good_morning", user)), [], day="*", hour="7"))

    return jobs

```


 הפונקציה main בסך הכל שולחת הודעת טקסט למשתמש בsession כמו שעשינו עד עכשיו. מה שגורם לmain להיקרא לכל משתמש כל בוקר הוא הפונקציה get_scheduled_jobs. נעבור עליה שורה שורה.


קודם כל, יוצרים מערך jobs ריק.

אחר כך, עוברים על כל user על ידי קריאה מהdb. 

לכל user, מוסיפים למערך Job חדש. הפרמטר הראשון שלו הוא פרמטר חובה המייצג את הפונקציה שתיקרא. כאן השתמשנו בlambda שקורא לself.main עם session שמתאים למשתמש שכרגע עובדים איתו. הפרמטר השני (רשימה ריקה) הוא רשימת הפרמטרים שיועברו לפונקציה. כאן השתמשנו בlambda שלא מקבלת פרמטרים ולכן מעבירים רשימה ריקה. כל פרמטר נוסף לאחר שני הפרמטרים החובה הללו מציין זמן שבו הפעולה תיקרא. כאן הכוכבית בday אומר כל יום, וה3 בhour אומר בשעה 3 בבוקר. ניתן לראות פירוט מלא על מצייני זמן [כאן](https://apscheduler.readthedocs.io/en/stable/modules/triggers/cron.html).

## שליחת הודעה למשתמש אחר

ניתן לשלוח הודעות גם למשתמשים שאינם המשתמש ששלח את ההודעה. 

על מנת לעשות זאת, יש ליצור אובייקט Session חדש עבור הuser שאליו נרצה לשלוח הודעה. למשל, נדגים קיצד ניתן ליצור פיצ'ר annoy ששולח הודעה לכל המשתמשים מהמחזור של מי שהפעיל אותו.

```python

    def main(self, session: Session) -> None:
        users = UserConstraint.get_users_with_constraint(MachzorConstraint(session.user.mahzor))
        txt = session.user.name + " annoyed you!"
        
        for user in users:
            user_session = self.ui.create_session("annoy", user)
            self.ui.create_text_view(user_session, txt).draw()

        self.ui.create_text_view(session, "הצקתי לכולם").draw()

```

נעבור על קטע הקוד שורה שורה. ראשית, הוא נמצא בפונקציית main של הפיצ'ר, כלומר הוא מתבצע כאשר מישהו בוחר בפיצ'ר בתפריט הראשי. 

השורה הראשונה מוצאת את כל המשתמשים מהמחזור של המשתמש שהתחיל את הפיצ'ר.

השורה השנייה יוצרת את הטקסט שישלח לכל המשתמשים.

לולאת הfor עוברת על כל משתמש במחזור. לכל משתמש היא יוצרת session חדש על ידי הפעולה הבאה:

```python

Session.create_session(feature_name, user)

```

| פרמטר | הסבר |
| ------ | ------ |
| feature_name | שם הפיצ'ר שיוצר את הsession. צריך להיות זהה לשם הפיצ'ר שאתם כותבים. |

| user| המשתמש שעבורו תיווצר הsession, אובייקט מסוג User | 

לאחר יצירת הsession החדש, שולחים למשתמש על גבי הsession החדש את ההודעה. שימו לב להעברת הפרמטר user_session שנוצר עבור המשתמש הספציפי שאליו שולחים הודעה.

לבסוף, לאחר שליחת הודעה לכל המשתמשים במחזור, שולחים הודעה גם למשתמש המקורי שפתח את הפיצ'ר. הפעם מעבירים את הsession המקורי, שמשויך תמיד למשתמש שיזם את פתיחת הפיצ'ר.

## Create a form

A form will be used when you want to get different types of information from the user at once. With FormActivity we can make a from and send it to the user, and when he will press the "send form" button we will get his answers.
FormActivity supports the following input types:

| TextField | regular text |
| ------ | ------ |
| PictureField | upload a picture |
| CheckBoxField | checklist (multi-choise from given options) |
| DateField | choose a date |
| TimeField | choose a hour | 

Each of these fields has an attribut that after you fill the form will be called value. It will store the data the user sent.
In the change profile feature, which lets the user change his profile details that are stored in the data base, we use a form. To make the form, we had to creatr an object with a constructor (_init_ function). Each of the function attributes is a field in the form. For instance, to get from the user his name, e-mail adress and is he an admin we will use the following code:

```python

class UserDetailesForm:

    def __init__(self):
        self.eMail = TextField(name="email", msg="What is your E-mail?")
        self.name = TextField(name="name", msg="What is your name?")
        self.is_admin = CheckBoxField(name="admin", msg="Are you admin?",options=['yes'])


```
Although each field has different input types, it still have two basic arguments.

- name: how the field will look in the form
- msg: the massage that will be showed to the user whes he taps the field

Some of the field types have additional arguments, for example CheckBoxField has an argument options - a string list which is the options the user can choose from.


To show our form, we will import the form object and use the ui.create_form_view command:


```python
from BotFramework.user_detailes_form import UserDetailesForm

self.ui.create_form_view(session, UserDetailesForm(), "please insert the following details:", self.save_to_db).draw()

```

The command needs to get our form object, a title for the form and the callback function which will get all the user inputs.

The callback function will get self, session, form_activity from type FormActivity and the form object. It will be called when the user presses the "send form" button. To get one of the user inputs we will take the value of the input from the form. For instance, if we want to get the user's name we will use the following code:

```python

 def save_to_db(self, session: Session, form_activity: FormActivity, form: UserDetailesForm):
        user.name = form.name.value
        
        if user.name == None:
            self.ui.create_text_view(session, "Please insert your name!"
            return

```

The if statement checks if the user didn't input his name and asks him to do it.


Our feature will look like this:

![image](https://user-images.githubusercontent.com/82936591/121675914-b5f00300-cabc-11eb-8520-845a0a9bb614.png)


When we will press the "send form" button all our details will be saved in the data base

