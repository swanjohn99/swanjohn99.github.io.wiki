#Clasp tutorial 
Create the google spreadsheet, goto extensions and click on "google app script", switch tab to the google app script page and copy the script id.

On your local folder type
clasp clone '1xuC63r-taOqLTeQckaekyyYAB8VbDjPqJ_0OlpR6tAlzS26ZEXOdlSlo'
clasp push
New-Item -Path ".gitignore" -ItemType File
 Add-Content .gitignore ".clasp.json"