# Working with Google Sheets
As written in () it is possible to access and use google sheets in your API.
It is powerful tool that can be very useful
An example for feature that use this tool is [library feature](feature_library).

## Access to Spreadsheet
In order to work with a sheet we need to get its spreadsheet_id.
you can find it in the url of the sheet - it will be in that format: `https://docs.google.com/spreadsheets/d/***spreadsheet_id***/edit#gid=0`

To be able to use functions of access you need to get the object that returned by `GoogleSheets.get_instance()`
the best way to do it is using 'with' like this as follows:

```python
with GoogleSheets.get_instance() as gs:
    ... usage of gs ...
```

## Reading and Writing to sheet
There are two functions you may use in order to read from your sheet or write to your sheet

``` python 
gc.get_range(spreadsheet_id: str, sheet_name: str, range_name: str, major_dimension: str = MAJOR_DIMENSION_ROWS)
gc.set_range(spreadsheet_id: str, sheet_name: str, range_name: str, values: [[str]], value_input_option=VALUE_INPUT_OPTION_USER_ENTERED)
```

explantion about the parameters:

* `spreadsheet_id`: as wrriten above (from the url of the sheet)

* `sheet_name`: name of the sheet (by default it will be sheet1, it is written at the bottom of the document)

* `range_name`: The requested range. To choose a rectangle, enter the names of the upper-left corner and the lower-right corner separated by colon (for example, A1:D17). You can also select entire rows or columns (for example, C:E or 6:6). 

* `values` the valus to write (list of lists)

* `major_dimension`, `value_input_option`:  Technical options for input or output form. Details in Google documentation, link below. 
.

the format that we get the data is list of lists.
for example if we choose to get data from rectangle and save it in variable called `data`,
`data[0]` will be the first row in the rectangle and `data[0][0]` will be the first element(first row and first column)


## Example
An example for feature that use this tool can be found in [library feature](feature_library).

Example for Copying cell range A1: B10 from sheet `Sheet1`to sheet `Sheet2`: 

``` python
from APIs.GoogleSheets import GoogleSheets

with GoogleSheets.get_instance() as gs:
    data = sheets.get_range(
        "1bO7ZXxMeoh4J4ocZxnyVawm9dH75qBsaCyVojon50Ik",
        "Sheet1",
        "A1:B10"
    )

    sheets.set_range(
        "1bO7ZXxMeoh4J4ocZxnyVawm9dH75qBsaCyVojon50Ik",
        "Sheet2",
        data,
        "A1:B10"
    )
```

## Further reading 
You can see in google sheets API website about more functions and abilities you can use.
[google sheets API ](https://developers.google.com/sheets/api)