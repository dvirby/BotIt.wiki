The groups features are used in the bot and we show parts of them here as example for using the groups API.

## Create a new group

The "create a new group" feature is shown only to the bot admin, and it helps him create new groups easily through the bot without opening the database. In order to show the feature only to the bot admin, we need to add the following function to the feature:

```python
def is_authorized(self, user: User) -> bool:
    return "bot_admin" in user.role
```
The function checks if the user have "bot_user" attribute in his role. This attribute is added to his role if he says he is an admin when he registers or changes his profile.

To create a new group, we send a form to the user.

```python
from BotFramework.create_group_form import CreateGroupForm
self.ui.create_form_view(session, CreateGroupForm(), "please insert the following details:", self.func1).draw()
```

![image](https://user-images.githubusercontent.com/82936591/121767865-abd50f80-cb63-11eb-875c-d6333269d9c0.png)

After the user presses the "send form" button we get all his answeres in the func1() function, and create a new group:

```python
from APIs.OtherAPIs.DatabaseRelated.Group import groups
    def func1(self, session: Session, form_activity: FormActivity, form: CreateGroupForm):
        groups.create_new_group(str(form.groupName.value), str(form.description.value), form.participants.value, [])
```
