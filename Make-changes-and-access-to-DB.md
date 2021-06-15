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


