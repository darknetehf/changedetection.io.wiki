# Fetching content using Playwright

You can configure changedetection.io to fetch pages using the excellent and very fast Playwright backend  https://docs.browserless.io/docs/docker-quickstart.html (otherwise it will fetch using a plain non-JS built in browser)

See docker-compose.yml for more examples

Set the environment variable `PLAYWRIGHT_DRIVER_URL` to `ws://127.0.0.1:3000/?stealth=1&--disable-web-security=true`

## Docker Compose based
In docker-compose.yml uncomment these lines
```
environment:
        - PLAYWRIGHT_DRIVER_URL=ws://playwright-chrome:3000/?stealth=1&--disable-web-security=true


playwright-chrome:
        hostname: playwright-chrome
        image: browserless/chrome
        restart: unless-stopped
```

## Docker based

```
docker run -d --name browserless \ 
   -e "DEFAULT_LAUNCH_ARGS=[\"--window-size=1920,1080\"]" \
   --rm  -p 3000:3000 \
   --shm-size="2g" \
  browserless/chrome:1.53-chrome-stable
```

## Pip install based
 @todo

## Playwright memory leak

There seems to be some memory leak in playwright https://github.com/microsoft/playwright/issues/6319 , as yet there does not seem to be a solution, this can easily consume 200Mb->several gigabytes, restarting the service seems to be very fast and so far the best way to mitigate this

Crontab every x minutes..

```
#!/bin/bash
# Check if >240Mb and kill
# @todo - you need to find a way to restart :)
ps  -C 'python ./changedetection.py -d /datastore' u|grep -v PID|awk '$6 > 240000 {print $2};'|while read pid
do

  kill -9 $pid
  # add your restart line here
  # or use docker restart changedetection.io
done

```