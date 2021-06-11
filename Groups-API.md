##Groups API

The groups API helps making group and managing them. You can see examples of it in the groups( here add a link) feature.

## Why do we need groups?

Groups can be used to send a messege to some specific people, to make an attendance list and much more!

## How to create a new group?

To create a new group we need to import groups.py and make a new group object. The group object need to get the group name, description, participants(user type list) and admins(user type list).

```python
from APIs.OtherAPIs.DatabaseRelated.Group import groups

groups.create_new_group("group name", "group description", [user1,user2...], [user 2])
```

The group will now be saved in the databese.

## Changing group detailes

To change a group detailes with a give group "group1", you just need to change the group's atribbutes and use the .save() function in order to save the new detailes in the data base instead the previous ones:

```python

group1.name = new_name

group1.description = new_description

group1.participants = new_participants

group1.admins = new_admins

```

## get all the groups where specific user belongs

```python
from APIs.OtherAPIs.DatabaseRelated.Group import groups
user_groups = groups.get_user_groups(user)
```

| פרמטר | הסבר |
| ------ | ------ |
| user | המשתמש שעבורו אנחנו רוצים לקבל את כל הקבוצות שלו |

פונקציה זו תחזיר לנו מערך של כל ה-Groups שהUSER נמצא בהם.
 
## בדיקת האם USER שייך לקבוצה מסויימת
יש שתי דרכים לעשות את הבדיקה הנ"ל.
הדרך הראשונה בהינתן שם של קבוצה ו-USER אז נכתוב: 
```python
is_in_group = Group.is_user_on_group(user, group_name)
```

| פרמטר | הסבר |
| ------ | ------ |
| user | המשתמש שאנחנו רוצים לבדוקאם הוא נמצא בקבוצה מסויימת |
| group_name | השם של הקבוצה שאנחנו מעוניינים לבדוק אם המשתמש נמצא בה |

במידה והמשתמש נמצא אזי is_in_group יהיה שווה true ו-false אחרת

הדרך השנייה זה בהינתן שיש לך אובייקט GROUP ואובייקט USER, ניתן לעשות 
```python
if user in gruop:
   code...
```



