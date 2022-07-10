You can run JavaScript _before_ performing change detection, this is handy for filling in fields, clicking buttons and other actions

This is best used with the Chrome Playwright driver.

**Example**:

### Fill in the search box and click submit

At http://www.quotationspage.com/random.php ( or add this shared watch https://changedetection.io/share/qvQ8NFFxQsMa )

```
document.querySelector("input[name=homesearch]").value="cause and effect";
document.querySelector("input[name=startsearch]").click();
```