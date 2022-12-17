From version `0.40.0` (and current `dev`) it's possible to setup "**Browser Steps**", which is a way to perform actions (like click on a cookie-accept box, or log into a website)

This runs _before_ Visual Selector to prepare the steps leading up to change detection

![Browser Steps for login, cookie accept, etc](https://github.com/dgtlmoon/changedetection.io/blob/master/docs/browsersteps-anim.gif?raw=true)

The first step can take a little time to load because of the various backend processes required to spin up the browser, so please be patient :)

The steps are replayed each time the website is checked

It requires Playwright to be connected , read https://github.com/dgtlmoon/changedetection.io/wiki/Playwright-content-fetcher