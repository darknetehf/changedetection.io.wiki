In order to run a reverse proxy in the fashion: `http://domain.com/changedetectionio`<br>
or another sub-directory.

Make sure you are running with the environment variable<br>
`USE_X_SETTINGS=1`

This tells your webserver that you can use X-Forwarded-Prefix in your headers
In apache it looks like this:

```apache
<Location /watcher>
        RequestHeader set X-Forwarded-Prefix "/watcher"
        ProxyPass "http://lan-ip:5000/"
        ProxyPassReverse "http://lan-ip:5000/"
</Location>
```
Your docker compose file should have:
```yaml
environment:
      USE_X_SETTINGS=1
```
Along with whatever changes you would make