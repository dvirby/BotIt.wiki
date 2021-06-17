# Access to DB

Let's take a look in `washing_machine` feature 

```python
def check_available(self,name:str) -> bool:
    """checking if washing machine in used"""
    washing_machine=washing_machine_db.objects(name=name)
    for machine in washing_machine:
       if (machine.end_time==None or machine.end_time<datetime.now()):
           return True
    return False
```

### Explain:

`washing_machine_db` is the document, the object.

`washing_machine_db.objects()` is all the objects of `washing_machine_db` that exist.

`washing_machine_db.objects(name=name)`- filter, give only the objects' that the field name is equal to name

# Make changes on DB

```python
def hold(self,name:str,mode:str,end_time:datetime, user:User)-> bool:
    """catching the washing machine to use"""
    if(not self.check_available(name)):
        return False
    washing_machine=washing_machine_db.objects(name=name)[0]
    washing_machine.user = user
    washing_machine.mode = mode
    washing_machine.remind = False
    washing_machine.end_time = end_time
    washing_machine.save()
    return True
```

### Explain:

`washing_machine.save()` update or create new object in the collection `washing_machine_db`.

`washing_machine_db.objects(name=name)`- filter, give only the objects' that the field name is equal to name
