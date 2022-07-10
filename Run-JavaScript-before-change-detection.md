You can run JavaScript _before_ performing change detection and filters/triggers, this is handy for filling in fields, clicking buttons and other actions

Under Watch Settings > `Request` > `Execute JavaScript before change detection`

Available in 0.39.17

Requires Playwright driver enabled, or is included in paid subscriptions

## Examples:

### Fill in the search box and click submit

At http://www.quotationspage.com/random.php ( or add this shared watch https://changedetection.io/share/qvQ8NFFxQsMa )

```
document.querySelector("input[name=homesearch]").value="cause and effect";
document.querySelector("input[name=startsearch]").click();
```

### Login to some portal with username and password
```
document.querySelector("input[name=username]").value="big-john";
document.querySelector("input[name=password]").value="secret";
document.querySelector("input[type=submit]").click();
```

### Perform a Google Search

```
document.querySelector("input[type=text]").value="stripes on a tiger never fade";
document.querySelector("input[value='Google Search']").click();
```
