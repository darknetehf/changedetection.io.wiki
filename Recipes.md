## Twitter

_**Requires Chrome webdriver enabled**_

Twitter is a little difficult but not impossible, their layout doesnt suite machine parsing so it will break the layout in the text conversion, but otherwise works. _Twitter could change this at anytime_

Example for: https://twitter.com/blue3devs

Grab only the tweets `CSS/JSON/XPATH Filter` = `article`

Filter out the whitespace around the likes/shares counter  `Ignore Text` = `/\s{3,}\d/`

## Weather Conditions

Get a notification when your local weather conditions change.

Paste: 
* guesses location: https://wttr.in/?format=%C
* airport code 'muc' for Munich: https://wttr.in/muc?format=%C
* airport code 'sea' for Seattle: https://wttr.in/sea?format=%C

Click [Watch]

(See https://github.com/chubin/wttr.in for in-depth options)

## IP Watch

Get a notification when your IP changes

Paste: http://ipinfo.io/ip

Click [Watch]