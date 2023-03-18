# Website monitoring and change detection


Welcome to the changedetection.io wiki!


In the media..

- Hear about us over at the SelfHosted Podcast https://selfhosted.show/60?t=777
- We featured on YC news https://news.ycombinator.com/item?id=29779618
- We also featured on opensource.com https://opensource.com/article/22/9/changedetection-io-open-source-website-changes

Fetch pages using a real Chrome browser https://github.com/dgtlmoon/changedetection.io/wiki/Playwright-content-fetcher

[Windows installation instructions](https://github.com/dgtlmoon/changedetection.io/wiki/Microsoft-Windows)

## Super simple subscription service

We are pleased to announce that we offer a [paid subscription service](https://lemonade.changedetection.io/start) for just $8.99/month with _**unlimited checks and watches**_ (_and _**half**_ the price of any other provider!_) with **one** chrome browser included!, we host your changedetection for you.

You will receive a private URL and password login - many people don't have time to setup a local installation and for those people - this is an excellent solution. 


Go here for more information https://changedetection.io



***

# Examples

Some nice example usage

## Notification when Tesla Model-Y goes on-sale

You want to be the first to get your hands on a Model Y Tesla, they don't offer a newsletter or direct notification, so you can setup a watch and Discord or Twilio notification

It is rumoured that they place a button labelled "order now" on their page, so we will be placing a trigger for that text to appear.

**Add the link**

![Model Y - get notification](https://changedetection.io/docs/assets/examples/tesla/step-1.png)

**Configure the watch, add the trigger text "order now" as a trigger/filter**

This will block any notification until the text appears somewhere in the website

![Model Y - edit](https://changedetection.io/docs/assets/examples/tesla/step-2-edit.png)

**Set the 're-check time' to 1 minute**

![Model Y - check time](https://changedetection.io/docs/assets/examples/tesla/step-2-checktime.png)


**Set the "order now" trigger text**

Click on _"Filters & Triggers"_ tab, scroll to the bottom

Add `Order Now` and/or `Order` on a new line

![Model Y - edit](https://changedetection.io/docs/assets/examples/tesla/step3-filter.png)


**Configure the notification**

Here you can use email or any one of 70+ notification services, in this example we add a Twilio service link

![Model Y - check time](https://changedetection.io/docs/assets/examples/tesla/step-4-notification.png)



Now just press `save`, If the text 'Order Now' appears on the Tesla website, you will receive a notification that the Model Y is now in-stock and ready to order.

You could also leave out the "order now" filter just to be sure you capture all changes and don't miss anything (maybe they label the button something else)

Want to fetch from different countries/IPs ? Check out our BrightData integration https://github.com/dgtlmoon/changedetection.io/wiki/Proxy-configuration#brightdata-proxy-support

