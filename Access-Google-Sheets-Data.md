# JavaScript Code to Access Google Sheet Data

Using the following URL and column names:

* URL: https://spreadsheets.google.com/feeds/list/15oORluAXFWZBD1thTLHIZADg2fBNhJ2LrcLCDXftcpM/od6/public/values?alt=json
* Columns:
  * `gsx$oldlinenumber`
  * `gsx$linenumberchange`
  * `gsx$routechanges`
  * `gsx$stopchanges`
  * `gsx$frequencychanges`

Example JavaScript code to access a value and print it to the console:

```
const data_url = "https://spreadsheets.google.com/feeds/list/15oORluAXFWZBD1thTLHIZADg2fBNhJ2LrcLCDXftcpM/od6/public/values?alt=json";

$.getJSON(data_url , function(data) {
  var entry = data.feed.entry;
  $(entry).each(function() {
    console.log(this.gsx$oldlinenumber.$t);
  });
});
```