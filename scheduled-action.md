`scheduled_action` class allows you to create scheduled one-time method.

## Useful methods

### by delay

```python
def start_sync_action_by_timer( delay:int, action: Callable)
```

| parameter | explanation |
| ------ | ------ |
| delay | The time of the delay (in seconds), from the moment the method called. | 
| choose_callback | The function to be called when the time is ending. | 

### by date

```python
def start_sync_action_by_date( date:datetime, action: Callable)
```

| parameter | explanation |
| ------ | ------ |
| chosen_date | The date the method will called. | 
| choose_callback | The function to be called when the time is ending. | 

## Example

This example taken from `Washing machine` feature, let's take a quick look:

```python
scheduled_action.start_sync_action_by_date(hold_time, lambda: Reminder.show_task(self, session, hold_details))
```

this code line, call to the function `Reminder.show_task(self, session, hold_details)` that remind the user the washing machine ending in `hold_time`.