

What is a CSS Selector? Please read https://developer.mozilla.org/en-US/docs/Learn/CSS/Building_blocks/Selectors

In the CSS Selector Filter field, you enter the **CSS Selector** - _not the HTML_

So for example if the HTML is

```html
<div class="points">
  <span id="interesting">
  57 points
  </span>
</div>
```

the selector would be `.points #interesting`

# Select/extract just the HREF from `<A>` tag using xpath

if you have
```
<h3>
  <a href..></a>
</h3>
```

filter: `//h3/parent::a//@href`


# Select all img "src" tag only with xPath filter

```
//img//@src
```
