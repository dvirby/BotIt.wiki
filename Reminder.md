Reminder is example for feature that used in `clear`, `calendar view`, `watch view`, `get_text` and also used in `schedule_actions` class.

.

**`For the full code you invited to take a look `[`Hear`](https://github.com/dvirby/BotIt/tree/main/Features/ExamplesFeatures/Reminder)**


# Important Examples

.

## use `get_text`

This part of code get time from the user.

```python
self.ui.get_text(session, lambda s,t:self.create_reminder(s,t,chosen))
```
### Explain

* **`session: Session`-** is usual session. 
* **`lambda s,t:self.create_reminder(s,t,chosen)`-** method that get the text (`t`- the text from the user)

.

## use `calendar view`

This part of code get date from the user.

```python
def main(self, session: Session):
      self.ui.create_date_choose_view(session, self.choose_date).draw()

def choose_date(self, view:DateChooseView,  session: Session,chosen):
      """choose date"""
      self.ui.clear(session)
      self.ui.create_time_choose_view(session,lambda v,s,d:self.choose_time(s,datetime.datetime.combine(chosen,d.time()))).draw()
```
### Explain

* **`view:DateChooseView`-** is the object of `DateChooseView` from `create_date_choose_view` method.

* **`chosen`-** is chosen date.

* **`session: Session`-** is usual session.

.

## use `time view`

This part of code get time from the user.

```python
self.ui.create_time_choose_view(session,lambda v,s,d:self.choose_time(s,datetime.datetime.combine(chosen,d.time()))).draw()

def choose_time(self,  session: Session, chosen ):
```
### Explain

* **`chosen`-** is chosen time.

* **`session: Session`-** is usual session. 

.

## scheduled method

This part of code get time from the user.

```python

scheduled_action.start_sync_action_by_date( chosen,lambda s: self.show_task(session, text))

```
### Explain

* **`lambda s: self.show_task(session, text)`-** the method will called.

* **`chosen`-** the date the method will start.