Selfietorium is configured through a json file - boothsettings.json.  


| Configuration Entry  | Allowable Values | Explanation |
| -------------------- | ---------------- |-------------|
| layout | A path to a template file |This value is the template file that selfietorium will use.|
| prePhotoPhrase |A phrase that Selfietorium will display before taking a photo|If selfietorium cannot find a pre-photo phrase in the template, then this phrase will be used instead.|
|photostore|A path to a folder where the photos will be stored|each activation of the camera will create a time stamped folder within the photo store to store photos that are taken.|
|preenTime|A whole number value (floating point numbers are rounded down)|the number of seconds for subjects to pose|
|Font|Font Name|Font used when writing messages to the subjects|
|size|numeric value|the size of font to use when displaying messages|
|FontColour|colour expressed as a [rrr,ggg,bbb] - where rg & b relate to red green and blue colour values, ranging between 0 and 255 |Colour of the font used for messages|
|photosTaken|number|The total number of photos taken.|
|sheetspercartidge|Numer of sheets per cartridge||
|ErrorFont|Font used during error messages||
|ErrorFontSize|size of font use for error messages||
|TweetPhrase|Message used when tweeting the photo that selfietorium just composited||