## Groups API

The groups API helps making groups and managing them. You can see examples of it in the [groups features](Groups-Features).

## Why do we need groups?

Groups can be used to send a messege to some specific people, to create an attendance list and much more!

## How to create a new group?

To create a new group we need to import groups.py and make a new group object. The group object needs to get the group name, description, participants(user type list) and admins(user type list).

```python
from APIs.OtherAPIs.DatabaseRelated.Group import groups

groups.create_new_group("group name", "group description", [user1,user2...], [user 2])
```

The group will now be saved in the database.

## Changing group detailes

To change a group details with a given group "group1", you just need to change the group's atribbutes and use the .save() function in order to save the new details in the database instead of the previous ones:

```python

group1.name = new_name
group1.description = new_description
group1.participants = new_participants
group1.admins = new_admins

```

## Get all the groups where the specific user belongs

```python
from APIs.OtherAPIs.DatabaseRelated.Group import groups
user_groups = groups.get_user_groups(user)
```

User is the user we want to check. The function will return a list with all the user's groups.
 
## Check if an user belongs to a spesific group

There are two ways to check if an user belongs to a spesific group.

The first way is to use the is_user_on_group function and give it the user and the group.

```python
is_in_group = Group.is_user_on_group(user, group_name)
```

If the user is in the group is_in_group will be True. Otherwise it will be False.

The second way is by an "if" statement:
```python
if user in gruop:
   code...
```

## Example
For instace, if we want to send all the users in a specific group, which we call "group1", a message - we will use the following code:

```python
from APIs.OtherAPIs.Constraint.UserConstraint.user_constraint import MachzorConstraint, UserConstraint

users = UserConstraint.get_users_with_constraint(MachzorConstraint(User.mahzor))
#Get all the bot users

for u in users:
    if u in group1:
        session = self.ui.create_session("send to group", u)
        self.ui.create_text_view(session, "you are in group 1").draw()

```