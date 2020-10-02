# Data Source

## Set up a Google Sheet

Create a new Google Sheet using the first row for column names.

Make it public:
* Using the **Share** button, turn link sharing on to "Anyone on the internet with this link can view".
* Go to File -> Publish to the Web, and Publish the entire document as a webpage.

##  Find the SPREADSHEET ID

Find the `SPREADSHEET ID` in the URL and save it somewhere:

`https://docs.google.com/spreadsheets/d/___SPREADSHEET_ID___/edit#gid=1658254145`

Example:
* URL: https://docs.google.com/spreadsheets/d/15oORluAXFWZBD1thTLHIZADg2fBNhJ2LrcLCDXftcpM/edit#gid=0
* SPREADSHEET ID: `15oORluAXFWZBD1thTLHIZADg2fBNhJ2LrcLCDXftcpM`

## Find the WORKSHEET ID

Plug the `SPREADSHEET ID` into this URL:

`https://spreadsheets.google.com/feeds/worksheets/___SPREADSHEET_ID___/public/basic?alt=json`

Example:
* SPREADSHEET ID: `15oORluAXFWZBD1thTLHIZADg2fBNhJ2LrcLCDXftcpM`
* URL: https://spreadsheets.google.com/feeds/worksheets/15oORluAXFWZBD1thTLHIZADg2fBNhJ2LrcLCDXftcpM/public/basic?alt=json

Go to that URL and find the `entry` array.  You can use Ctrl-F to search the text on the page.  Viewing the JSON data will be easier if you have a browser plugin like JSONView that automatically formats the JSON and allows you to collapse/expand sections.

Each worksheet in your Google Sheet will be represented by a distinct object inside the `entry` array. Find the object that represents the worksheet you want to pull data from.  Inside that object, find `id` and its corresponding URL.  From that URL, get the `WORKSHEET ID` and save it:

`https://spreadsheets.google.com/feeds/worksheets/15oORluAXFWZBD1thTLHIZADg2fBNhJ2LrcLCDXftcpM/public/basic/___WORKSHEET_ID___`

Example:
* URL: https://spreadsheets.google.com/feeds/worksheets/15oORluAXFWZBD1thTLHIZADg2fBNhJ2LrcLCDXftcpM/public/basic/od6
* WORKSHEET ID: `od6`

## Build the JSON URL

Plug the `SPREADSHEET ID` and `WORKSHEET ID` into this URL:

`https://spreadsheets.google.com/feeds/list/___SPREADSHEET_ID___/___WORKSHEET_ID___/public/values?alt=json`

Example:
* SPREADSHEET ID: `15oORluAXFWZBD1thTLHIZADg2fBNhJ2LrcLCDXftcpM`
* WORKSHEET ID: `od6`
* URL: https://spreadsheets.google.com/feeds/list/15oORluAXFWZBD1thTLHIZADg2fBNhJ2LrcLCDXftcpM/od6/public/values?alt=json

Now you have a URL that returns your spreadsheet data in JSON format.  Inside the `entry` array is an object for each row of the spreadsheet. Inside each object, data values can be accessed using the column name in this format:

`gsx$__COLUMN_NAME_`

Note that column names will have spaces removed and will be in all lower case.

Example:

```
gsx$oldlinenumber: {
  $t: "302"
},
gsx$linenumberchange: {
  $t: "Merging with the 2."
},
gsx$routechanges: {
  $t: "Direct route between USC/Exposition Park and Hollywood."
},
gsx$stopchanges: {
  $t: "Less used bus stops will be consolidated."
},
gsx$frequencychanges: {
  $t: "Weekdays: will range from 7.5-15 minutes in the evenings. Weekends: will range from 10-15 minutes. Owl Service runs every 60 minutes."
}
```