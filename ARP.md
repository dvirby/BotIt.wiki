In this page we will understand how one of the basic features that our bot has to offer - ARP - works.

# About the code

We actually have less than 20 significant lines of code!

### Structure

Each feature class inherited from the BotFeature class.
This is what it looks like in the code:

```python
from BotAPI.Feature.bot_feature import BotFeature
...

class ARP(BotFeature):

    def __init__(self, ui: UI):
        super().__init__(ui)
    
    def get_command(self) -> str:
        return "arp"

    def get_summarize_views(self, session: Session) -> [View]:
        return []

    def is_authorized(self, user: User) -> bool:
        return "user" in user.role

    def main(self, session: Session) -> None:
        ...
```

<div dir="rtl" align="right">

We will go over everything we see here: 

* `class ARP(BotFeature)` : The decleration of the class which inherits from `botFeature`
 

* `__init__`: The constructor. you'll never have to call this constructor yourself! The bot itself creates an object of your feature when it starts running.  

* `get_command`: The function return the name of the feature.

* `get_summarize_views` The get_summarize_views method returns what you want to display to the user when the feature finishes running. Specifically here we do not return anything, but how can it be done anyway?
- The method accepts a session object as an argument. The object contains information that can be useful for your implmentation, such as details about the user etc. You can read about it here: [session]() 
- The method returns an array of View objects. You can read about them here: [views]()

* `is_authorized`: the function accepts a user (Object User) and return whether it has permission to use the feature

* `main` - The function that called when a user starts the feature. This is where the logic of your feature begins. 
</div>

### The Logic
It is recommended to you read before this section the documentation of the [UI] (Using Telegram UI). 

```python
    def main(self, session: Session) -> None:
        self.ui.create_text_view(session, "Who to look for?").draw()
        self.ui.get_text(session, self.got_name_from_user)

    def got_name_from_user(self, session: Session, name: str) -> None:
        users = User.objects

        data = {}
        for user in users:
            data[user.name] = user

        def try_again(s: Session) -> None:
            self.ui.clear(s)
            self.main(s)

        self.ui.create_closest_name_view(session, data, name, 5, lambda s, u: self.button_pressed(s, u), try_again).draw()

    def button_pressed(self, session: Session, user: User) -> None:
        self.ui.clear(session)
        self.ui.summarize_and_close(session, [self.ui.create_contact_view(session, user.name, user.phone_number, user.email)], True)
```

<div dir="rtl" align="right">

What we see here?

* The `main` function, (called when a user starts the feature), asks the user for an input message. Once the user sends a message, its contents will be forwarded (as str) to the method got_name_from_user. 

* The function `got_name_from_user` first read from the DB all the users save it to `users` list and create new list of the names of all the users - `data` list.
Then it decalres on `try_again` function that will be exaplined soon, and call create_closest_name_view that you can read about it in detail here: [wikitodo]()
the `create_closest_name_view` function create list of 5 buttons of names in `data` that close to given `name`.
when one of button is pressed `button_pressed` is called.
and there is also `try again` button that call the `try_again` function that clear the screen and restart the feature.

* The `button_pressed` function deletes the screen and finishes the running of the feature and sends a summary message using `ui.summarize_and_close` (read about it here [wikitodo]()). The summary message is `ContactView` [wikitodo](views) message of the chosen name.

</div>