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
self.ui.create_form_view(session, CreateGroupForm(), "please insert the following details:", self.func1).draw()
```
