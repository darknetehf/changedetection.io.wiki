You can run JavaScript _before_ performing change detection, this is handy for filling in fields, clicking buttons and other actions

This is best used with the Chrome Playwright driver.

Example:

Fill in the search  box and click submit at http://www.quotationspage.com/random.php

```
document.querySelector("input[name=homesearch]").value="summers day";
document.querySelector("input[name=startsearch]").click();

```