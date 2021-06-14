
## Build your first feature


Lets write our first feature - the user sends a text message to the bot, and the bot sends the same message back to the user

1. Enter `Features/<feature>-<your_name>/UI/<feature>-<your_name>` file.
2. First, change the class name to: `<feature>-<your_name>`.
3. Now we will write the logic, inside the main() function:

```python
self.ui.create_text_view(session, "What message to send?").draw()
self.ui.get_text(session, self.send_text_back_to_usr)
```

You don't need to understand what is 'sessio' - it will be on every function connected with communication with the user.

The send_text_back_to_user argument is the function that will be called after we get input from the user. It will get the user's input as 'str'.

4.Now let's make the function that get_text() is calling. It will look like this:

```python
def send_text_back_to_usr (self, session, usr_string)
```

Where did the third variable came from? The function 'get_text' will call that function, when 'usr_string' is the text the user sent.

5.Now we just need to make the function send a text message with the text it got from the user. The function's body:

```python
self.ui.create_text_view(session, usr_string).draw()
```

We finised coding! We just need to run the code. 
סיימנו לכתוב! נשאר רק להריץ.

6.Open the file main.py and run it on Pycharm ( maybe some red messages will be shown to you while running. It's fine if the code works)
7. On telegram, get in to the chat with your bot, send '/list' and choose the first option.
8. Congratulations! Why is this working? The bot-token you wrote in the beginning makes the bot to act as you proggrammed it.