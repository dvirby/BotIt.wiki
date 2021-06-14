# What is Object?
Object is one way to 
Lets take a quick look about one of the most important Object in  this API.
and its of course User Object 

# What is collections?
A collection is a group of documents stored in MongoDB, and can be thought of as roughly the equivalent of a table in a relational database. Getting a collection in PyMongo works the same as getting a database:

Now lets see example:
```python
class User(Document):
    meta = {'collection': 'users_info'}
    email: str = StringField()
    name: str = StringField(max_length=100)
    mahzor: int = IntField()
    gender: str = StringField(max_length=10)
    # todo use from typing import __future__
    team_commander: User = ReferenceField('self')
    mahzor_commander: User = ReferenceField('self')
    phone_number: str = StringField()
    telegram_id: int = LongField()
    mahzor_admin: bool = BooleanField()
    bot_admin: bool = BooleanField()
    special_attributes: dict = DictField()
    birthday: datetime.date = DateField()
```