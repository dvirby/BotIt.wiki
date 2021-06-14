Here you will find all the basic communication with user functions. 

## View object

Sending a message to the user will be done in two steps. The first step is creating a view type object and the second step is sending that object to the user. View is an object type that can be sent to the user.

Creating a view is done by different actions on self.ui, depends on the type of the message you want to send.

After creating a View, you can send it with the draw() function.

These are all the view types and their examples:

## Sending a text message

To create a text massage we will use the create_text_view() function:

```python
msg = self.ui.create_text_view(session, text)
```

| parameter | explanation |
| ------ | ------ |
| session | The regular session object. It is always a parameter |
| text | The text in the massage | 

After you created a View, you can send it with the draw() function:

```python
msg.draw()
```

You can write these two actions in one line. For instance, if you want to send the word "hello" to the user, you can use the following code:

```python
self.ui.create_text_view(session, "Hello world").draw()
```

## Send a button list

A button list is a text message with buttons below it. You decide what happens when each button is pressed.

For instance creating a button list View and sending it will look like this:

```python 
msg = self.ui.create_button_group_view(session, text, buttons)
msg.draw()
```

| prameter | explanation |
| ------ | ------ |
| session | The regular session object. It is allways a parameter |
| text | The text of the text message that will be sent above the buttons | 
| buttons | A list of buttons created by self.ui.create_button_view() | 

**Note:** in the next section will be more explain and example about button and specifically buttons list.


`important!` creating and sending button list doesn't stop your code. For example, the following code won't work:

```python
buttons = []
buttons.append(self.ui.create_button_view("Change group name", lambda s: self.change_name(group)))
buttons.append(self.ui.create_button_view("Change group description", lambda s: self.change_description(group)))
buttons.append(self.ui.create_button_view("Add participants", lambda s: self.add_participants(group)))
buttons.append(self.ui.create_button_view("Subtract participants", lambda s: self.subtract_participants(group)))
buttons.append(self.ui.create_button_view("Add admins", lambda s: self.add_admins(group)))
buttons.append(self.ui.create_button_view("Subtract admins", lambda s: self.subtract_admins(group)))

self.ui.create_button_group_view(session, "What do you want to do?", buttons).draw()
self.ui.create_text_view(session, "You pressed a button!").draw()
```

The "You pressed a button" message will be sent immediately after the button list. It will not wait for the user to press a button! In order to make the message be sent only after the user presses a buton.


## Create button and examples

Creating buttons for the button list is made by the self.ui.create_button_view() function:

```python
self.ui.create_button_view(title, func_to_call, url)
```

| parameter | explanation |
| ------ | ------ |
| title | The text on the button |
| func_to_call | The function that will be called when the user taps the button. It usually gets only the session object but can get more variables if it's lambda |
| URL (optional)| The URL that the button referenced to |

For instance, the following code is taken from the beta URLs feature. It sends a button list to the user that each button referenced to different kind of URL.
```python
buttons = [ #link to other bot
            self.ui.create_button_view("skeddy", lambda s: self.ui.clear(session), "https://t.me/skeddy"),
            #link to website
            self.ui.create_button_view("gif", lambda s: self.ui.clear(session), "https://dontasktoask.com/"),
            #clear the session
            self.ui.create_button_view("Cancel", lambda s: self.ui.clear(session))]
self.ui.create_button_group_view(session, "URL buttons", buttons).draw()
```

## How to use lambda?
The following code is taken from the manage groups feature. It sends a button list to the user asking him what detail he wants to change in the group:

```python
buttons = []
buttons.append(self.ui.create_button_view("Change group name", self.change_name))
buttons.append(self.ui.create_button_view("Change group description", self.change_description))
buttons.append(self.ui.create_button_view("Add participants", self.add_participants))
buttons.append(self.ui.create_button_view("Subtract participants", self.subtract_participants))
buttons.append(self.ui.create_button_view("Add admins", self.add_admins))
buttons.append(self.ui.create_button_view("Subtract admins", self.subtract_admins))

self.ui.create_button_group_view(session, "What do you want to do?", buttons).draw()
```

What happens if we want to deliver more information when the button is pressed, like a specific group object? In this case we use lambda.

If we want that the called function will get a group object, we will use lambda like this:

```python
buttons = []
buttons.append(self.ui.create_button_view("Change group name", lambda s: self.change_name(group)))
buttons.append(self.ui.create_button_view("Change group description", lambda s: self.change_description(group)))
buttons.append(self.ui.create_button_view("Add participants", lambda s: self.add_participants(group)))
buttons.append(self.ui.create_button_view("Subtract participants", lambda s: self.subtract_participants(group)))
buttons.append(self.ui.create_button_view("Add admins", lambda s: self.add_admins(group)))
buttons.append(self.ui.create_button_view("Subtract admins", lambda s: self.subtract_admins(group)))

self.ui.create_button_group_view(session, "What do you want to do?", buttons).draw()
```
Note that in this case lambda is a function that gets only session, but it calls to another function that gets more parameters.

Good example that taken from `washing_machine` feature for insert value to lambda.


```python
def choose_mode(self,  session: Session,name):
    """choose washing machine mode method"""
    self.ui.clear(session)
    buttons = []
    for mode in modes.keys():
        buttons.append(self.ui.create_button_view(mode, lambda s, value=mode:self.create_holding(session, value, name)))
    self.ui.create_button_group_view(session, "Choose mode", buttons).draw()
```

`Pay attention`

if you replace 
`lambda s, value=mode:self.create_holding(session, value, name))`

In:
`lambda s: self.create_holding(session, mode, name))`

all the lambda give the last value in the array, and don't different mode value.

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
    buttons.append(self.ui.create_button_view("Change group name", lambda s: self.change_name(group)))
    buttons.append(self.ui.create_button_view("Change group description", lambda s: self.change_description(group)))
    buttons.append(self.ui.create_button_view("Add participants", lambda s: self.add_participants(group)))
    buttons.append(self.ui.create_button_view("Subtract participants", lambda s: self.subtract_participants(group)))
    buttons.append(self.ui.create_button_view("Add admins", lambda s: self.add_admins(group)))
    buttons.append(self.ui.create_button_view("Subtract admins", lambda s: self.subtract_admins(group)))

    self.ui.create_button_group_view(session, "What do you want to do?", buttons).draw()

def get_specific_country_data(self, session: Session, country: str):
    data = self.data[country]
    self.ui.create_text_view(session, data).draw() 

def change_name(self, group):
    self.ui.create_text_view(session, "What is the new group name?").draw()
    self.ui.get_text(session, self.newName)
```

When the user will press the button that says "Change group name" the function will be called with the parameter.

## Get text from user

Getting text from the user will look like this:

```python

self.ui.get_text(session, func_to_call)

```

| parameter | explanation |
| ------ | ------ |
| session | The regular session object. It is allways a parameter |
| func_to_call | The function that will be called when the user will send a text message. It gets the session object and the text the user sent | 

For instance, if we want that when the user sends a word or a greeting to the bot, the bot will send the same word or greeting back we will use the following code:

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

It's tha same like getting text from the user, but this time the func_to_call() function gets an image, not text. 

The returned function is a file object type, which you can't work with - you need to download the image itself. You can do it with file.download() function. For instance, the following code will get an image from the user and save it as image.png:

```python

def main(self, session: Session):
    self.ui.get_photo(session, self.get_photo)

def get_photo(self, session: Session, photo: telegram.File):
    photo_path = str("image.png")
    photo.download(custom_path=photo_path)

```
