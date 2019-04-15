# Dymo requests
Dymo’s .JS library and other SDK’s can be found here:
[Dymo Developers](http://developers.dymo.com/category/sdk-samples/)

The Dymo Label Software offers a Webservice called DymoWebService (DWS).
This is used for online pages to integrate with Dymo LabelWriter printers.

DWS acts as a middleman between a web page and the labelWriter software.
DWS has a test page that's hosted at: https://127.0.0.1:41951/DYMO/DLS/Printing/Check
The certificate that's used is self signed. So keep that in mind when making requests

## Understanding the request and Dymo XML format:
