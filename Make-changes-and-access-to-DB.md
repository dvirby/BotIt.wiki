# Access to DB
Let's take a look in `washing_machine` feature 
'''python
def check_available(self, name: str) -> bool:
    """checking if washing machine in used"""
    washing_machine = washingMachine.objects(name=name)
    for machine in washing_machine:
        if (machine.end_time == None or machine.end_time < datetime.now()):
            return True
    return False
'''
`**Explain:**`
`washingMachine` is the document, the object.
 `washingMachine.objects()` is all the objects of `washingMachine` that exist.
`washingMachine.objects(name=name)`- filter, give only the objects' that the field name is equal to name

