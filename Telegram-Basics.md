כאן תמצאו את כל הפעולות הבסיסיות בתקשורת של הבוט בטלגרם.

<div dir="rtl" align="right">

[[_TOC_]]

</div>

## View object

Sending a message to the user will be done in two steps. The first one is creating an view type object and the second one is sending that objec to the user. View is an object type that can be sent to the user.

Creatin a view is done by different actions on self.ui, depends on the type of message you want to send.

After creating a View, you can send it with thw draw() function.

These are all the view types and examples of them:

## Sending a text message

To create a text massage we will use the create_text_view() function:

```python
msg = self.ui.create_text_view(session, text)
```

| parameter | explanation |
| ------ | ------ |
| session | The regular session object. It is always a parameter |
| text | The text in the massage | 

After you created a View, tou can send it with the draw() function:

```python
msg.draw()
```

You can right these two actions in one line. For instance, if you want to send "hello" to the user, you can use the following code:

```python
self.ui.create_text_view(session, "שלום").draw()
```

## Send a button list

A button list is a text message with buttons below it.You decide what happens when each button is pressed.

Creating a button list View and sending it will look like this:

```python 
msg = self.ui.create_button_group_view(session, text, buttons)
msg.draw()
```

| prameter | explanation |
| ------ | ------ |
| session | The regular session object. It is allways a parameter |
| text | The text of the text message that will be sent above the buttons | 
| buttons | A list of buttons created by self.ui.create_button_view() | 

Creating buttons for the button list is made by the self.ui.create_button_view() function:

```python
self.ui.create_button_view(title, func_to_call)
```

| parameter | explanation |
| ------ | ------ |
| func_to_call | The function that will be called when the user taps the button. It usually gets only the session object but can get more variables if it's lambda |
| title | The text on the button |

For instance, the following code is taken from the corona updates feature. It sends a button list to the user asking him if he wants to see information about all the countries or about a specific country:

```python
buttons = []
buttons.append(self.ui.create_button_view("information about all the countries", self.print_all_country_data))
buttons.append(self.ui.create_button_view("choose a specific country", self.get_specific_country_name))

self.ui.create_button_group_view(session, "What would you like to see?", buttons).draw()
```

What happens if we want to deliver more information when the button is tapped, like what is the preesed country name? In this case we use lambda.

If we want that get_specific_country_name() function will get a coutry name, we will use lambda like this:

```python
buttons = []
buttons.append(self.ui.create_button_view("information about Germany", lambda s: self.get_specific_country_name(s, "germany")))
buttons.append(self.ui.create_button_view("information about Isreal", lambda s: self.get_specific_country_name(s, "israel")))

self.ui.create_button_group_view(session, "what whould you like to see?", buttons).draw()
```

Note that in this case lambda is a function that gets only session, but it calles to another function that gets more parameters.

`important!` creating and sending button list doesn't stop your code. For example, the following code won't work:

```python
buttons = []
buttons.append(self.ui.create_button_view("information about Germany", lambda s: self.print_all_country_data(s, "germany")))
buttons.append(self.ui.create_button_view("information about Isreal", lambda s: self.get_specific_country_name(s, "israel")))

self.ui.create_button_group_view(session, "what whould you like to see?", buttons).draw()
self.ui.create_text_view(session, "You pressed a button!").draw()
```

The "You pressed a button" message will be sent immediately after the buttons, It will not wait for the user to press a button! To make it be sent only after the user will press a buton, it needs to be in a seperate function, like shown before.


## Send an image

Sending an image will be done with this line:

```python
msg = self.ui.create_image_view(session, title, img_src)
```

| parameter | explanation |
| ------ | ------ |
| session | The regular session object. It is allways a parameter |
| title | The text that diacribes the image, which will be sent below it | 
| img_src | The image place. It should be just the image name plus it's ending | 


```python

self.ui.create_image_view(session, "apple", "apple.png").draw()

```


## Get information after a button is pressed

In order to do something when the user presses a button you need to write the func_to_call() function. For instace, the example from before:

```python
def main(self, session: Session):
    buttons = []
    buttons.append(self.ui.create_button_view("information about Germany", lambda s: self.get_specific_country_data(s, "germany")))
    buttons.append(self.ui.create_button_view("information about Israel", lambda s: self.get_specific_country_data(s, "israel")))

    self.ui.create_button_group_view(session, "what whould you like to see?", buttons).draw()

def get_specific_country_data(self, session: Session, country: str):
    data = self.data[country]
    self.ui.create_text_view(session, data).draw() 

```

When the user will press the button that says "information about Germany" the function will be called with the parameter. Note that both buttons call the same function, get_specific_country_data, but with different parameter - "germany" or "israel"
שימו לב ששני הכפתורים קוראים לפונקציה get_specific_country_data, אבל עם פרמטר אחר, שמועבר על ידי הלמבדה. כשהמשתמש ילחץ על הכפתור שאומר "מידע על גרמניה" הפונקציה תיקרא עם הפרמטר גרמניה, וכנ"ל אם הוא לוחץ על ישראל.


## Get text from user

Getting text frm the user will look like this:

```python

self.ui.get_text(session, func_to_call)

```

| parameter | explanation |
| ------ | ------ |
| session | The regular session object. It is allways a parameter |
| func_to_call | The function that will be called when the user will send a text message. It gets the session object and the text the user sent | 

For instance, if we want that when the user sends somthing the bot will send it back we will use the following code:

```python

self.ui.get_text(session, self.echo_text)

def echo_text(self, session, text):
    self.ui.create_text_view(session, text).draw()

```

The func_to_call() function can be lambda


`Important!` Like on the button list, the code that is after the get_text() will run immediately after the draw() function. If you want to do something after the user sends you an input, it should be on the func_to_call() function.


## Get an image from the user

Getting an image from the user is done the following way:
```python

self.ui.get_photo(session, func_to_call)

```

It's tha same like getting text from the user, but this time the func_to_call() function gets an image, not text  

The returned function is a file object type, which you can't work with - you need to download the image itself. You can do it with file.download() function. For instance, the following code will get an image from the user and save it as image.png:

```python

def main(self, session: Session):
    self.ui.get_photo(session, self.get_photo)

def get_photo(self, session: Session, photo: telegram.File):
    photo_path = str("image.png")
    photo.download(custom_path=photo_path)

```
