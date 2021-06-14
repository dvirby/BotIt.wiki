## Create a form

A form will be used when you want to get different types of information from the user at once. With FormActivity we can make a from and send it to the user, and when he presses the "send form" button we will get his answers.
FormActivity supports the following input types:

| TextField | regular text |
| ------ | ------ |
| PictureField | upload a picture |
| CheckBoxField | checklist (multi-choise from given options) |
| DateField | choose a date |
| TimeField | choose a hour | 

Each of these fields has an attribute that will be called "value" after you fill the form. It will store the data sent by the user.
In the change profile feature, which lets the user change his profile details that are stored in the database, we use a form. To make the form, we had to create an object with a constructor (_init_ function). Each of the function attributes is a field in the form. For instance, to get from the user his name, e-mail adress and whether he is an Admin we will use the following code:

```python

class UserDetailesForm:

    def __init__(self):
        self.eMail = TextField(name="email", msg="What is your E-mail?")
        self.name = TextField(name="name", msg="What is your name?")
        self.is_admin = CheckBoxField(name="admin", msg="Are you admin?",options=['yes'])


```
Although each field has different input types, it still has two basic arguments.

- name: how the field will look in the form
- msg: the massage that will be shown to the user whes he taps the field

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

The "if" statement checks if the user missed input his name and if so asks him to do it.


Our feature will look like this:

![image](https://user-images.githubusercontent.com/82936591/121675914-b5f00300-cabc-11eb-8520-845a0a9bb614.png)


When we presses the "send form" button all of our details will be saved in the database.